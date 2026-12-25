# 06. Runtime View

## 6.1 Initial Deployment

With `auto.deploy=false`, the initial release requires a merge of the `main/config` pull request in the local Gitea instance.

```mermaid
sequenceDiagram
  actor User as Operator
  participant Local as Local Docker container
  participant Runner as Local runner
  participant PVE as Proxmox VE
  participant Config as config LXC
  User->>Local: Run local/run.sh
  Local->>Local: Configure Gitea and register runner
  Local->>Local: Publish repositories and create release PR
  User->>Local: Merge main/config PR into release
  Local->>Runner: Schedule deployment
  Runner->>PVE: Provision config
  Runner->>Config: Apply baseline and copy share
  par Config job
    Runner->>Config: Run config cookbook
    Config->>Config: Create repositories and register runner
  and
    Runner->>Config: Run share cookbook
  end
```

[`local/run.sh`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/run.sh) prepares `local/share`, checks key pairs, and starts the Docker container. It copies the project into `/tmp/config` and runs Cinc in local mode. With the default port mapping, the local release request appears at `http://localhost:8080/main/config`.

In the [root workflow](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.gitea/workflows/deploy.yml), `init` resolves the target. The `base` job provisions it on `release`. The `config` and `share` jobs both depend on `init` and `base`. The default runner executes one job at a time. Neither job depends on the other.

Both jobs extract their own checkout into `/tmp/config`. The config job updates submodules to their remote revisions. The share job uses its own submodule checkout. The availability of Gitea and Samba therefore depends on separate job results.

## 6.2 Application Deployment

A merge into `release` on `stage/broker` triggers the [generated workflow](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/repo_pipeline_action.yml.erb). It passes the repository and branch to [the shared action](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.gitea/actions/action.yml).

```mermaid
sequenceDiagram
  participant Git as Gitea in config
  participant Run as Runner in config
  participant PVE as Proxmox VE
  participant Guest as Broker LXC
  Git->>Run: Dispatch stage/broker workflow
  Run->>Run: Resolve VMID 209 and stage-broker
  alt release branch
    Run->>PVE: Look up VMID 209
    opt Container already exists
      Run->>PVE: Stop and remove container
    end
    Run->>PVE: Create and start container
    Run->>Guest: Apply Ansible baseline
  else main branch
    Run->>Run: Use the existing guest
  end
  Run->>Git: Check out cookbook and main/libraries
  Run->>Guest: Transfer files over SSH
  Guest->>Guest: Run broker cookbook with Cinc
  Guest-->>Run: Return command output and exit status
```

The [container role](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/main.yml) obtains a PVE ticket and selects an OS template for the node architecture. If creation fails with an `ostemplate` error, it attempts to download the template to storage `local` and retries creation. The previous guest may already be gone at that point.

Once the guest starts, Ansible waits up to 180 seconds for SSH. The baseline authorizes `config`, configures sudo, and installs Cinc. Subsequent application runs connect as `config` using `/share/.keys/209`.

The action checks out the application twice, first to resolve inputs and then to assemble the cookbook. It extracts the tar stream under `/tmp` without clearing the existing application directory. Files removed upstream may remain in the extracted tree.

## 6.3 Branch Semantics

The repository identifies the application, the organization selects the environment, and the branch determines the deployment scope. For example, `main/broker` on `main` configures VMID 109. The same repository on `release` replaces VMID 109. A release of `stage/broker` targets VMID 209.

| Branch | Default trigger | Application workflow | Root workflow |
|---|---|---|---|
| `release` | Push or manual dispatch | Replace or create the guest, apply the baseline, and run the cookbook. | Provision `config` and run both `config` and `share`. |
| `main` | Push or manual dispatch | Run the cookbook on the existing guest. | Run `config` without the separate share job. |
| `snapshot` | Manual dispatch when available | Replace the checked-out entry recipe with a call to `Utils.snapshot`. | No special snapshot handling. |
| `rollback` | Manual dispatch when available | Run the previous tree with the current shared libraries. | No special rollback handling. |

Only `release` and `main` match the push filters. A manual dispatch still runs the workflow for the selected ref. The application-specific snapshot and rollback paths require the branch and workflow to exist.

## 6.4 Automated Deployment

The [deploy recipe](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/deploy.rb) checks `AUTO_DEPLOY` in `main`. If enabled, it waits for the checkout and deploy endpoints and requests a run of `tasks/deploy`. It resets the variable after the dispatch attempt. The reset occurs independently of downstream job results.

The [deploy task](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/tasks/deploy/default.rb) selects `main` during bootstrap and reads `AUTO_STAGE` from `main` otherwise. In unmanaged mode it excludes `config`. The [Git client](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/clients.rb) attempts to merge the open pull requests it receives, without filtering by title or base branch.

Outside bootstrap, the task also dispatches `update` and `health`. It does not wait for each application to become ready. Manual releases allow explicit ordering of dependent services.

## 6.5 Scheduled Maintenance

The [task generator](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/task.rb) selects `default.rb`, then `main.rb`, then the first Ruby file alphabetically. It reads a cron directive from the script and renders a [workflow](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/task_pipeline.yml.erb) with manual dispatch and an optional schedule.

| Task | Schedule | What runs |
|---|---|---|
| [health](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/tasks/health/default.rb) | `0 */3 * * *` | Every three hours, read the node inventory, check each running guest's service over SSH, and publish status, IP, and a PVE link in Gitea. |
| [update](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/tasks/update/default.rb) | `0 0 * * 0` | At midnight on Sunday, start APT maintenance in the background. Schedule a reboot 30 minutes later if the guest requests one. |

The scheduler's time zone determines execution times. Both tasks enumerate the configured node's entire LXC inventory. [B. Operations and Recovery](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-B-Operations-and-Recovery) covers target selection and completion checks.

## 6.6 Local Execution Modes

| Command | Behavior |
|---|---|
| `./local/run.sh assistant -p 8123` | Run the cookbook in Docker with the shared libraries copied into it. This bypasses PVE provisioning. |
| `./local/run.sh --unmanaged` | Use a LAN address and writable share volume, publish SMB, and invoke the share and deploy recipes. Check the [mode flag (Chapter 11)](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-11-Risks-and-Technical-Debt) first. |
| `./local/run.sh sync` | Read the root `container.env`, replace the remote `/tmp/config` tree, and run `config::repo`. This can recreate repositories. |

The script also checks for existing `IP` and `ID` environment variables when selecting the sync path. In the interactive loop, pressing Enter defaults to `repo` for the control plane and `default` for an application.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 05. Building Block View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9005:-Building-Block-View) · [Next · 07. Deployment View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9007:-Deployment-View)

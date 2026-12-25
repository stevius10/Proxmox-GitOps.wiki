# 05. Building Block View

## 5.1 Level 1 · Overall System

| Directory | Responsibility | Entry point |
|---|---|---|
| `local/` | Build and run the local environment, test a cookbook, or synchronize sources. | [run.sh](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/run.sh) |
| `config/` | Install the control plane and generate the Gitea repositories. | [Default recipe](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/default.rb) |
| `.gitea/` | Deploy the control plane and provide the shared application action. | [Root workflow](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.gitea/workflows/deploy.yml) · [Composite action](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.gitea/actions/action.yml) |
| `base/` | Provision guests, apply the baseline, and configure mounts. | [Playbook](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/default.yml) |
| `libs/` | Define the applications and the Samba cookbook. | [Application guide (Appendix C)](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-C-Applications-and-Extension) |
| `tasks/` | Run deployment, health, and update tasks as standalone Ruby scripts. | [Task generator](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/task.rb) |
| `.github/` | Build and test changes to the upstream project. | [CI workflow](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.github/workflows/build.yml) |

## 5.2 Level 2 · Control Plane

The [default recipe](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/default.rb) includes the following recipes in order. Cinc resolves some values during compilation and others when resources run. Notifications can defer service restarts until the end of a run.

| Recipe | Responsibility |
|---|---|
| `prepare` | Create directories, install dependencies, configure the SSH client, and load credentials. |
| `git` | Install Gitea, initialize `app.ini`, and start `config.service`. The optional `customize` recipe installs templates and stylesheets. |
| `runner` | Install and register the Actions runner. An existing `.runner` file skips registration. |
| `config` | Check the administrator account, register its public key, and configure Git. |
| `org` | Create `main`, `stage`, and `tasks`, publish configuration, and mirror the checkout action. |
| `task` | Generate task repositories and workflows from `tasks/*`. |
| `repo` | Generate component repositories and the root repository, then restart the runner. |
| `deploy` | Request an automatic deployment when enabled. The default recipe skips this include in unmanaged mode. |

## 5.3 Level 2 · Container Provisioning

The first play runs on the runner. It prepares the SSH key pair and calls the `container` role. That role registers the guest as a dynamic Ansible host named `container`.

The second play runs on the guest with privilege escalation. For the share host, it copies the contents of `/share`. It then applies the `base` role and conditionally runs `mount` for clients. The local Docker image reuses the `base` role with SSH daemon configuration disabled.

## 5.4 Level 2 · Shared Libraries

[Default and Ctx](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/default.rb) resolve names and Cinc resources. [Env](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/env.rb) reads settings and publishes variables. [Clients::Git](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/clients.rb) handles Gitea operations. [Common](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/common.rb) manages packages, directories, and services. [Utils](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/utils.rb) provides HTTP, PVE, SSH, installation, and snapshot helpers.

Application workflows check out `main/libraries` inside the cookbook. Task workflows check it out under `task/libraries` and run Ruby directly. Changes to these helpers affect both execution paths.

## 5.5 Level 3 · Repository Generation

The [generator](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo.rb) processes component directories before the project root. For `libs/broker`, the sequence is as follows.

1. [exists.rb](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/exists.rb) checks for `main/broker`. If present, it tries to preserve the previous file tree and removes the server repository.
2. [init.rb](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/init.rb) creates the repository and initializes `main` and `release` from the same empty commit.
3. [files.rb](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/files.rb) copies the cookbook. A `container*.env` file makes this library eligible for the generated deployment workflow, unless a workflow ending in `.yml` already exists.
4. [push.rb](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/push.rb) pushes the new tree to `main`. Depending on the context and existing refs, it also creates a release review, a `snapshot` branch, and a `rollback` branch from the previous tree.
5. [fork.rb](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/fork.rb) recreates `stage/broker` and requests a staging release outside bootstrap mode.

When the generator reaches the root, [modules.rb](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/modules.rb) replaces each selected directory with a submodule before the push. The path `libs/broker` now points to `main/broker` on the current Gitea instance.

> Regenerating repositories can discard issues, pull requests, history, and other server metadata. The previous file tree alone cannot restore this metadata.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 04. Solution Strategy](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9004:-Solution-Strategy) · [Next · 06. Runtime View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9006:-Runtime-View)

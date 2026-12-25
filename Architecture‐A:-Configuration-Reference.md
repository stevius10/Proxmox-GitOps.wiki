# A. Configuration Reference

## A.1 Configuration Precedence

A deployment reads several kinds of configuration. Each has its own precedence rules.

| Input | Resolution |
|---|---|
| Cinc JSON | [The launcher](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/run.sh) selects `local/config.local.json` if present, otherwise `local/config.json`. Provide the complete configuration in the selected file. For a local application it can also look in the library directory if neither local file exists. |
| Organization variables | [The organization recipe](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/org.rb) merges `globals.json` with `globals.local.json` for main. Stage uses `globals.stage.json` and `globals.stage.local.json` independently. Later values override earlier ones. |
| Container resources | The action sources `container.env`, then `container.local.env`, then `container.<organization>.env`. The last assignment wins for each field. |
| Recipe lookup | [Env.get](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/env.rb) checks the uppercase environment variable, direct node attributes, nested attributes, then a Gitea variable. The API lookup defaults to `main`. |

The action uses Bash `source`, so environment files can execute commands. Review them as code. The loader tolerates missing files, and invalid global JSON can produce a warning and an empty mapping. Inspect the resolved values before approving a release.

## A.2 Control Plane Settings

The [default JSON](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/config.json) defines the following groups. The [project configuration guide](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/reference/CONFIGURATION.md) describes the initial setup.

| Group | Fields | Purpose |
|---|---|---|
| `proxmox` | `host`, `node` | Address of the PVE API and target node. The host is empty by default. The node defaults to `pve`. |
| `proxmox` | `gateway`, `mask`, `interface`, `bridge` | Guest network and the subnet used by the proxy. |
| `proxmox` | `storage`, `template` | OS archive location and template name. The guest root disk is configured separately. |
| `credentials` | `user`, `password` | PVE API identity. Workflows receive `CREDENTIALS_USER` and `CREDENTIALS_PASSWORD`. |
| `user` | `login`, `password` | Login used by Gitea and several applications. Workflows receive `USER_LOGIN` and `USER_PASSWORD`. |
| `auto` | `deploy`, `stage` | Defaults to the strings `false` and `main`. See [automatic deployment (Chapter 06)](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-06-Runtime-View). |
| `settings` | `locale`, `timezone` | Guest defaults of `en_US.UTF-8` and `Etc/UTC`. |

If `CREDENTIALS_PASSWORD` is empty, the [Ansible role](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/env.yml) checks `PROXMOX_DIR/local` for a local or default JSON file. It uses this fallback for the host and credentials. The guest's network settings still come from environment variables.

> **Local overrides can enter Git.** The generator can override `.gitignore` during bootstrap. Check [R2 (Chapter 11)](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-11-Risks-and-Technical-Debt) before supplying credentials.

## A.3 Stage Overrides for the Broker

The [base file](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/container.env) supplies all eight inputs. The [stage override](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/container.stage.env) changes three.

| Input | Base | Stage override | Effective value |
|---|---|---|---|
| `IP` | 192.168.178.109 | 192.168.178.209 | 192.168.178.209 |
| `ID` | 109 | 209 | 209 |
| `CORES` | 2 | — | 2 |
| `MEMORY` | 2048 | — | 2048 |
| `SWAP` | 512 | — | 512 |
| `DISK` | local-lvm:4 | — | local-lvm:4 |
| `MOUNT` | Empty | — | Empty |
| `BOOT` | yes | no | no |

If `container.local.env` sets `MEMORY=4096` and `ID=309`, stage keeps 4096 MiB but uses ID 209. The local `sync` command reads the root `container.env` directly and bypasses this workflow logic.

## A.4 Mounts and Devices

One `MOUNT` value can contain several comma-separated entries. PVE and the guest handle different kinds of entries.

| Entry | Interpretation |
|---|---|
| `share` | Mount `//HOST/share` at `/share` using CIFS. |
| `workspace` | Mount `//HOST/workspace` at `/share/workspace`. |
| `/mnt/data:/app/data` | Pass a PVE mount point as `mpN`, split at the last colon. |
| `/dev/ttyUSB0` | Pass a device as `devN`. |

The [creation role](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/create.yml) prepares guest features and mount options. The [mount role](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/mount/tasks/main.yml) recognizes share names containing letters, digits, or underscores. It writes `/root/.share` with mode `0600` and creates a systemd service and timer for each share.

The [service template](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/mount/templates/share.service.j2) uses SMB 3.0 with UID and GID 1000. The [timer](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/mount/templates/share.timer.j2) starts after 30 seconds and retries every three minutes until the service stops it. Check the actual mount after a network interruption. Some code paths hard-code `/share` even when `PROXMOX_SHARE` is set.

## A.5 Application Settings

[Main](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/globals.json) and [stage](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/globals.stage.json) define separate `LIBS_BROKER_ENDPOINT` values. The supplied addresses are `mqtt://192.168.178.109:1883` and `mqtt://192.168.178.209:1883`. Check the value in the bridge's generated configuration because the API lookup can fall back to main.

Both files select `zstack` for `LIBS_BRIDGE_ADAPTER`. The default `LIBS_BRIDGE_SERIAL` is only the directory `/dev/serial/by-id/`. Select the actual device and make sure it is available inside the intended guest.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 12. Glossary](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-12-Glossary) · [Next · B. Operations and Recovery](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-B-Operations-and-Recovery)

# 02. Architecture Constraints

## 2.1 Technical Constraints

| Component | Assumption in this revision |
|---|---|
| Bootstrap host | Bash, Docker, and host utilities including `ssh-keygen` and `md5sum` or `md5`. The script runs a privileged container with host cgroup access. |
| Guest OS | The local image uses Debian trixie. The supplied Proxmox template targets Debian 13. Roles assume APT, systemd, and OpenSSH. |
| Proxmox VE |  PVE 8.4–9.3. Each configuration selects one node and uses password-based API authentication. |
| Network | The supplied definitions use static IPv4 addresses on `net0`. The runner must reach the PVE API and each guest. Guests using Samba must reach the share host. |
| Storage | Template storage and root disk storage are independent. Defaults are `local:vztmpl` and `local-lvm` respectively. |
| Automation | Ansible uses proxmoxer and modules from `community.proxmox`, `community.general`, `community.crypto`, and `ansible.posix`. The runner environment must provide all four collections. |

## 2.2 Dependencies

The [control plane](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config) requires Gitea and Gitea Runner. 

The [Cinc installer](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/tools.yml) considers the most recent stable versions. 

A rebuild may also fetch packages from Debian, Galaxy, GitHub, Python, npm, and Go registries. Reproducible offline builds require a record of the resolved versions and a local copy of each artifact.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 01. Introduction and Goals](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9001:-Introduction-and-Goals) · [Next · 03. Context and Scope](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9003:-Context-and-Scope)

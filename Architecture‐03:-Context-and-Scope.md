# 03. Context and Scope

## 3.1 Context

The project supplies the bootstrap environment, workflows, roles, cookbooks, and maintenance tasks. The operator supplies the PVE node, network, storage, credentials, and any physical devices. Local DNS, certificate trust, off-host backups, and external alerting depend on the installation.

## 3.2 Technical Context

| From → to | Default interface | Purpose |
|---|---|---|
| Browser → Gitea | HTTP 8080 | Review pull requests, dispatch workflows, inspect logs. |
| Recipes and tasks → Gitea | HTTP `/api/v1` with Basic authentication | Manage repositories, variables, secrets, and workflow runs. |
| Git client → Gitea | Built-in SSH 2222 or HTTP 8080 | Push generated repositories, clone workspaces, resolve submodules. |
| Runner → Gitea | Local HTTP 8080 | Register with a token and accept `shell` jobs. |
| Ansible → PVE | HTTPS 8006 | Inspect, stop, remove, create, and start guests. |
| Maintenance tasks and proxy → PVE | HTTPS 8006, `/api2/json` | Read guest inventory and configuration. |
| Runner → guest | SSH 22 | Apply the baseline, transfer cookbooks, and run Cinc or maintenance commands. |
| Guest → Samba | SMB over TCP 445 | Mount shared storage using CIFS. |

Gitea terminates Git over SSH on port 2222. The guest SSH daemon accepts provisioning and configuration commands on port 22. Each endpoint authenticates the connection independently.

## 3.3 Trust Boundaries

A change to a workflow, recipe, or sourced environment file can execute code with infrastructure access. Repository write access therefore affects the security of the Proxmox environment. [11. Risks and Technical Debt](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%90011:-Risks-and-Technical-Debt) covers transport security, host verification, and access control.

Sources · [Gitea settings](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/git_app.ini.erb) · [PVE and SSH helpers](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/utils.rb) · [CIFS unit](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/mount/templates/share.service.j2)

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 02. Architecture Constraints](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9002:-Architecture-Constraints) · [Next · 04. Solution Strategy](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9004:-Solution-Strategy)

# 01. Introduction and Goals

## 1.1 Requirements Overview

The project defines the infrastructure in a single repository. Each application combines a container definition with a Cinc cookbook. Ansible provisions the LXC and applies a common Debian baseline. Cinc configures the application within the container.

The same definition supports individual deployments and a complete rebuild. For instance, [`libs/broker/container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/container.env) specifies the resources of the broker LXC. Its [default recipe](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/recipes/default.rb) installs Mosquitto, configures authentication, and manages the service.

| Requirement | Implementation |
|---|---|
| Self-contained deployment | A local Docker environment initializes the control plane on Proxmox VE. |
| Independent container lifecycle | Each application has a dedicated Gitea repository and deployment workflow. |
| Staging | Organization-specific overrides assign separate resources to application forks. |
| Maintenance | Scheduled tasks report service status and initiate package updates. |
| Persistence | Selected cookbooks restore application data from a network share. |

## 1.2 Quality Goals

| Priority | Goal | Architectural implication |
|---|---|---|
| 1 | Recoverability | Container replacement requires a recoverable definition and an independent copy of persistent state. |
| 2 | Isolation | A deployment must address the intended environment, guest, and data set. |
| 3 | Reproducibility | A deployment must be traceable to its source revisions, effective configuration, and dependencies. |
| 4 | Extensibility | Additional applications should reuse the existing roles, libraries, and workflows. |

The priorities reflect the impact of container replacement and shared infrastructure. [10. Quality Requirements](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9010:-Quality-Requirements) defines the corresponding acceptance scenarios.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Next · 02. Architecture Constraints](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9002:-Architecture-Constraints)

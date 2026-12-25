Proxmox-GitOps implements a self-contained GitOps environment for provisioning and orchestrating Linux Containers (LXC) on Proxmox VE.

The deployment pipeline provisions its own control plane. Initially, Gitea and an Actions runner operate in a local Docker container. The first release deploys the `config` LXC on Proxmox VE. Its runner provisions and configures the application containers.


## Table of Contents

- [01. Introduction and Goals](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9001:-Introduction-and-Goals)
- [02. Architecture Constraints](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9002:-Architecture-Constraints)
- [03. Context and Scope](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9003:-Context-and-Scope)
- [04. Solution Strategy](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9004:-Solution-Strategy)
- [05. Building Block View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9005:-Building-Block-View)
- [06. Runtime View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9006:-Runtime-View)
- [07. Deployment View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9007:-Deployment-View)
- [08. Crosscutting Concepts](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9008:-Crosscutting-Concepts)
- [09. Architecture Decisions](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9009:-Architecture-Decisions)
- [10. Quality Requirements](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9010:-Quality-Requirements)
- [11. Risks and Technical Debt](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9011:-Risks-and-Technical-Debt)
- [12. Glossary](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9012:-Glossary)

### Appendices

- [A. Configuration Reference](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%90A:-Configuration-Reference)
- [B. Operations and Recovery](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%90B:-Operations-and-Recovery)
- [C. Applications and Extension](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%90C:-Applications-and-Extension)
- [D. Source File Index](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%90D:-Source-File-Index)

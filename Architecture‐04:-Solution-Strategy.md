# 04. Solution Strategy

## 4.1 Self-Containment

The local Docker container and the `config` LXC run the same `config` cookbook. Each instance creates repositories that point to its own Gitea address. The initial deployment requires no pre-existing Gitea installation.

The [environment helper](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/env.rb) recognizes bootstrap mode when the host is a loopback address and unmanaged mode is off. During bootstrap, the generator requests a release of the root repository. On the deployed instance, it prepares releases for the component repositories.

## 4.2 Monorepository Composition

The upstream repository contains the component sources directly. The [repository generator](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo.rb) publishes selected directories individually, then adds them to `main/config` as Git submodules.

```mermaid
flowchart LR
  A[base/] --> B[main/base]
  C[config/libraries/] --> D[main/libraries]
  E[libs/broker/] --> F[main/broker]
  G[main/config] -->|base| B
  G -->|config/libraries| D
  G -->|libs/broker| F
```

Each component supports independent updates. A recursive clone of `main/config` resolves the complete repository structure. The config workflow also runs `git submodule update --remote --recursive`, so a deployment can use revisions newer than the commits recorded in the root repository.

## 4.3 Provisioning and Configuration

Ansible creates the guest and prepares Debian. Cinc runs inside the guest and configures the application. A push to `main` reruns the application recipe on the existing LXC. Changes to provisioning parameters, such as disk size, take effect during provisioning on `release`.

## 4.4 Event-Driven Deployment

Pushes, workflow dispatches, and scheduled tasks trigger work. The health task reports the observed service state. Configuration drift persists until a subsequent recipe run manages the affected resource.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 03. Context and Scope](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9003:-Context-and-Scope) · [Next · 05. Building Block View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9005:-Building-Block-View)

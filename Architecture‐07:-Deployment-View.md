# 07. Deployment View

## 7.1 Infrastructure Overview

The default configuration places Gitea, the Actions runner, and Samba in one `config` LXC. Each application runs in its own LXC. The diagram shows the main environment.

```mermaid
flowchart TB
  Local[Local Docker container] -->|Bootstrap| Config
  subgraph Node[Proxmox VE node]
    PVE[PVE API]
    subgraph Config[config LXC]
      Git[Gitea and SQLite] <--> Runner[Actions runner]
      SMB[Samba]
    end
    Runner -->|HTTPS| PVE
    Runner -->|SSH| Guests
    subgraph Guests[Application containers]
      Proxy[proxy] -->|HTTP 8123| HA[assistant]
      Zigbee[bridge] -->|MQTT 1883| MQTT[broker]
    end
    HA --> SMB
    Zigbee --> SMB
    Proxy --> SMB
    Proxy -->|Inventory| PVE
  end
```

If `config` goes offline, deployments, status updates, and Samba access are affected together. Existing services may continue running. For example, the broker stores messages locally, while the proxy writes logs to the share.

## 7.2 Resource Allocation

The supplied network is `192.168.178.0/24` with gateway `192.168.178.1`. Guests use `eth0` on `vmbr0`. All root disks use `local-lvm`.

| Guest | Main VMID · IPv4 | Stage VMID · IPv4 | Cores | RAM MiB | Swap MiB | Disk GiB | Share |
|---|---|---|---:|---:|---:|---:|---|
| config | 100 · 192.168.178.254 | No separate definition | 4 | 6144 | 1024 | 16 | Server |
| proxy | 101 · 192.168.178.101 | 201 · 192.168.178.201 | 2 | 2048 | 1024 | 6 | Client |
| broker | 109 · 192.168.178.109 | 209 · 192.168.178.209 | 2 | 2048 | 512 | 4 | None |
| assistant | 110 · 192.168.178.110 | 210 · 192.168.178.210 | 4 | 6144 | 2048 | 8 | Client |
| bridge | 111 · 192.168.178.111 | 211 · 192.168.178.211 | 2 | 2048 | 512 | 4 | Client |

The control plane and four main guests allocate 14 virtual cores, 18 GiB RAM, 5 GiB swap, and 38 GiB of disk. Adding all four stage guests brings the totals to 24 virtual cores, 30 GiB RAM, 9 GiB swap, and 60 GiB of disk. The totals exclude the host, backups, and spare capacity.

Stage overrides set `BOOT=no`. The provisioning role still starts each new guest immediately. The flag controls startup when the Proxmox host boots.

> The [root definition](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/container.env) has no corresponding `container.stage.env`. A release of `stage/config` can therefore target VMID 100 and the same IP address as `main/config`.

## 7.3 State and Persistence

| Location | Contents | Lifetime |
|---|---|---|
| Bootstrap host · `local/share` | Initial keys, certificates, and archives | Mounted read-only during normal bootstrap. Later changes on PVE do not flow back automatically. |
| Docker volume · `/share` | Writable storage for local application tests and unmanaged mode | Existing files survive when the script copies initial files with `cp -an`. |
| config · `/app/git` | Gitea binary, `app.ini`, SQLite database, repositories, custom files, and data | Tied to the guest unless backed up separately. |
| config · `/app/runner` | Binary, configuration, and registration | Registration belongs to a specific Gitea instance. |
| config · `/app/workspace` | Temporary trees used to generate repositories | Recreated during generation. |
| config · `/share/workspace` | Clones exposed over Samba | The share recipe attempts fast-forward updates. |
| Application guest · `/app` | Application files and local data | Lost on guest replacement unless persisted elsewhere. |
| Application guest · `/share` | Mounted storage or a local directory | Persistence depends on the active mount. |

Sources · [Bootstrap script](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/run.sh) · [Node settings](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/config.json) · [Control plane paths](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/attributes/default.rb) · [Source map (Appendix D)](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-D-Source-File-Index)

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 06. Runtime View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9006:-Runtime-View) · [Next · 08. Crosscutting Concepts](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9008:-Crosscutting-Concepts)

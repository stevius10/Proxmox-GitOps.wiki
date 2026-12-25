# Proxmox-GitOps

Proxmox-GitOps provisions and orchestrates Linux Containers (LXC) on Proxmox VE. For the full architectural reference, see [Architecture](Architecture).

## Table of Contents

- [Preparation](#preparation)
  - [Proxmox VE](#proxmox-ve)x
  - [Storage Settings](#storage-settings)
- [Container Configuration](#container-configuration)
- [Example Configuration](#example-configuration)
  - [Mounts and Mappings](#mounts-and-mappings)
- [State and Persistence](#state-and-persistence)
  - [Host Independence](#host-independence)
- [Screenshots](#screenshots)

## Preparation

### Preparation 

Apply base post-install defaults and enable NTP synchronization on the host:

```bash
# Apply base system patches and defaults
bash -c "$(curl -fsSL [https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh](https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh))"

# Enable system time synchronization
apt install systemd-timesyncd -y && timedatectl set-ntp true
```

### Storage Settings

- **Local LVM storage**: Configure content types on `local-lvm` (for example, `iso`, `backup`, `rootdir`, and container storage; verify the duplicate `content` entry in your draft against your node config).
- **Reference roles**: [`base/roles/container`](https://github.com/stevius10/Proxmox-GitOps/tree/develop/base/roles/container), [`base/roles/mount`](https://github.com/stevius10/Proxmox-GitOps/tree/develop/base/roles/mount).

## Container Configuration

Define guest resources in [`container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/develop/container.env) (or local overrides in `container.local.env`):

```env
IP="192.168.178.254"
ID="100"
CORES="4"
MEMORY="6144"
SWAP="1024"
DISK="local-lvm:16"
MOUNT=""
BOOT="yes"
```

## Example Configuration

### Mounts and Mappings

| Type | Example | Notes |
|---|---|---|
| PVE mappings | `MOUNT="/mnt/ext:/share/files"` | Externalize storage; create `/mnt/ext` on PVE and configure `/etc/fstab` first. |
| Device passthrough | `MOUNT="/dev/serial/by-id/usb-...-if00-port0"` | Pass a host serial or USB device directly into the guest. |
| Mountpoints | `MOUNT="share"` | Mount the `config` container's shared directory (e.g., on `libs`). |

## State and Persistence

Containers are treated as replaceable units whose state is converged during deployments.

- **Local share**: `/share` is initially bootstrapped from `./local/share/` and inherited.
- **Network share**: `/share` on the `config` container provides shared persistence across recreations.
  - `/share/.keys`: SSH keys preserving container identity across rebuilds (managed automatically by the `base` role).
  - `/share/snapshots`: Default snapshot location managed by `Utils.snapshot` (`/config/libraries/utils.rb`).

### Host Independence

To decouple persistent state from the Proxmox VE host, externalize the `config` container's shared directory via `MOUNT` in `container.env` (or `container.local.env`):

```env
MOUNT="/mnt/ext:/share/files"
```

Mount the external volume on Proxmox VE before bootstrapping, for example in `/etc/fstab`:

```fstab
UUID=*** /mnt/ext exfat defaults,noatime,nofail 0 0
```

If the host is replaced, mounting the external share and rerunning the bootstrap restores the environment and container state from persistent snapshots.

***

## Screenshots

<img src="https://github.com/user-attachments/assets/8b998362-c8f9-4840-9f42-9df3ceb92451" alt="Screenshot 1" height="400" />

<img src="https://github.com/user-attachments/assets/1ae18a13-4030-4faf-85bb-ac5b51908250" alt="Screenshot 2" height="400" />

<img src="https://github.com/user-attachments/assets/fc3c87a9-e7e6-4e2d-8684-5fb82564e2f1" alt="Screenshot 3" height="400" />

<img src="https://github.com/user-attachments/assets/b5e9f06c-4b60-4487-a502-f3db52c0bd35" alt="Screenshot 4" height="400" />

<img src="https://github.com/user-attachments/assets/d18b7997-d9ac-48d3-a02b-04f04e5efcc8" alt="Screenshot 5" height="400" />

# Proxmox VE Host Configuration 


## Recommended Configuration
The following commands and configurations are recommended:

```bash
# Apply base system patches and defaults
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"

# Clean and configure the repository sources
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/update-repo.sh)"

# Enable system time synchronization
apt install systemd-timesyncd -y && timedatectl set-ntp true
```

## Token Based Configuration
> _deprecated_

The following commands and configurations are required without root user authentication:

**Download Debian LXC template** (or [change](https://github.com/stevius10/Proxmox-GitOps/blob/develop/base/default.yml#L6))
```bash
pveam download local debian-13-standard_13.1-1_amd64.tar.zst && pveam update # v1.1-3 + 

pveam download local debian-12-standard_12.7-1_amd64.tar.zst && pveam update # v1.1-2

***

## Optional Configuration 
The following commands and configurations are optional:

### Mount external

```bash
mkdir -p /mnt/ext # Create mount point
```

**/etc/fstab**
```
UUID=... /mnt/... exfat noauto,x-systemd.automount,x-systemd.idle-timeout=600,x-systemd.device-timeout=30,noatime,uid=100000,gid=100000,dmask=027,fmask=137,nofail 0 0
```

***

## Scope

Maybe the following could give you a hint if this system is what you are looking for:

> If you have never asked how two services (e.g. `homeassistant` and `mqtt` message broker) could find each other - in a scenario, where they don‘t know about each other - if this was never a question in your context - this project most likely is not what you are looking for.

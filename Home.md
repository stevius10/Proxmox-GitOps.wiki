# Proxmox VE Host Configuration 


## Recommended Configuration
The following commands and configurations are recommended:

```bash
# Apply base system patches and defaults
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"

# Configure regular LXC template updates
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/cron-update-lxcs.sh)"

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
pveam download local debian-13-standard_13.1-1_amd64.tar.zst && pveam update # v1.2 and above

pveam download local debian-12-standard_12.7-1_amd64.tar.zst && pveam update # v1.1

```
<br>

![image](https://github.com/user-attachments/assets/13deb309-2115-4c0d-8ab1-df487402abaf)
<br>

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

![image](https://github.com/user-attachments/assets/170994ce-f34a-45fa-b230-4df4db8400be)

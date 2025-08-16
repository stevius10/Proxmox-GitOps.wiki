# Proxmox VE Host Configuration 

## Recommended Configuration
The following commands and configurations are recommended:

```bash
# 1. Apply base system patches and defaults
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"

# 2. Configure regular LXC template updates
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/cron-update-lxcs.sh)"

# 3. Clean and configure the repository sources
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/update-repo.sh)"

# 4. Enable system time synchronization
apt install systemd-timesyncd -y && timedatectl set-ntp true
```

## Optional Configuration 
The following commands and configurations are optional:

```bash
# Create mount point for ext. disk
mkdir -p /mnt/...
```

### /etc/fstab:

```fstab
UUID=... /mnt/... exfat noauto,x-systemd.automount,x-systemd.idle-timeout=600,x-systemd.device-timeout=30,noatime,flush,uid=100000,gid=100000,dmask=027,fmask=137,nofail 0 0
```

## Token Based Configuration 
The following commands and configurations are required without root user authentication:

```bash
# Download Debian LXC template (**or change in base/default.yml**)
pveam download local debian-12-standard_12.7-1_amd64.tar.zst && pveam update
```
# Base Setup for Proxmox VE

## Recommended Configuration according Default Setup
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

# 5. Download and register the standard Debian LXC template
pveam download local debian-12-standard_12.7-1_amd64.tar.zst && pveam update

# 6. Enable 'local' storage for containers (**or change storage**)
sed -i '/^dir: local/{n;s/^.*content.*/    content images,rootdir,iso,vztmpl,backup/}' /etc/pve/storage.cfg
```

---

## Optional Configuration according Default Setup

```bash
# 1. Create USB passthrough mappings
mkdir -p /etc/pve/virtual-guest/mapping
echo 'host-device: /dev/serial/by-...' > /etc/pve/virtual-guest/mapping/....conf

# 2. Add mapping permission role and token access
pveum role add Mapping.Use -privs 'Mapping.Use'
pveum user token add root@pam git
pveum aclmod / --token 'root@pam!git' --role Mapping.Use

# 3. Install packages for ExFAT filesystem support
apt install -y exfatprogs exfat-fuse

# 4. Create mount point for external USB volume
mkdir -p /mnt/extern
```

### /etc/fstab Entry for USB Mount:

```fstab
UUID=6856-8A7A /mnt/extern exfat noauto,x-systemd.automount,x-systemd.idle-timeout=600,x-systemd.device-timeout=30,noatime,flush,uid=100000,gid=100000,dmask=027,fmask=137,nofail 0 0
```

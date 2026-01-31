## Host

### Proxmox VE

#### Recommended Configuration
The following commands and configurations are recommended:

```bash
# Apply base system patches and defaults
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"

# Clean and configure the repository sources
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/update-repo.sh)"

# Enable system time synchronization
apt install systemd-timesyncd -y && timedatectl set-ntp true
```

#### Token Based Configuration
> _deprecated_

The following commands and configurations are required without root user authentication:

**Download Debian LXC template** (or [change](https://github.com/stevius10/Proxmox-GitOps/blob/develop/globals.json))
```bash
pveam download local debian-13-standard_13.1-1_amd64.tar.zst && pveam update # v1.1-3 + 

pveam download local debian-12-standard_12.7-1_amd64.tar.zst && pveam update # v1.1-2
```

### Optional 

- External can be mounted via container's `config.env`: 
  - see [Example Configuration](https://github.com/stevius10/Proxmox-GitOps/wiki/Example-Configuration), [State and Persistence](https://github.com/stevius10/Proxmox-GitOps/wiki/State-and-Persistence)

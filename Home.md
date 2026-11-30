## Host

### Proxmox VE

#### Recommended Configuration
The following commands and configurations are recommended:

```bash
# Apply base system patches and defaults
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"

# Enable system time synchronization
apt install systemd-timesyncd -y && timedatectl set-ntp true
```

### Optional 

- Example: [Advanced Configuration](https://github.com/stevius10/Proxmox-GitOps-Configuration-Example)
- External can be mounted via container's `config.env`: 
  - see [Example Configuration](https://github.com/stevius10/Proxmox-GitOps/wiki/Example-Configuration), [State and Persistence](https://github.com/stevius10/Proxmox-GitOps/wiki/State-and-Persistence)

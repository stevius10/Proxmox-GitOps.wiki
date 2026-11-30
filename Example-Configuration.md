## Container Configuration File

* [`container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/develop/container.env) (_or `container.local.env`_)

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


### Mounts and Mappings 

- **PVE Mappings**, for example: `MOUNT="/mnt/ext:/share/files"` to use PVE mapping for externalisation. 
  - e. g. for external: `mkdir -p /mnt/ext` on PVE, set in `/etc/fstab`

- **Passthroughs**, for example: `MOUNT="/dev/serial/by-id/usb-...-if00-port0"`. 

- **Mountpoints**, for example: `MOUNT="share"` on container `libs` to use the `config`'s network share. 

# Proxmox Configuration

## Storage Settings

- **Local LVM storage**: `content iso,backup,rootdir,content`

  - see [`base/roles/container`](https://github.com/stevius10/Proxmox-GitOps/tree/develop/base/roles/container), [`base/roles/mount`](https://github.com/stevius10/Proxmox-GitOps/tree/develop/base/roles/mount)

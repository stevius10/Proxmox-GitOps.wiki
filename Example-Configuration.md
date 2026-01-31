# Configuration File

* [`local/config.json`](https://github.com/stevius10/Proxmox-GitOps/blob/develop/local/config.json)

### Example
```json
{

  "proxmox":
    {
      "host": "192.168.178.100",
      "user": "root@pam",
      "password": "###"
    },

  "login": "steven",
  "password": "generic"

}
```

**Legacy Example**
```json
{

  "proxmox":
    {
      "host": "192.168.178.100",
      "user": "root@pam",
      "token": "git", // root@pam!git
      "secret": "xxx-xxx-xxx-xxx"
    },

  "login": "steven",
  "password": "generic"

}
```

# Proxmox Storage Settings

- **Local LVM storage**: Set `content iso,backup,rootdir,content`. 
- **Background**
  - `base/roles/container`
  - `base/roles/mount` 

# Container Configuration File

[`container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/develop/container.env) (_or `container.local.env`_)

```env
IP="192.168.178.254"
ID="100"
CORES="4"
MEMORY="6144"
SWAP="1024"
DISK="local-lvm:16"
MOUNT="" # passthrough, network, devices 
BOOT="yes"
```

## Mounts and Mappings

- **PVE Mappings**, for example: `MOUNT="/mnt/ext:/share/files"` to use PVE mapping for externalisation. 
  - e. g. for external: `mkdir -p /mnt/ext` on PVE, set in `/etc/fstab`

- **Passthroughs**, for example: `MOUNT="/dev/serial/by-id/usb-...-if00-port0"`. 

- **Mountpoints**, for example: `MOUNT="share"` on container `libs` to use the `config`'s network share. 
# File: `local/.config.json`

## Recommended 
```json
{

  "proxmox":
    {
      "host": "192.168.178.100",
      "user": "root@pam",
      "password": "###"
    },

  "login": "steven",
  "password": "generic",
  "email": "proxmox@git.ops",

}
```

## Legacy
```json
{

  "proxmox":
    {
      "host": "192.168.178.100",
      "user": "root@pam",
      "password": "###",
      "token": "git", // root@pam!git
      "secret": "xxx-xxx-xxx-xxx"
    },

  "login": "steven",
  "password": "generic",
  "email": "proxmox@git.ops",

}
```

# File `config.env`

```env
IP=192.168.178.254 # ip address 
ID=254 # container id
HOSTNAME=config # e. g. reverse proxy mapping
CORES=4
MEMORY=6144
SWAP=1024
DISK=<storage>:16 # see 1)
MOUNT=/mnt/<bind-mount>:/share/<dst> # e. g. ext. disk for network share, see 2)
BOOT=yes
```

1. Local LVM storage (min. disk content)
2. Mounts if compatible with [authentication](#recommended) (min. iso,backup,rootdir content)
  - Mounts, Device Passthrough (see `libs/bridge`) and network mounts given the  `config` share (`share: true` and _share_ cookbook)
  - See `base/roles/container/create.yml`
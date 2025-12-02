# Configuration File

[`local/config.json`](https://github.com/stevius10/Proxmox-GitOps/blob/develop/local/config.json) or create private `local/config.local.json` (see [.gitignore](https://github.com/stevius10/Proxmox-GitOps/blob/develop/.gitignore#L10))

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
  "email": "steven@gitops.pm",

}
```

## Legacy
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
  "password": "generic",
  "email": "steven@gitops.pm",

}
```

# Container Configuration File

[`container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/develop/local/container.env) or create private extension  `container.local.env` (see [.gitignore](https://github.com/stevius10/Proxmox-GitOps/blob/develop/.gitignore#L10))

```env
IP=192.168.178.254 
ID=254
CORES=4
MEMORY=6144
SWAP=1024
DISK=<storage>:16 # see 1)
MOUNT=/mnt/<bind-mount>:/share/<dst> # see 2)
BOOT=yes
```

1. Local LVM storage (min. disk content)
2. Mounts if compatible with [authentication](#recommended) (min. iso,backup,rootdir content)
  - Mounts, Device Passthrough (see `libs/bridge`) and network mounts given the  `config` share (`share: true` and _share_ cookbook)
    - e. g. ext. disk for network share
  - See `base/roles/container/create.yml`
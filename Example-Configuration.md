# Configuration File

* [`local/config.json`](https://github.com/stevius10/Proxmox-GitOps/blob/develop/local/config.json) or create private `local/config.local.json` (see [.gitignore](https://github.com/stevius10/Proxmox-GitOps/blob/develop/.gitignore#L10))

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
  "password": "generic",
  "email": "steven@gitops.pm",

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
  "password": "generic",
  "email": "steven@gitops.pm",

}
```

# Container Configuration File

[`container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/develop/local/container.env) or create private extension  `container.local.env` (see [.gitignore](https://github.com/stevius10/Proxmox-GitOps/blob/develop/.gitignore#L10))

```env
IP="192.168.178.254"
ID="100"
CORES="4"
MEMORY="6144"
SWAP="1024"
DISK="local-lvm:16" # <storage>
MOUNT="" # e. g. /mnt/<bind-mount>:/share/<dst>
BOOT="yes"
```

- **Requirements**: Local LVM storage with `disk content` and `iso,backup,rootdir,content`. 

- **Mount:** `config` container network `share`. 

- **Passthrough:** network and devices (ex. `libs/bridge`), e. g. external for _host independence_. 
     - e.g. `MOUNT="/mnt/ext:/share/files"`; can be overwritten in `container.local.env`. 

- **Background**
  - `base/roles/container` 
  - `base/roles/mount` 

Containers can be treated as replaceable units where state is managed and applied during convergence.


### Local `share`

`/share` is initially bootstrapped from the files located in `./local/share/` and will be inherited. 

### Network `share`

The network share `/share` is the shared mount point used for persistence created by Proxmox-GitOps' `config` container. 

-   `/share/.keys`: Contains SSH keys that persist a container's identity across recreations. The `base` role automatically manages keys in this directory. 
-   `/share/snapshots`: The default location for container snapshots, managed by the `Utils.snapshot` library (`/config/libraries/utils.rb`). 

### Host independence

To make the Proxmox host itself disposable, the state can be externalized. The `MOUNT` variable in `config.env` allows mapping an external medium (e.g., external hard disk); so `config` container's shared directory can be externalized providing `snapshots/` auto-mounted to the container’s `share`. 

e. g. (`./container.env` or `./container.env`):
```
MOUNT="/mnt/ext:/share/files"´
```

_Important: Requires Proxmox VE to mount the volume itself first, e. g. /etc/fstab:_ 
`UUID=*** /mnt/ext exfat defaults,noatime,nofail 0 0`

This can be used to decouple the state from the host. Proxmox VE can be replaced; By mounting the external share and rerun the one-click bootstrap, the entire environment - including container states and configurations are restored from persistent snapshot. 


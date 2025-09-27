## State and Persistence

The system is intended to treat containers as replaceable stateless units. 

State is managed externally and applied during convergence.

### `local/share` 

Bootstrap and runtime state is located in `local/share`. This provides initial configuration that is inherited. The system references this as the single source of truth for the target container state.


### Host Resilience

To make the Proxmox host itself disposable, the state can be externalized. The `MOUNT` variable in `config.env` allows mapping an external medium (e.g., a network share) into the container's filesystem. This decouples the state from the physical host.

If a host fails, a new one can be provisioned. By mounting the same external share and running the bootstrap process once, the entire environment—including all containers, configurations, and relationships—is restored from the persistent state.

### The `/share` Mount

The `/share` directory is the shared mount point for persistent state. 

-   `/share/.ssh`: Contains SSH keys that persist a container's identity across recreations. The `base` role automatically manages keys in this directory.
-   `/share/snapshots`: The default location for container snapshots, managed by the `Utils.snapshot` library. 

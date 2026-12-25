# 08. Crosscutting Concepts

## 8.1 Naming and Identity

A guest has two identifiers. Ansible uses the VMID to select a Proxmox resource and an SSH key. The health task uses the hostname to find a Gitea repository and a systemd unit.

| Identifier | Example | Used for |
|---|---|---|
| VMID | `209` | PVE guest and `/share/.keys/209` |
| Hostname | `stage-broker` | Environment `stage` and service `broker` |
| Repository | `stage/broker` | Deployment workflow and health metadata |
| Unit | `broker.service` | Local service supervision and remote health check |

[Default.runtime](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/default.rb) splits a hostname at the first hyphen. A main service named `my-broker` would be interpreted as service `broker` in organization `my`. The default naming convention therefore reserves the first hyphen for the environment prefix.

## 8.2 Authentication and Authorization

| Account | Role |
|---|---|
| PVE API account | Provisions containers and reads inventory. The example uses `root@pam`. |
| Guest `root` | Provides initial SSH access. The baseline disables root and password login when SSH configuration is enabled. |
| Guest `config` | Accepts key-based SSH and has unrestricted passwordless sudo. |
| Guest `app` | Runs applications and owns the private key files. Gitea and its runner also run as `app` on the control plane. |
| Configured `user.login` | Supplies the Gitea administrator, Samba account, and MQTT credentials in the supplied recipes. |

The [access tasks](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/access.yml) store authorized keys under `/etc/ssh/authorized_keys/%u` and copy the guest's key pair into its filesystem. Private keys use mode `0600`. Mounting a share over that path changes which files the service account can access.

## 8.3 Service Management

[Common.application](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/common.rb) creates a systemd unit when given an executable. It can also manage an existing package service, as it does for `smbd`.

The default unit runs as `app:config`, restarts on failure after ten seconds, and allows ten starts within ten minutes. Before installing a custom unit, the helper searches for conflicting units by executable name and attempts to stop and mask them. Services sharing an interpreter may match the same pattern.

The default verification polls `systemctl is-active` every five seconds for up to a minute. A recipe can request a delayed restart after this check. The initial check cannot establish application readiness after a deferred restart. The Samba recipe explicitly disables this verification.

## 8.4 Configuration Lifecycle

Different resources handle a second run differently.

- Gitea's `app.ini` and the runner's `config.yaml` use `create_if_missing`. Editing a template may leave an installed configuration unchanged.
- The broker recipe republishes its endpoint. The bridge recipe only creates its configuration under specific [installation conditions (Appendix C)](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-C-Applications-and-Extension).
- Assistant and Bridge both look for a [data archive (Appendix B)](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-B-Operations-and-Recovery) during ordinary configuration runs.

## 8.5 Error Handling and Logging

The [Ruby helpers](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/utils.rb) use different success criteria. `Utils.wait` treats any HTTP status below 500 as reachable, including 401 and 404. `Utils.request` can return a response for the caller to inspect or enforce an explicit expected status. The PVE helper caches a ticket for one hour per host and user and retries authentication once after a 401.

[Logs](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/logs.rb) adds UTC timestamps and source locations. The Gitea template retains Actions logs for seven days. The guest journal and PVE task history record events outside the workflow process.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 07. Deployment View](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9007:-Deployment-View) · [Next · 09. Architecture Decisions](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9009:-Architecture-Decisions)

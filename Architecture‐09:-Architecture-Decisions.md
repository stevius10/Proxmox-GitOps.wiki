# 09. Architecture Decisions

The following records document the design described in the [README](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/README.md) and reflected in the implementation. Each record identifies the context, decision, and consequences.

## 9.1 ADR 01 · Local Bootstrap

**Context.** The first deployment needs a Git service and a runner before any project container exists on Proxmox VE.

**Decision.** Run the [control plane cookbook](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/default.rb) in Docker, then run it again in the `config` LXC.

**Consequences.** A permanently hosted CI service would simplify the first deployment. Reusing the cookbook keeps bootstrap and subsequent installations aligned, but recovery depends on access to the original inputs and package sources.

## 9.2 ADR 02 · Provisioning and Configuration

**Context.** Creating a guest requires PVE credentials. Installing an application requires a running guest.

**Decision.** Use the [Ansible playbook](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/default.yml) for provisioning and the shared baseline. Run Cinc locally inside each guest.

**Consequences.** Contributors can write applications using the existing Ruby helpers. Maintaining two tools requires a stable contract for paths, credentials, SSH users, and environment variables.

## 9.3 ADR 03 · Runtime Repository Generation

**Context.** The project distributes its infrastructure in one repository, while operators deploy applications independently.

**Decision.** Publish component repositories and [compose the root with submodules](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/modules.rb) that point to the current Gitea instance.

**Consequences.** The same sources can initialize another instance. Regeneration may replace repository history and metadata. A rebuild requires an independent copy of the authoritative sources.

## 9.4 ADR 04 · Branch-Based Deployment

**Context.** Most cookbook changes need no new guest.

**Decision.** The [shared action](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.gitea/actions/action.yml) runs the base action only on `release`. A `main` run targets the existing guest.

**Consequences.** The workflow stays small, but a release replaces a guest even when an in-place resource update might suffice. Persistent data needs its own recovery plan.

## 9.5 ADR 05 · Environment Separation

**Context.** A staging environment needs its own targets while reusing the application definitions.

**Decision.** [Fork repositories](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/fork.rb) into `stage` and select overrides by organization.

**Consequences.** Both environments use shared actions and libraries. Forks alone cannot isolate credentials, global lookups, physical devices, or snapshot storage.

## 9.6 ADR 06 · Proxmox VE Authentication

**Context.** The README cites restrictions on API tokens for privileged containers with mounts in PVE 9.

**Decision.** The [container role](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/env.yml) obtains a ticket with a username and password.

**Consequences.** The supplied workflows pass powerful credentials to several consumers. The required privileges depend on the PVE version and operations. Inventory queries require fewer privileges than provisioning.

## 9.7 ADR 07 · Application Snapshots

**Context.** Replacing a guest discards its local files.

**Decision.** The [snapshot helper](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/utils.rb) archives selected directories. Assistant and Bridge can restore these archives through their normal recipes.

**Consequences.** The format is portable, but consistency depends on the application, mount, and archive selection. Applications with transactional data may require an application-specific backup procedure.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 08. Crosscutting Concepts](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9008:-Crosscutting-Concepts) · [Next · 10. Quality Requirements](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%9010:-Quality-Requirements)

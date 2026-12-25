# D. Source File Index

The following index covers all 115 tracked files in [revision `bc4a332`](https://github.com/stevius10/Proxmox-GitOps/commit/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105) of Proxmox-GitOps v1.6.2.

## D.1 Workflows and Project Files

| File | Purpose |
|---|---|
| [`.gitea/actions/action.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.gitea/actions/action.yml) | Shared application deployment action |
| [`.gitea/workflows/deploy.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.gitea/workflows/deploy.yml) | Control plane job dependencies and transfer commands |
| [`.github/workflows/build.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.github/workflows/build.yml) | Upstream build and integration checks |
| [`.github/CONTRIBUTING.md`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.github/CONTRIBUTING.md) | Branch and contribution conventions |
| [`.github/CODE_OF_CONDUCT.md`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.github/CODE_OF_CONDUCT.md) | Community guidelines |
| [`.gitignore`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.gitignore) | Local exclusions |
| [`LICENSE`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/LICENSE) | MIT license |
| [`README.md`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/README.md) | Project overview and first deployment |

## D.2 Inputs and Local Environment

| File | Purpose |
|---|---|
| [`container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/container.env) | Control plane resource allocation |
| [`globals.json`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/globals.json) | Main application settings |
| [`globals.stage.json`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/globals.stage.json) | Stage application settings |
| [`local/config.json`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/config.json) | Node, network, account, and automation settings |
| [`local/run.sh`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/run.sh) | Bootstrap, local development, and sync modes |
| [`local/Dockerfile`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/Dockerfile) | Debian image and shared baseline |
| [`local/Dockerfile.dockerignore`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/local/Dockerfile.dockerignore) | Docker build context |

## D.3 Provisioning

| File | Purpose |
|---|---|
| [`base/.gitea/actions/action.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/.gitea/actions/action.yml) | Action inputs and playbook invocation |
| [`base/default.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/default.yml) | Runner and guest plays |
| [`base/roles/container/defaults/main.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/defaults/main.yml) | API parameters, ticket headers, and wait intervals |
| [`base/roles/container/tasks/main.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/main.yml) | Architecture detection and guest lifecycle |
| [`base/roles/container/tasks/env.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/env.yml) | Credential lookup and authentication |
| [`base/roles/container/tasks/remove.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/remove.yml) | Stop and delete an existing guest |
| [`base/roles/container/tasks/create.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/create.yml) | Guest resources, devices, privileges, and creation retry |
| [`base/roles/container/tasks/os.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/os.yml) | Template download and availability check |
| [`base/roles/container/tasks/start.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/start.yml) | Guest startup and SSH readiness |
| [`base/roles/container/tasks/add.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/container/tasks/add.yml) | Dynamic inventory and initial SSH account |

## D.4 Guest Baseline and Mounts

| File | Purpose |
|---|---|
| [`base/roles/base/tasks/main.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/main.yml) | Role execution order |
| [`base/roles/base/defaults/main.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/defaults/main.yml) | Locale and time zone defaults |
| [`base/roles/base/vars/main.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/vars/main.yml) | Package and account lists |
| [`base/roles/base/tasks/user.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/user.yml) | Groups and accounts |
| [`base/roles/base/tasks/state.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/state.yml) | Directories and key permissions |
| [`base/roles/base/tasks/access.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/access.yml) | Key installation and SSH configuration |
| [`base/roles/base/tasks/system.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/system.yml) | Package upgrades and base tools |
| [`base/roles/base/tasks/tools.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/tools.yml) | Cinc package discovery and installation |
| [`base/roles/base/tasks/defaults.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/tasks/defaults.yml) | Locale, shell, sudo, and time zone |
| [`base/roles/base/handlers/main.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/handlers/main.yml) | SSH restart handler |
| [`base/roles/base/files/environment`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/files/environment) | System environment and Cinc settings |
| [`base/roles/base/files/locale`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/files/locale) | Static locale example. The task writes its own values. |
| [`base/roles/base/files/profile.sh`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/base/files/profile.sh) | Interactive shell and Git helpers |
| [`base/roles/mount/tasks/main.yml`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/mount/tasks/main.yml) | CIFS credentials and unit generation |
| [`base/roles/mount/templates/share.service.j2`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/mount/templates/share.service.j2) | Mount command and timer control |
| [`base/roles/mount/templates/share.timer.j2`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/base/roles/mount/templates/share.timer.j2) | Boot delay and retry interval |

## D.5 Control Plane

| File | Purpose |
|---|---|
| [`config/attributes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/attributes/default.rb) | Paths, versions, organizations, and defaults |
| [`config/recipes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/default.rb) | Recipe entry point |
| [`config/recipes/prepare.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/prepare.rb) | Directories, packages, SSH client, and runtime credentials |
| [`config/recipes/git.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/git.rb) | Gitea installation and service |
| [`config/recipes/customize.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/customize.rb) | Gitea UI customization |
| [`config/recipes/runner.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/runner.rb) | Runner installation and registration |
| [`config/recipes/config.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/config.rb) | Administrator, SSH key, and Git settings |
| [`config/recipes/org.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/org.rb) | Organizations, variables, secrets, and mirror |
| [`config/recipes/task.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/task.rb) | Task repository and schedule generation |
| [`config/recipes/repo.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo.rb) | Component enumeration and root assembly |
| [`config/recipes/deploy.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/deploy.rb) | Automatic dispatch and flag reset |

## D.6 Repository Generation

| File | Purpose |
|---|---|
| [`config/recipes/repo/exists.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/exists.rb) | Capture the previous tree and remove the old repository |
| [`config/recipes/repo/init.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/init.rb) | Initialize the remote and branches |
| [`config/recipes/repo/files.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/files.rb) | Copy sources and select a workflow |
| [`config/recipes/repo/modules.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/modules.rb) | Rebuild submodules with local URLs |
| [`config/recipes/repo/push.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/push.rb) | Publish branches and create release reviews |
| [`config/recipes/repo/fork.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/recipes/repo/fork.rb) | Recreate stage forks and staging pull requests |

## D.7 Shared Ruby Libraries

| File | Purpose |
|---|---|
| [`config/libraries/clients.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/clients.rb) | Gitea repository, merge, and dispatch client |
| [`config/libraries/common.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/common.rb) | Packages, directories, and systemd services |
| [`config/libraries/constants.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/constants.rb) | API paths and request headers |
| [`config/libraries/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/default.rb) | Naming, runtime identity, and Cinc context |
| [`config/libraries/env.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/env.rb) | Configuration lookup and organization variables |
| [`config/libraries/logs.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/logs.rb) | Diagnostics and error handling |
| [`config/libraries/patch.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/patch.rb) | Ruby extensions and standalone task compatibility |
| [`config/libraries/utils.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/libraries/utils.rb) | HTTP, PVE tickets, SSH, releases, and snapshots |

## D.8 Configuration and UI Templates

| File | Purpose |
|---|---|
| [`config/templates/git_app.ini.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/git_app.ini.erb) | Gitea, SQLite, and Actions configuration |
| [`config/templates/repo_config.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/repo_config.erb) | SSH origin and branch tracking |
| [`config/templates/repo_pipeline_action.yml.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/repo_pipeline_action.yml.erb) | Generated application workflow |
| [`config/templates/runner.config.yaml.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/runner.config.yaml.erb) | Runner limits and labels |
| [`config/templates/task_pipeline.yml.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/task_pipeline.yml.erb) | Generated Ruby task workflow |
| [`config/templates/custom/css/gitea.css.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/custom/css/gitea.css.erb) | Repository and navigation styles |
| [`config/templates/custom/css/hide.css.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/custom/css/hide.css.erb) | Hidden UI elements |
| [`config/templates/custom/css/logo.css.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/custom/css/logo.css.erb) | Logo and title styling |
| [`config/templates/custom/templates/extra_links.tmpl.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/custom/templates/extra_links.tmpl.erb) | Runner and organization links |
| [`config/templates/custom/templates/extra_tabs.tmpl.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/custom/templates/extra_tabs.tmpl.erb) | Empty extension point |
| [`config/templates/custom/templates/footer.tmpl.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/custom/templates/footer.tmpl.erb) | Project and version links |
| [`config/templates/custom/templates/header.tmpl.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/config/templates/custom/templates/header.tmpl.erb) | Stylesheet imports |

## D.9 Applications and Shared Storage

| File | Purpose |
|---|---|
| [`libs/assistant/attributes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/assistant/attributes/default.rb) | Python environments and data paths |
| [`libs/assistant/container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/assistant/container.env) | Main Assistant resources |
| [`libs/assistant/container.stage.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/assistant/container.stage.env) | Stage Assistant overrides |
| [`libs/assistant/recipes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/assistant/recipes/default.rb) | Install, restore, and start both services |
| [`libs/bridge/attributes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/bridge/attributes/default.rb) | Adapter, frontend, and data paths |
| [`libs/bridge/container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/bridge/container.env) | Main Bridge resources |
| [`libs/bridge/container.stage.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/bridge/container.stage.env) | Stage Bridge overrides |
| [`libs/bridge/recipes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/bridge/recipes/default.rb) | Build and start Zigbee2MQTT |
| [`libs/bridge/templates/configuration.yaml.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/bridge/templates/configuration.yaml.erb) | MQTT, serial, and Zigbee settings |
| [`libs/broker/attributes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/attributes/default.rb) | Listener and data paths |
| [`libs/broker/container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/container.env) | Main Broker resources |
| [`libs/broker/container.stage.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/container.stage.env) | Stage Broker overrides |
| [`libs/broker/recipes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/recipes/default.rb) | MQTT credentials, endpoint, and service |
| [`libs/broker/templates/mosquitto.conf.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/broker/templates/mosquitto.conf.erb) | Persistence, authentication, and limits |
| [`libs/proxy/attributes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/proxy/attributes/default.rb) | Subnet, modules, and log rotation |
| [`libs/proxy/container.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/proxy/container.env) | Main Proxy resources |
| [`libs/proxy/container.stage.env`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/proxy/container.stage.env) | Stage Proxy overrides |
| [`libs/proxy/files/default/config/10-assistant.caddy`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/proxy/files/default/config/10-assistant.caddy) | Assistant upstream |
| [`libs/proxy/recipes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/proxy/recipes/default.rb) | Caddy build and PVE inventory |
| [`libs/proxy/templates/Caddyfile.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/proxy/templates/Caddyfile.erb) | TLS, logging, and route imports |
| [`libs/share/attributes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/share/attributes/default.rb) | Samba user and paths |
| [`libs/share/metadata.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/share/metadata.rb) | Dependency on the config cookbook |
| [`libs/share/recipes/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/share/recipes/default.rb) | Samba account, permissions, and service |
| [`libs/share/recipes/workspace.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/share/recipes/workspace.rb) | Clone and update repository workspaces |
| [`libs/share/templates/smb.conf.erb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/libs/share/templates/smb.conf.erb) | Share definitions and SMB settings |

## D.10 Maintenance Tasks

| File | Purpose |
|---|---|
| [`tasks/deploy/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/tasks/deploy/default.rb) | Merge requests and dispatch follow-up tasks |
| [`tasks/health/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/tasks/health/default.rb) | Check guest services and update Gitea |
| [`tasks/update/default.rb`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/tasks/update/default.rb) | Start background upgrades and schedule reboots |

## D.11 Project Documentation and Media

| File | Purpose |
|---|---|
| [`docs/reference/CONFIGURATION.md`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/reference/CONFIGURATION.md) | Setup and configuration examples |
| [`docs/concept.svg`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/concept.svg) | Architecture overview |
| [`docs/demo.gif`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/demo.gif) | Project demonstration |
| [`docs/img/development.png`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/img/development.png) | Custom application example |
| [`docs/img/environment.png`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/img/environment.png) | Variables and repository view |
| [`docs/img/local.png`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/img/local.png) | Local Assistant example |
| [`docs/img/nutshell.png`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/img/nutshell.png) | Deployment overview |
| [`docs/img/recursion.png`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/img/recursion.png) | Recursive deployment example |
| [`docs/img/staging.png`](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/docs/img/staging.png) | Staging example |

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · A. Configuration Reference](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture%E2%80%90A:-Configuration-Reference)


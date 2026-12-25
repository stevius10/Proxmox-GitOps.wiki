# 10. Quality Requirements

## 10.1 Quality Overview

| Quality attribute | Scope | Scenarios |
|---|---|---|
| Isolation and confidentiality | Resource ownership, stage boundaries, credentials, and maintenance scope | Q1–Q4 |
| Recoverability and observability | Data restoration, storage availability, and failure detection | Q5–Q8 |
| Reproducibility and extensibility | Dependency resolution, new cookbooks, and repeated execution | Q9–Q11 |

## 10.2 Quality Scenarios

The following acceptance criteria describe target behavior. [11. Risks and Technical Debt](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-11-Risks-and-Technical-Debt) identifies implementation gaps.

### 10.2.1 Isolation and Access

| ID | Test setup | Acceptance criterion |
|---|---|---|
| Q1 | A release selects a VMID owned by another project in a simulated inventory. | The run stops before any write to PVE. |
| Q2 | Run a stage bridge alongside the main environment with distinct test data. | The stage guest uses the intended broker and archive. No main data or variables change. |
| Q3 | Put a unique synthetic credential in the local settings. | The value is absent from Git objects, workflow logs, clone URLs, and files readable by unrelated accounts. |
| Q4 | Give the update task a mock inventory with one approved and one unrelated guest. | Only the approved guest receives an SSH request. |

### 10.2.2 Recovery and Observability

| ID | Test setup | Acceptance criterion |
|---|---|---|
| Q5 | Restore a known application dataset into an isolated guest. | All reference objects and permissions match. Record recovery time and the age of the restored data. |
| Q6 | Start a guest while Samba is unavailable. | No archive is written to the local mount directory. A restore waits for the intended share. |
| Q7 | Stop the broker process, then simulate an SSH failure. | The next health cycle distinguishes service failure from an unreachable guest. |
| Q8 | Return a missing-template error during guest creation. | The role attempts one recovery download and reports failure if the retry fails. No application deployment follows. |

### 10.2.3 Reproducibility and Extension

| ID | Test setup | Acceptance criterion |
|---|---|---|
| Q9 | Rebuild twice from one project commit. | Compare resolved submodule SHAs, library revisions, package versions, and effective settings. Explain every difference. |
| Q10 | Add a minimal cookbook under `libs/`. | The generator creates its repository, fork, and workflow without changes to the generator. Health resolves the correct unit. |
| Q11 | Run `main` twice after adding application data newer than the latest snapshot. | No unexpected data loss, permission changes, or service restarts occur. |

## 10.3 Continuous Integration Coverage

The [GitHub Actions workflow](https://github.com/stevius10/Proxmox-GitOps/blob/bc4a3324ac6e2bfd424777a07c442a5f3ec3e105/.github/workflows/build.yml) runs on pushes to `main`, pull requests targeting `main` or `develop`, and manual dispatch. The build job starts the Docker image. A separate job applies the baseline locally, configures the control plane, runs the library cookbooks, and repeats the control plane configuration.

The proxy test uses a mock PVE endpoint with an empty guest list. Repeating a Cinc run can reveal errors on the second pass. The workflow does not compare all resulting files, service restarts, or application data.


Guest replacement, device access, Samba mounts, and recovery require additional integration tests on isolated infrastructure.

---

[Architecture](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture) · [Previous · 09. Architecture Decisions](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-09-Architecture-Decisions) · [Next · 11. Risks and Technical Debt](https://github.com/stevius10/Proxmox-GitOps/wiki/Architecture-11-Risks-and-Technical-Debt)

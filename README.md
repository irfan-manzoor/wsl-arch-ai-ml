# WSL 2 + Arch Linux AI/ML Development Environment

A documented engineering project building a practical AI/ML development environment on Windows 10 using WSL 2, Arch Linux, and Windows-hosted Visual Studio Code with Remote - WSL. This repository records verified implementation, architectural decisions, operational constraints, and publication material.

## Project status

- Phases 0–6: implementation complete.
- Phase 7: next — AI/ML framework configuration, including justified deep-learning framework evaluation and hardware-aware GPU feasibility investigation.
- Phases 8–9: not started.
- Publication: Phases 3–6 confirmed published by the user.
- GitHub push: not confirmed.

See [project state](docs/project-state.md) for the current verified baseline and outstanding work.

## Host baseline

| Item | Verified value |
|---|---|
| Laptop | Dell Latitude 7480 |
| Host OS | Windows 10 Pro 22H2, build `19045.6466` (observed) |
| Memory | 32 GB |
| SSD | 1 TB |
| CPU | Intel Core i7-6650U, 2 cores / 4 logical processors |
| WSL | WSL 2; WSL package version previously reported as `3.0.5.0` |
| Kernel | `6.18.58.1-microsoft-standard-WSL2` (Phase 5 remote terminal) |
| Distribution | Official Arch Linux WSL distribution, registered as `ArchLinux` |
| Distribution location | `X:\WSL\ArchLinux` |
| Linux user | `viki` (UID 1000), member of `wheel` |
| Linux home | `/home/viki` |
| Terminal editor | Vim |
| IDE | VS Code 1.149.1 x64 on Windows + Remote - WSL 1.104.7 |
| Python baseline | 3.14.10 |
| Foundation environment | `/home/viki/venvs/ai-ml-foundation` |

GPU model and CUDA capability have not been established. Do not infer GPU acceleration support.

## Storage architecture

- `C:` — Windows operating system and Windows applications.
- `D:` — Windows-specific data.
- `X:` — WSL distribution virtual disk and WSL swap VHDX.
- `/home/viki` — Linux home directory and intended root for Linux-native workspaces.
- `/mnt/c`, `/mnt/d`, `/mnt/x` — Windows volume access from Linux when intentionally required.

The Linux filesystem lives inside the WSL virtual disk stored on `X:`. Active Linux projects and environments should remain in the Linux filesystem rather than directly under a Windows-mounted path.

## WSL resource configuration

Windows `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
memory=20GB
processors=3
swap=8GB
swapFile=X:\WSL\swap.vhdx
```

These are configured ceilings/capacity, not resource reservations. Phase 4 verification reported approximately 19 GiB memory, 3 CPUs, and 8 GiB swap from inside Arch Linux.

Arch `/etc/wsl.conf`:

```ini
[boot]
systemd=true

[user]
default=viki
```

## VS Code remote workflow

From Windows PowerShell:

```powershell
code --remote wsl+ArchLinux /home/viki
```

The remote terminal was verified as user `viki` in `/home/viki`. Phase 6 added the Microsoft Python and Jupyter extensions in both local and WSL contexts. The selected Python interpreter is `/home/viki/venvs/ai-ml-foundation/bin/python`.

## Python and AI/ML foundation

Phase 6 established Python 3.14.10 and the shared virtual environment `~/venvs/ai-ml-foundation`. Installed and import-validated packages:

| Package | Version |
|---|---:|
| NumPy | 2.5.5 |
| pandas | 3.1.2 |
| SciPy | 1.18.1 |
| Matplotlib | 3.11.2 |
| scikit-learn | 1.10.0 |
| seaborn | 0.13.2 |
| JupyterLab | 4.6.7 |
| ipykernel | 7.4.0 |

A named Jupyter kernel, `Python (ai-ml-foundation)`, was registered. A VS Code notebook executed NumPy matrix multiplication, pandas descriptive statistics, and a scikit-learn linear regression example. A `pip freeze` snapshot was captured under `~/projects/phase6-validation/requirements.lock.txt`; it is an environment package snapshot, not a complete platform-independent reproducibility lock.

Deep-learning frameworks, CUDA, GPU acceleration, and performance benchmarking are not claimed as installed or tested. Those decisions belong to Phase 7.

## Repository structure

```text
wsl-arch-ai-ml/
├── README.md
├── CHANGELOG.md
├── .gitignore
└── docs/
    ├── project-state.md
    ├── architecture/
    │   ├── overview.md
    │   └── decisions/
    │       ├── README.md
    │       ├── ADR-TEMPLATE.md
    │       └── ADR-*.md
    ├── phases/
    ├── publications/
    │   ├── README.md
    │   ├── phase-3/
    │   ├── phase-4/
    │   ├── phase-5/
    │   ├── phase-6/
    │   └── youtube/
    └── troubleshooting/
```

## Phase records

- [Phase 0 — Assessment and architecture](docs/phases/phase-0-assessment.md)
- [Phase 1 — Windows and WSL foundation](docs/phases/phase-1-windows-wsl.md)
- [Phase 2 — Arch Linux installation and storage](docs/phases/phase-2-arch-installation.md)
- [Phase 3 — Arch Linux system foundation](docs/phases/phase-3-system-foundation.md)
- [Phase 4 — WSL integration and resource management](docs/phases/phase-4-wsl-integration-and-resource-management.md)
- [Phase 5 — Visual Studio Code integration](docs/phases/phase-5-visual-studio-code.md)
- [Phase 6 — AI/ML development foundation](docs/phases/phase-6-ai-ml-development-foundation.md)

## Publications

See the [publication index](docs/publications/README.md) for phase-specific blog, social, NotebookLM, visual-generation, and checklist files.

## Architecture decisions

See the [ADR index](docs/architecture/decisions/README.md) and [architecture overview](docs/architecture/overview.md). ADRs document durable engineering choices; routine implementation steps remain in phase records.

## Maintenance

Arch Linux is rolling release. Perform full system upgrades:

```bash
sudo pacman -Syu
```

Avoid partial upgrades (`pacman -Sy` followed by selective package installation). Backup/export and recovery procedures are scheduled for Phase 8.

## Important constraints

- Windows 10 standard support ended on 2025-10-14; ESU/security coverage has not been verified.
- GPU model and CUDA capability are unknown.
- Networking and GPU acceleration were not independently tested during Phase 4.
- Phase 6 validated imports and selected notebook operations; it did not benchmark the machine or validate GPU acceleration.

## Execution and publication protocol

The repository is the canonical technical record. Update implementation records, ADRs when warranted, README/project state, and changelog as the project progresses. Preserve verified facts and distinguish them from proposals. Do not claim a GitHub push unless it is confirmed.

## Licensing

This repository uses separate licenses for software and non-software materials:

- **Software and source code:** [MIT License](LICENSE).
- **Documentation, written content, diagrams, illustrations, and other media:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-DOCS).

Copyright (c) 2026 Irfan Manzoor.

When reusing documentation or media, provide appropriate attribution, link to the CC BY 4.0 license, and indicate whether changes were made.

Third-party materials may be subject to separate copyright and licensing terms.

# Changelog

This changelog records meaningful implementation and repository-structure changes in reverse chronological order.

## 2026-12-12 — Phase 6: AI/ML development foundation

- Established Python 3.14.10 as the project foundation interpreter baseline.
- Installed Arch-managed `python-pip` and created the isolated `~/venvs/ai-ml-foundation` virtual environment.
- Installed and import-validated NumPy, pandas, SciPy, Matplotlib, scikit-learn, seaborn, JupyterLab, and ipykernel.
- Registered the `Python (ai-ml-foundation)` Jupyter kernel.
- Confirmed Microsoft Python and Jupyter extensions in local and WSL VS Code contexts and selected the foundation interpreter.
- Executed a validation notebook covering NumPy matrix multiplication, pandas descriptive statistics, and scikit-learn linear regression.
- Captured a `pip freeze` environment snapshot under `~/projects/phase6-validation/requirements.lock.txt`.
- Added the Phase 6 implementation record and ADR-0005 for the Python baseline and environment-isolation approach.
- Updated the README, project state, architecture overview, and publication index. Phase 6 publication remains pending user review.

## 2026-12-10 — Repository consolidation

- Replaced the concatenated, contradictory README content with one current project overview.
- Moved ADR-0001 into a dedicated architecture decisions directory and removed duplicated decision bullets.
- Added ADR-0002 (WSL resource allocation), ADR-0003 (WSL integration defaults), and ADR-0004 (VS Code Remote - WSL). These records document decisions implemented in Phases 4 and 5; they do not imply new system changes.
- Added an ADR index, ADR template, architecture overview, and consolidated project-state record.
- Added the missing Phase 5 implementation record under `docs/phases/`.
- Standardized Phase 3–5 publication assets into separate platform drafts, NotebookLM prompts, visual prompts, and checklists.
- Corrected stale README links and YouTube-log inaccuracies.
- Standardized the project status: Phases 0–5 implementation complete; Phase 6 next.

## Phase 5 — Visual Studio Code integration

- Installed VS Code 1.149.1 (x64) on Windows.
- Installed Microsoft Remote - WSL extension 1.104.7.
- Connected VS Code to `ArchLinux` and opened `/home/viki`.
- Verified remote user `viki`, working directory `/home/viki`, and WSL2 kernel `6.18.58.1-microsoft-standard-WSL2`.

## Phase 4 — WSL integration and resource management

- Configured WSL memory limit of 20 GB, processor limit of 3, and 8 GB swap at `X:\WSL\swap.vhdx`.
- Verified approximately 19 GiB memory, 3 CPUs, and 8 GiB swap from Linux.
- Verified default user `viki`, systemd configuration, and C:/D:/X: Windows drive mounts.
- Verified Windows command invocation and `wslpath` translation.
- Retained default mount and networking configuration; networking was not independently tested.

## Phase 3 — Arch Linux system foundation

- Completed a full system upgrade and installed `sudo`.
- Configured password-based administrative access for `wheel` through `/etc/sudoers.d/10-wheel`.
- Confirmed `viki` can elevate privileges with `sudo id`.
- Installed Vim, Git, `base-devel`, and essential command-line utilities.
- Set `EDITOR` and `VISUAL` to `vim`.
- Added a narrowly scoped Bash startup rule for the inherited Windows System32 working directory.
- Established `sudo pacman -Syu` as the full-upgrade maintenance command.

## Phase 2 — Arch Linux installation and storage

- Installed the official Arch Linux WSL distribution as `ArchLinux` at `X:\WSL\ArchLinux`.
- Created user `viki` (UID/GID 1000), added it to `wheel`, and configured it as the default WSL user.
- Preserved `systemd=true` in `/etc/wsl.conf`.

## Phase 1 — Windows and WSL foundation

- Installed/updated WSL using `wsl.exe --install --no-distribution --web-download`.
- Verified WSL 2 as the default version and recorded the reported WSL/kernel component versions.

## Phase 0 — Assessment and architecture

- Established the host, hardware, Windows, virtualization, and storage baseline.
- Selected WSL 2 with the official Arch Linux WSL distribution and dedicated storage at `X:\WSL\ArchLinux`.

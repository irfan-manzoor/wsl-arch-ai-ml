# Architecture overview

## Host and runtime

- Host: Dell Latitude 7480, Windows 10 Pro 22H2, build `19045.6466` (observed).
- Hardware: 32 GB RAM, 1 TB SSD, Intel Core i7-6650U (2 cores / 4 logical processors).
- Runtime: WSL 2, registered distribution `ArchLinux`.
- Distribution storage: `X:\WSL\ArchLinux` on the dedicated NTFS `X:` volume.
- Linux user: `viki` (UID 1000), home `/home/viki`, Bash.

## Storage boundaries

| Location | Purpose |
|---|---|
| `C:` | Windows operating system and Windows applications |
| `D:` | Windows-specific data |
| `X:` | WSL distribution virtual disk and WSL swap VHDX |
| `/home/viki` | Linux home directory and intended root for Linux-native workspaces |
| `/mnt/c`, `/mnt/d`, `/mnt/x` | Intentional access to Windows volumes from Linux |

The Linux filesystem is stored inside the WSL distribution's virtual disk on `X:`. Do not describe active Linux projects as being stored directly on the Windows `X:` filesystem.

## Resource configuration

Windows `%USERPROFILE%\.wslconfig` currently contains:

```ini
[wsl2]
memory=20GB
processors=3
swap=8GB
swapFile=X:\WSL\swap.vhdx
```

These are configured limits/capacity, not reservations. Linux reported approximately 19 GiB memory, 3 CPUs, and 8 GiB swap during Phase 4 verification.

Arch `/etc/wsl.conf`:

```ini
[boot]
systemd=true

[user]
default=viki
```

## Development access

Visual Studio Code 1.149.1 (x64) runs on Windows with `ms-vscode-remote.remote-wsl` 1.104.7. It connects to `ArchLinux`; the verified initial workspace is `/home/viki`. Vim remains the preferred terminal editor.

## Python development architecture

- System Python baseline: 3.14.10, managed as part of the Arch installation.
- Foundation virtual environment: `/home/viki/venvs/ai-ml-foundation`.
- Linux-native project workspace root: `/home/viki/projects`.
- VS Code interpreter: `/home/viki/venvs/ai-ml-foundation/bin/python`.
- Jupyter kernel: `Python (ai-ml-foundation)`.
- Foundation packages: NumPy, pandas, SciPy, Matplotlib, scikit-learn, seaborn, JupyterLab, and ipykernel.
- Future substantial projects should use their own virtual environments and may select a different Python version when compatibility requires it.

```mermaid
flowchart TD
    W[Windows 10] --> L[WSL 2 / ArchLinux]
    L --> H[/home/viki]
    H --> V[ai-ml-foundation venv]
    H --> P[~/projects]
    W --> C[VS Code on Windows]
    C --> R[Remote - WSL]
    R --> V
    R --> P
    V --> J[Jupyter kernel]
    V --> S[Scientific and ML packages]
```

## Constraints and unverified capabilities

- GPU model and CUDA capability have not been established.
- Networking, DNS, inbound access, and GPU acceleration were not independently tested in Phase 4.
- Windows 10 standard support ended on 2025-10-14; ESU/security coverage has not been verified.
- Phase 6 did not install or validate PyTorch, TensorFlow, CUDA, GPU acceleration, or performance benchmarks.
- Phase 6 package imports and selected notebook operations were verified; plotting output and a SciPy numerical workload were not independently exercised.
- The captured `pip freeze` snapshot does not pin the Python interpreter, Arch package state, platform, or package artifacts.

## Decision records

See [Architecture Decision Records](decisions/README.md).

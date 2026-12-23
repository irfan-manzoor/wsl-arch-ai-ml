# ADR-0001: WSL 2 runtime and storage placement

- Status: Accepted
- Date: 2026-12-05

## Context

The current host is a Dell Latitude 7480 with Windows 10 Pro 22H2, Intel Core i7-6650U (2 cores, 4 logical processors), 32 GB RAM, and a dedicated 500 GB X: volume. The X: volume was confirmed as NTFS, label `ark-wsl`, and was allocated approximately 500 GB for this project.

The laptop is a transitional development host. The longer-term plan is to move to a Windows 11 machine and eventually install Arch Linux bare metal on this laptop.

## Decision

- Use WSL 2 on the current Windows host.
- Install the official Arch Linux WSL distribution and register it as `ArchLinux` at `X:\WSL\ArchLinux`.
- Keep the Windows operating system and Windows applications on `C:`, Windows-specific data on `D:`, and the WSL virtual disk on the dedicated `X:` volume.
- Keep active Linux projects, development environments, and Linux-side tools inside the distribution's Linux filesystem (for example, under `/home/viki`), rather than working directly from Windows-mounted paths by default.
- Do not assume NVIDIA/CUDA capability; establish GPU and driver support before considering acceleration.

## Consequences

- Distribution storage is separated from the Windows OS volume.
- Linux-native project files and environments can use Linux filesystem semantics.
- Windows interoperability remains available but should be used intentionally.
- Backup and recovery must include the WSL virtual disk/export strategy, to be designed in the operational reliability phase.

## Architecture

```mermaid
flowchart TD
    W[Windows host] --> C[C: Windows and applications]
    W --> D[D: Windows-specific data]
    W --> X[X: dedicated WSL storage]
    X --> V[WSL 2 virtual disk]
    V --> A[Arch Linux filesystem]
    A --> P[Linux-native projects and environments]
```

## Rationale

Keeping the Linux filesystem inside the WSL ext4 virtual disk on the dedicated X: volume maintains a Linux-native filesystem for development and separates it from Windows system/application storage.

## Constraints and caveats

- X: is the dedicated project volume; do not silently relocate the distro.
- Windows 10 standard support ended October 14, 2025. ESU/security coverage was not verified.
- GPU model and CUDA capability have not been established.
- Resource tuning will be based on actual workload needs, not assumed maximum allocations.

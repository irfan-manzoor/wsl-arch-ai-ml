# Phase 0 — Assessment and architecture

Status: Complete.

## Established baseline

- Dell Latitude 7480
- Windows 10 Pro 22H2, build 19045.6466 (observed)
- 32 GB RAM, 1 TB SSD
- Dedicated `X:` volume, approximately 500 GB allocated, label `ark-wsl`
- Intel Core i7-6650U, 2 cores / 4 logical processors
- Virtualization, VM extensions, and SLAT available
- GPU model not confirmed

## Architecture

WSL 2 with the official Arch Linux WSL distribution, registered as `ArchLinux` at `X:\WSL\ArchLinux`. Windows applications remain on `C:`, Windows-specific data on `D:`, and Linux distribution storage and active Linux development files on `X:`.

## Decisions

See [ADR-0001](../architecture/decisions/ADR-0001-storage-and-runtime.md).

## Outstanding constraints

Windows 10 standard support ended on 2025-10-14. Extended Security Updates status was not verified during the initial assessment. This remains a host-security consideration and should be reviewed independently of the Linux setup.

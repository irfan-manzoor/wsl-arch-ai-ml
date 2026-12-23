# Phase 1 — Windows and WSL foundation

Status: Complete.

## Installation command

**Execution context:** Elevated Windows PowerShell.

```powershell
wsl.exe --install --no-distribution --web-download
```

This installed/updated WSL without installing a distribution in this phase.

## Verified state

Observed output:

```text
WSL version: 3.0.5.0
Kernel version: 6.18.58.1-1
WSLg version: 1.0.79
MSRDC version: 1.2.7391
Direct3D version: 1.611.1-81528511
DXCore version: 10.0.26100.1-240331-1435.ge-release
Windows version: 10.0.19045.6466
```

`wsl.exe --status` reported `Default Version: 2`. No distribution was installed at the end of Phase 1.

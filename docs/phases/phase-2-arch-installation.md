# Phase 2 — Arch Linux installation and storage

Status: Complete.

## Distribution installation

**Execution context:** Windows PowerShell.

```powershell
wsl.exe --install archlinux --name ArchLinux --location 'X:\WSL\ArchLinux' --version 2 --web-download --no-launch
```

The command reported successful installation. `wsl.exe --list --verbose` showed `ArchLinux` stopped and version 2. The target directory existed and contained `ext4.vhdx` and `shortcut.ico`.

The user launched the distribution with `wsl.exe -d ArchLinux`; first-launch key generation and keyring population completed.

## User setup

**Execution context:** Arch Linux root shell.

```bash
useradd --create-home --groups wheel --shell /bin/bash viki
passwd viki
```

The resulting user was UID 1000, primary GID 1000, and member of `wheel`.

The existing `/etc/wsl.conf` contained:

```ini
[boot]
systemd=true
```

The following user default was added while preserving systemd:

```ini
[user]
default=viki
```

## Verification

**Execution context:** Windows PowerShell.

```powershell
wsl.exe -d ArchLinux --exec whoami
```

Output: `viki`.

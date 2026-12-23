# Phase 3 — Arch Linux system foundation

Status: Complete (2026-12-07).

## Objective

Establish a coherent Arch Linux package baseline, password-based administrative access, a preferred terminal editor, and predictable shell startup behavior without adding unnecessary customization.

## Package maintenance

A full system upgrade and `sudo` installation were performed in one transaction:

```bash
pacman -Syu sudo
```

The installed sudo package was verified:

```text
sudo 1.9.17.p2-7
```

Use full system upgrades for ongoing maintenance:

```bash
sudo pacman -Syu
```

Avoid `pacman -Sy` followed by selective package installation. Do not leave a package database refresh without completing the corresponding full upgrade.

## Sudo configuration

The default `/etc/sudoers` contained a commented wheel rule and an `@includedir /etc/sudoers.d` directive. A dedicated drop-in was created rather than editing the main file.

**Execution context:** Arch Linux root shell.

```bash
install -d -m 0750 /etc/sudoers.d
printf '%s\n' '%wheel ALL=(ALL:ALL) ALL' > /etc/sudoers.d/10-wheel
chmod 0440 /etc/sudoers.d/10-wheel
visudo -c
```

The reported validation lines began:

```text
/etc/sudoers: parsed OK
/etc/sudoers.d/10-wheel: parsed O...
```

The second line was truncated in the captured terminal transcript; the user indicated the validation completed. Operational validation was subsequently confirmed by successful privilege elevation as `viki`:

```powershell
wsl.exe -d ArchLinux --exec sudo id
```

Output:

```text
uid=0(root) gid=0(root) groups=0(root)
```

## Essential utilities

**Execution context:** Arch Linux shell as `viki`.

```bash
sudo pacman -S --needed vim git base-devel curl wget unzip zip man-db man-pages less which
```

Verified package versions:

```text
vim 9.2.1453-1
git 2.56.1-1
curl 8.23.0-2
wget 1.25.0-6
unzip 6.0-23
zip 3.0-14
man-db 2.13.3-1
man-pages 6.20-1
less 1:710-1
which 2.25-1
base-devel 1-2
```

A verification attempt using `pacman -Qg base-devel` returned `error: group 'base-devel' was not found`. This was a query-type mismatch: `base-devel` is installed as a metapackage, not a package group. `pacman -Q base-devel` confirmed `base-devel 1-2`.

## Vim as preferred editor

The following lines were appended to `~/.bashrc`:

```bash
export EDITOR=vim
export VISUAL=vim
```

The current shell was updated with:

```bash
source ~/.bashrc
```

The user confirmed both variables were set to `vim`.

## Default working directory

When WSL was initially launched from Windows PowerShell at `C:\Windows\system32`, the shell inherited that Windows working directory. The observed initial prompt showed `system32`; this was not the Linux installation location.

The following Bash startup logic was added to `~/.bashrc`:

```bash
# Use the Linux home directory when WSL inherits Windows System32.
if [[ "${PWD,,}" == "/mnt/c/windows/system32" ]]; then
    cd "$HOME"
fi
```

Launching Arch normally from PowerShell at `C:\Windows\system32` was subsequently verified to produce:

```text
/home/viki
```

This is intentionally scoped to the inherited System32 path; other Windows working directories are not forcibly redirected.

## Phase exit criteria

- [x] Full system upgrade and sudo installation
- [x] Wheel administrative access configured
- [x] Sudo privilege elevation tested as `viki`
- [x] Vim and essential utilities installed
- [x] `EDITOR` and `VISUAL` set to Vim
- [x] System32 startup-directory behavior corrected and verified
- [x] `base-devel` metapackage verified

## Out of scope

WSL resource limits, networking and mount policy, VS Code, Python toolchains, AI/ML frameworks, shell framework customization, and backup/recovery remain for later phases.

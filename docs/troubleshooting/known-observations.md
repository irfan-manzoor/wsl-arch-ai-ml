# Known observations and resolutions

## WSL inherited Windows `System32` as the initial working directory

- Observation: The initial root shell prompt showed `system32` after launching WSL from PowerShell at `C:\Windows\system32`.
- Root cause: WSL inherited the current Windows working directory for that launch. This was not the Linux installation path.
- Correction: Added a narrowly scoped Bash startup check to change to `$HOME` only when `$PWD` equals `/mnt/c/Windows/System32` (case-insensitive).
- Verification: A normal `wsl.exe -d ArchLinux` launch from PowerShell at `C:\Windows\system32` produced `/home/viki`.

## `EDITOR` and `VISUAL` initially appeared empty

- Observation: The export statements were present at the end of `~/.bashrc`, but the current shell printed empty values.
- Cause: The current shell had not loaded the updated Bash configuration.
- Correction: Ran `source ~/.bashrc`.
- Verification: User confirmed both values were `vim`.

## `pacman -Qg base-devel` reported no group

- Observation: `pacman -Qg base-devel` returned `error: group 'base-devel' was not found`.
- Cause: The verification command queried package groups, while `base-devel` is installed as a metapackage.
- Correction: Used `pacman -Q base-devel`.
- Verification: Output `base-devel 1-2`.

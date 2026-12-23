Phase 3 complete: Arch Linux system foundation under WSL 2.

Configured sudo via `wheel`, verified elevation as `viki`, installed Vim/Git/base-devel and essential CLI tools, and set Vim as the Bash editor.

Also fixed WSL inheriting `C:\Windows\system32` as the shell's working directory.

Maintenance: `sudo pacman -Syu` — full upgrades, no partial upgrades.

Next: WSL integration and resource management.

Phase 3 of my WSL 2 + Arch Linux development environment is complete.

This phase focused on the system foundation rather than application tooling:

- Completed a full Arch Linux system upgrade and installed `sudo`.
- Configured password-based administrative access through the `wheel` group.
- Verified privilege elevation as the non-root user.
- Installed Vim, Git, `base-devel`, and essential transfer, archive, and documentation utilities.
- Set Vim as the Bash editor through `EDITOR` and `VISUAL`.
- Corrected WSL's inherited `C:\Windows\system32` startup directory with a narrowly scoped Bash startup rule.

A small but useful detail: `base-devel` is an Arch metapackage, not a package group. The correct verification was `pacman -Q base-devel`, rather than `pacman -Qg base-devel`.

The operating principle is to keep the base system minimal and maintain it with full upgrades (`sudo pacman -Syu`), avoiding partial upgrades.

Next: WSL resource and interoperability configuration. VS Code and the AI/ML toolchain are still ahead.

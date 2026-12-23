# Phase 3: Establishing a maintainable Arch Linux system foundation

The Arch Linux distribution is installed under WSL 2, so the next task was to establish a usable and maintainable system baseline before moving into development tooling.

I completed a full package upgrade and installed `sudo`. Administrative access is granted to the `wheel` group through a dedicated `/etc/sudoers.d/10-wheel` drop-in. The configuration was checked with `visudo -c`, and privilege elevation was verified by running `sudo id` as the unprivileged `viki` user.

For the initial command-line baseline, I installed Vim, Git, `base-devel`, curl, wget, archive utilities, and manual-page tools. Vim is the preferred editor through the `EDITOR` and `VISUAL` environment variables in Bash.

One small usability issue surfaced during the setup: launching WSL from PowerShell while the current directory was `C:\Windows\system32` caused that Windows directory to be inherited as the Linux shell's starting location. This was not a storage-placement problem. I added a narrowly scoped Bash startup rule that redirects this specific inherited path to `/home/viki`, while leaving other launch directories untouched.

A package verification command also exposed a useful distinction: `base-devel` is installed as a metapackage, not a package group. Querying it with `pacman -Qg` was therefore incorrect; `pacman -Q base-devel` confirmed the installation.

The resulting baseline is deliberately modest: password-based administrative elevation, a standard development toolchain foundation, Vim, and predictable shell startup behavior. WSL resource tuning, VS Code integration, Python, and AI/ML frameworks remain future work and are not represented as completed.

The maintenance rule is straightforward: use full Arch system upgrades with `sudo pacman -Syu` and avoid partial upgrades.

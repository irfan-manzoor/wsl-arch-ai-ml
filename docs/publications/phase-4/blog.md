# Phase 4 — Blog draft

### WSL 2 resource management and Windows/Linux integration

Phase 4 focused on making the WSL 2 environment predictable without adding unnecessary customization.

The host is a Dell Latitude 7480 with 32 GB RAM and a dual-core/four-thread CPU. I configured WSL with a 20 GB memory ceiling, three logical processors, and 8 GB of swap. The swap file is configured on the dedicated X: volume alongside the Arch Linux distribution.

The effective limits were checked from inside Arch Linux: approximately 19 GiB memory, three CPUs, and 8 GiB swap were reported.

I also verified that the Windows C:, D:, and X: volumes are mounted inside Linux, with DrvFs integration and UID/GID mapping to the `viki` account. Windows command invocation from Linux and Linux-to-Windows path translation were also confirmed.

One small interoperability detail surfaced: `cmd.exe` warns when launched with a UNC working directory and falls back to a Windows directory. The command itself still ran successfully. This is a working-directory limitation, not a broken WSL integration.

The key design decision was restraint: retain WSL's default drive mounting and networking behavior unless a concrete requirement justifies changing it. Active Linux development work will remain on the Linux filesystem rather than Windows-mounted paths.

Next is Phase 5: integrating Visual Studio Code through Remote - WSL.

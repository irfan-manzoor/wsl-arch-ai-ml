# Phase 5 — Blog draft

# VS Code on Windows, Development in Arch Linux: Completing the WSL Workflow

A useful WSL development environment needs more than a Linux distribution. The editor should work against the Linux filesystem and tools while remaining convenient to launch from Windows.

For Phase 5, Visual Studio Code was installed on Windows and the Microsoft Remote - WSL extension was added. VS Code was connected to the existing `ArchLinux` WSL2 distribution and opened at `/home/viki`.

The remote terminal confirmed the expected Linux identity (`viki`), working directory (`/home/viki`), and WSL2 kernel (`6.18.58.1-microsoft-standard-WSL2`). This verifies that the editor is operating in the Linux environment rather than merely editing files through a Windows-mounted path.

The connection can be reopened from PowerShell with:

```powershell
code --remote wsl+ArchLinux /home/viki
```

The result is a practical separation: VS Code runs as a Windows application, while the project workspace and Linux development context remain in Arch Linux. This phase establishes the editor connection; language toolchains, debugging, and AI-assisted development extensions remain separate configuration work.

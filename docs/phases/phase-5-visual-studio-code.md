# Phase 5 — Visual Studio Code integration

**Status:** Complete, based on user-provided installation and remote-terminal output.

## Objective

Install the Windows-side VS Code application and establish remote development inside the existing Arch Linux WSL 2 distribution.

## Installation

**Execution context:** Windows Terminal, PowerShell (non-elevated).

VS Code was installed using the Windows x64 User Installer. The installed version was verified with:

```powershell
code --version
```

Observed:

```text
1.149.1
b26542a094470aaf60ce086474e7ff20588b3d0f
x64
```

The Microsoft Remote - WSL extension was installed and verified:

```powershell
code --install-extension ms-vscode-remote.remote-wsl
code --list-extensions --show-versions
```

Observed extension:

```text
ms-vscode-remote.remote-wsl@1.104.7
```

## Remote connection

**Execution context:** Windows Terminal, PowerShell.

```powershell
code --remote wsl+ArchLinux /home/viki
```

VS Code connected to the registered `ArchLinux` distribution and opened `/home/viki`. The remote integrated terminal returned:

```text
whoami  -> viki
pwd     -> /home/viki
uname -r -> 6.18.58.1-microsoft-standard-WSL2
```

## Outcome and boundaries

The Windows-hosted editor is connected to the Linux-native workspace and terminal. This phase does not establish that Python, language servers, debuggers, AI extensions, Jupyter, or AI/ML frameworks have been installed or configured. Those belong to later phases.

## Phase exit criteria

- [x] VS Code installed on Windows and version verified
- [x] Remote - WSL extension installed and version verified
- [x] Remote connection to `ArchLinux` established
- [x] Remote terminal identity, working directory, and WSL kernel verified

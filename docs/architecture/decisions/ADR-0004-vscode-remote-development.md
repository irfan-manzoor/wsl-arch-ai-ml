# ADR-0004: Windows-hosted Visual Studio Code with Remote - WSL

- Status: Accepted
- Decision date: Not recorded; documented after Phase 5 implementation

## Context

The development environment runs Arch Linux as a WSL 2 distribution named `ArchLinux`. The project requires an IDE while preserving Linux-native source files and tool execution inside the distribution.

## Decision

Install Visual Studio Code on Windows and use Microsoft's `ms-vscode-remote.remote-wsl` extension to connect to the `ArchLinux` distribution. Open Linux workspaces directly in the distribution, using `/home/viki` as the initial workspace location.

Launch the workspace from Windows PowerShell with:

```powershell
code --remote wsl+ArchLinux /home/viki
```

Keep Vim available as the terminal editor. VS Code integration does not replace the Linux shell or imply that language runtimes, debuggers, AI extensions, or framework toolchains are configured.

## Alternatives considered

No formal IDE comparison was recorded. The selected architecture uses the Windows VS Code application with its supported WSL remote extension.

## Consequences

- VS Code's user interface runs on Windows while its remote workspace and terminal operate inside Arch Linux.
- Active Linux project files can remain on the Linux filesystem.
- The WSL extension and VS Code Server become part of the development workflow.
- Language-specific extensions and toolchains remain to be selected in later phases.

## Verification and evidence

Phase 5 verified VS Code 1.149.1 (x64), Remote - WSL extension 1.104.7, remote user `viki`, working directory `/home/viki`, and kernel `6.18.58.1-microsoft-standard-WSL2`. The remote connection was launched with the command shown above.

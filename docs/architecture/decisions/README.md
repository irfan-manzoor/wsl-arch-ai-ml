# Architecture Decision Records

This directory contains accepted and proposed architecture decisions for the WSL 2 + Arch Linux AI/ML development environment. ADRs record durable choices and their trade-offs; they are not a log of every command or package installation.

## Accepted decisions

| ADR | Decision | Status |
|---|---|---|
| [ADR-0001](ADR-0001-storage-and-runtime.md) | WSL 2 runtime, Arch Linux, and storage placement | Accepted |
| [ADR-0002](ADR-0002-wsl-resource-allocation.md) | Conservative WSL resource ceilings and swap placement | Accepted |
| [ADR-0003](ADR-0003-wsl-integration-defaults.md) | Retain default WSL mounts and avoid unneeded integration overrides | Accepted |
| [ADR-0004](ADR-0004-vscode-remote-development.md) | Windows-hosted VS Code with Remote - WSL | Accepted |
| [ADR-0005](ADR-0005-python-runtime-and-environment-isolation.md) | Python 3.14.10 foundation baseline and virtual-environment isolation | Accepted |

## Creating a new ADR

Use [the ADR template](ADR-TEMPLATE.md). Assign the next sequential number. Record only decisions with meaningful architectural consequences. Do not rewrite a superseded accepted ADR; create a new ADR that references it.

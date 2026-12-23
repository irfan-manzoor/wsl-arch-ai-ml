# ADR-0003: Retain default WSL integration settings unless a need is demonstrated

- Status: Accepted
- Decision date: Not recorded; documented after Phase 4 implementation

## Context

The project requires access to Windows files and Windows/Linux command interoperability, while keeping active Linux development work on the Linux filesystem. During Phase 4, the C:, D:, and X: volumes were already mounted under `/mnt/c`, `/mnt/d`, and `/mnt/x`. No concrete mount customization or networking fault was identified.

## Decision

Retain WSL's existing/default automount and integration behavior. Do not add custom mount or networking configuration without a demonstrated requirement. Use Windows-mounted paths for intentional file exchange, not as the default location for active Linux source trees and environments.

## Alternatives considered

Custom mount and networking settings were possible, but no specific requirement justified introducing them during Phase 4.

## Consequences

- The configuration remains smaller and easier to maintain.
- Existing Windows drive access remains available through `/mnt/c`, `/mnt/d`, and `/mnt/x`.
- Networking behavior was not independently tested in Phase 4; retaining defaults must not be interpreted as network validation.
- Future requirements may justify a targeted override and a new ADR.

## Verification and evidence

Phase 4 verified the three drive mounts, read/write access, DrvFs integration, UID/GID mapping, Windows command invocation, and `wslpath` translation. DNS, outbound connectivity, inbound access, and other network behavior were not independently tested.

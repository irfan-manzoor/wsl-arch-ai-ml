# ADR-0002: Conservative WSL resource allocation and swap placement

- Status: Accepted
- Decision date: Not recorded; documented after Phase 4 implementation

## Context

The host has 32 GB RAM and an Intel Core i7-6650U with 2 physical cores and 4 logical processors. WSL 2 hosts the Arch Linux development environment alongside Windows workloads. The project has a dedicated `X:` volume for WSL storage.

## Decision

Configure the global Windows `%USERPROFILE%\.wslconfig` with the following limits:

```ini
[wsl2]
memory=20GB
processors=3
swap=8GB
swapFile=X:\\WSL\\swap.vhdx
```

Treat these values as WSL ceilings/configured swap capacity, not reserved resources or evidence of improved performance. Keep the swap VHDX on the dedicated `X:` volume. Revisit the values only when workload evidence demonstrates a need.

## Alternatives considered

No formal comparison of alternative resource limits was recorded. The selected values were a conservative initial allocation that leaves host resources available to Windows.

## Consequences

- WSL can use up to the configured memory and processor limits, subject to host availability.
- The configured swap capacity is 8 GB and its VHDX resides on `X:`.
- Windows retains resources rather than assigning the full host capacity to WSL.
- These settings may need review if workload characteristics or host hardware change.

## Verification and evidence

Phase 4 command output showed approximately 19 GiB memory, 3 CPUs, and 8 GiB swap from inside Arch Linux. `X:\WSL\swap.vhdx` existed; its observed host-side file length was approximately 36 MiB because the VHDX is dynamically allocated. No benchmark or performance improvement was measured.

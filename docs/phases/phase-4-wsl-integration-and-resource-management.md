# Phase 4 — WSL Integration and Resource Management

**Status:** Implementation completed based on user-provided command output.

## Objective

Configure WSL resource ceilings, keep swap storage on the dedicated WSL volume, and verify the existing Windows/Linux integration without unnecessary customization.

## Changes

### 1. Global WSL resource configuration

Created `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
memory=20GB
processors=3
swap=8GB
swapFile=X:\\WSL\\swap.vhdx
```

Applied the configuration with:

```powershell
wsl.exe --shutdown
```

### 2. Resource verification

Executed:

```powershell
wsl.exe -d ArchLinux --cd ~ --exec whoami
wsl.exe -d ArchLinux --cd ~ --exec free -h
wsl.exe -d ArchLinux --cd ~ --exec nproc
```

Observed:

- User: `viki`
- Memory: approximately 19 GiB
- Swap: 8.0 GiB
- CPU count: 3

The host-side swap file was present at `X:\WSL\swap.vhdx`. Its observed file length was 36 MiB at the time of inspection. This is a dynamically allocated VHDX file; its current host-side length is not the same as its virtual capacity.

### 3. Distribution configuration

Verified `/etc/wsl.conf`:

```ini
[boot]
systemd=true

[user]
default=viki
```

### 4. Windows drive mounts

Verified with:

```bash
findmnt -T /mnt/c -o TARGET,SOURCE,FSTYPE,OPTIONS
findmnt -T /mnt/d -o TARGET,SOURCE,FSTYPE,OPTIONS
findmnt -T /mnt/x -o TARGET,SOURCE,FSTYPE,OPTIONS
```

All three volumes were mounted read/write through WSL's 9p transport with DrvFs integration (`aname=drvfs`). Mount options mapped UID/GID to 1000, corresponding to `viki`.

### 5. Windows/Linux interoperability

Executed from Arch:

```bash
cmd.exe /c ver
wslpath -w /home/viki
```

Windows returned version `10.0.19045.6466`; `wslpath` returned:

```text
\\wsl.localhost\ArchLinux\home\viki
```

`cmd.exe` printed a UNC-current-directory warning and fell back to the Windows directory. The Windows command still executed successfully. This is a working-directory limitation of `cmd.exe`, not a failure of command interoperability.

## Decisions

- Retained default WSL automount behavior.
- Did not add custom networking configuration because no requirement or fault was established.
- Kept active Linux development files on the Linux filesystem, not under `/mnt/x`.
- Did not change `/etc/wsl.conf` beyond the already-established systemd and default-user settings.

## Verification boundaries

Confirmed: resource limits as observed from Linux, default user, systemd setting, presence of swap file at the configured path, C/D/X mounts, Windows command invocation, and path translation.

Not independently tested: network connectivity, inbound access, DNS behavior, or GPU acceleration. No claim is made about those capabilities.

## Phase outcome

Phase 4 implementation is complete for the agreed baseline. Phase 5 can proceed to Visual Studio Code integration.

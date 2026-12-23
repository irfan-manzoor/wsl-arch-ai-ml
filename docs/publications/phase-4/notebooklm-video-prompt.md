# Phase 4 — NotebookLM short-video prompt

Create a concise 2–3 minute technical project update titled “WSL 2 + Arch Linux: Resource Management and Windows Integration — Phase 4”.

Audience: developers, Linux practitioners, and engineers interested in practical WSL development environments.

Narrative:
1. State the objective: configure resource ceilings and verify Windows/Linux integration.
2. Explain the host constraints: Dell Latitude 7480, 32 GB RAM, Intel dual-core/four-thread CPU.
3. Show the actual configuration: 20 GB memory, 3 logical processors, 8 GB swap, with the swap file configured at `X:\\WSL\\swap.vhdx`.
4. Present the observed Linux verification: approximately 19 GiB memory, 3 CPUs, 8 GiB swap.
5. Explain the verified C:, D:, and X: mounts and DrvFs integration.
6. Mention the `cmd.exe` UNC working-directory warning accurately: command execution succeeded after Windows fell back to its own directory.
7. Close with the design principle: keep active Linux projects on the Linux filesystem and avoid unnecessary customization. Preview VS Code Remote - WSL as the next phase, without implying it is already configured.

Visual treatment: clean terminal captures, a simple host/WSL/storage diagram, restrained labels, readable monospace configuration excerpts, and deliberate pacing. Do not invent benchmark charts, performance gains, GPU capability, or network test results. Keep the presentation grounded in the supplied Phase 4 documentation.

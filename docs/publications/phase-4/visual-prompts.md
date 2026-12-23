# Phase 4 — Visual Generation Prompts

Use these prompts to create publication visuals. Keep the technical values exact and do not imply performance gains or capabilities that were not tested. Avoid showing personal account details, file explorer paths beyond the documented `X:\WSL\swap.vhdx`, or fabricated terminal output.

## 1. Blog hero image

**Prompt**

Create a polished 16:9 editorial hero illustration for a technical blog titled “WSL 2 + Arch Linux: Resource Management and Windows Integration”. Show a Windows laptop as the host, with a clear conceptual WSL 2 layer running Arch Linux, and three restrained resource indicators: 20 GB memory limit, 3 logical processors, and 8 GB swap. Include a separate storage volume icon representing the swap file location on X:. Use a modern engineering publication aesthetic, dark neutral background, crisp lines, restrained accent colors, and legible minimal labels. This is a conceptual architecture illustration, not a screenshot. Do not add GPU/CUDA, benchmark charts, speed claims, network topology, or unsupported features. Keep all text correctly spelled and avoid tiny text.

## 2. Blog architecture / storage diagram

**Prompt**

Design a clean, technically accurate diagram on a light background showing: Windows 10 host → WSL 2 → Arch Linux distribution `ArchLinux` → Linux home directory `/home/viki` for active development. Show the Windows C:, D:, and X: volumes mounted under `/mnt/c`, `/mnt/d`, and `/mnt/x` for interoperability. Show `X:\WSL\swap.vhdx` as the configured swap-file location, associated with WSL resource configuration—not as the Linux project workspace. Label the configured ceilings: memory 20 GB, processors 3, swap 8 GB. Make clear these are limits/configured capacity, not guaranteed reservations. Use simple boxes, arrows, clear hierarchy, no invented components, and no GPU.

## 3. LinkedIn visual

**Prompt**

Create a professional 4:5 technical social graphic announcing “Phase 4 complete — WSL integration & resource management”. Feature three large, readable values: “20 GB memory limit”, “3 CPUs”, “8 GB swap”. Add a small secondary line: “Arch Linux on WSL 2 | Windows drive mounts verified”. Use a restrained enterprise engineering style with clean typography and a minimal laptop/terminal motif. Avoid claiming faster performance, benchmark improvements, GPU support, or that VS Code integration is complete. Include “Next: VS Code Remote - WSL” as a small footer.

## 4. X visual card

**Prompt**

Create a compact 16:9 technical update card for X. Main headline: “WSL 2 + Arch Linux | Phase 4”. Center the exact configuration values: “20 GB memory • 3 processors • 8 GB swap”. Supporting text: “Windows/Linux mounts and command interoperability verified”. Minimal terminal-inspired design, strong contrast, uncluttered composition. Do not add benchmark numbers, performance claims, GPU/CUDA, or network verification claims.

## 5. Instagram carousel — 5 slides

**Prompt**

Create a cohesive 5-slide Instagram carousel, 4:5 portrait, about a real WSL 2 + Arch Linux setup. Keep the same typography, spacing, and restrained engineering visual identity across all slides. Use concise, correctly spelled text and diagrams rather than fake terminal screenshots.

Slide 1: “WSL 2 + Arch Linux — Phase 4” / “Resource management & Windows integration”.
Slide 2: “Configured ceilings” / “20 GB memory • 3 processors • 8 GB swap”.
Slide 3: “Swap location” / “X:\WSL\swap.vhdx” / “Dedicated WSL volume”.
Slide 4: “Integration verified” / “C:, D:, X: mounted” / “Windows command + Linux path translation tested”.
Slide 5: “Engineering principle” / “Keep active Linux projects on the Linux filesystem” / “Next: VS Code Remote - WSL”.

Use simple vector-style illustrations: laptop, resource meters, storage volume, mount points, and Linux folder. Do not invent benchmark results, GPU support, network test results, or performance gains. Ensure labels fit within safe margins and remain readable on mobile.

## 6. NotebookLM video thumbnail

**Prompt**

Create a 16:9 YouTube-style thumbnail for a concise technical explainer titled “WSL 2 Resource Management”. Show a laptop with a clean Arch Linux terminal motif and three prominent value labels: “20 GB”, “3 CPUs”, “8 GB swap”. Small subtitle: “Windows + Linux integration”. Use high contrast and uncluttered composition. This is a project update, not a benchmark or tutorial claiming universal optimal settings. Do not include GPU/CUDA symbols, fabricated charts, or speed-up percentages.

## Accuracy / publishing notes

- Treat the graphics as explanatory visuals, not evidence. Use actual terminal screenshots separately only if captured by the user.
- The 20 GB memory, 3 processor, and 8 GB swap values are the configured WSL limits/capacity.
- Linux reported approximately 19 GiB memory, 3 CPUs, and 8 GiB swap.
- Windows drive mounts and command/path interoperability were checked.
- Networking and GPU acceleration were not independently tested.
- Do not present `cmd.exe`’s UNC working-directory warning as a WSL failure; the command completed after Windows changed its working directory.

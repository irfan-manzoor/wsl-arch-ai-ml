# NotebookLM prompt — Phase 3 engineering walkthrough

Create a concise 2–3 minute technical video explaining Phase 3 of a real WSL 2 + Arch Linux development-environment build.

## Audience
Developers, Linux practitioners, and engineers interested in a practical Windows/WSL development setup.

## Narrative
1. **Objective (15–20 seconds):** Explain that this phase established the Arch Linux system foundation before adding IDE and AI/ML tooling.
2. **Administrative access (30–40 seconds):** Describe installing `sudo`, granting password-based administrative access to the `wheel` group through `/etc/sudoers.d/10-wheel`, validating the configuration with `visudo -c`, and confirming privilege elevation as the non-root `viki` user.
3. **Command-line baseline (25–35 seconds):** Cover Vim, Git, `base-devel`, curl/wget, archive tools, and manual-page utilities. Explain that Vim was selected as the preferred terminal editor through Bash's `EDITOR` and `VISUAL` variables.
4. **WSL startup behavior (25–35 seconds):** Explain that launching WSL from `C:\Windows\system32` initially passed that Windows working directory into Linux. A scoped Bash startup rule now redirects only that path to `/home/viki`.
5. **Lessons and maintenance (25–35 seconds):** Explain the `base-devel` metapackage versus package-group query distinction, and state the maintenance rule: use full upgrades with `sudo pacman -Syu`; avoid partial upgrades.
6. **Close (10–15 seconds):** State that WSL resource tuning, VS Code integration, Python, and AI/ML frameworks are future phases, not completed work.

## Visual treatment
Use actual project screenshots and the supplied phase notes as source material. Show authentic terminal captures for `sudo id`, package verification, and `pwd` returning `/home/viki` if those screenshots are supplied. Use a simple layered architecture diagram: Windows 10 → WSL 2 → Arch Linux → `viki` user and command-line foundation. Do not fabricate terminal output, package versions, visual interfaces, benchmark results, or GPU capabilities.

## Style and pacing
Engineering walkthrough, neutral narration, clear labels, moderate pacing, minimal transitions, no generic motivational language, no exaggerated claims. Distinguish verified implementation from planned work throughout.

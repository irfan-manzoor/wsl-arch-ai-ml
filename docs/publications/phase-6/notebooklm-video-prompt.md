# NotebookLM prompt — Phase 6: AI/ML development foundation

Create a concise 3–4 minute technical project walkthrough explaining Phase 6 of a real WSL 2 + Arch Linux AI/ML development environment. The audience is software developers, data practitioners, and engineering-oriented technology leaders.

## Narrative objective

Show how the project moved from a working VS Code Remote - WSL setup to a usable Python, scientific-computing, classical-ML, and Jupyter foundation. Treat this as an engineering implementation walkthrough, not a generic introduction to Linux or machine learning.

## Required factual content

1. Context: Windows 10 host, WSL 2, Arch Linux distribution `ArchLinux`, Windows-hosted VS Code using Remote - WSL.
2. Python baseline: Python 3.14.10, selected as the project's foundation interpreter.
3. Isolation: Arch-managed pip plus a virtual environment at `~/venvs/ai-ml-foundation`; explain why packages are kept out of the system interpreter.
4. Installed stack: NumPy 2.5.5, pandas 3.1.2, SciPy 1.18.1, Matplotlib 3.11.2, scikit-learn 1.10.0, seaborn 0.13.2, JupyterLab 4.6.7, ipykernel 7.4.0.
5. VS Code integration: Microsoft Python and Jupyter extensions in local and WSL contexts; selected interpreter `/home/viki/venvs/ai-ml-foundation/bin/python`; named kernel `Python (ai-ml-foundation)`.
6. Validation: notebook ran NumPy matrix multiplication, pandas descriptive statistics, and scikit-learn linear regression; the prediction for input 6 was 12.0.
7. Engineering nuance: a non-fatal feature-name warning occurred because fitting used a named DataFrame column while prediction used an unnamed array. Explain the cause without presenting it as a failed installation.
8. Reproducibility: a `pip freeze` snapshot was captured, but it does not pin the Python interpreter or full Arch/platform state.
9. Boundaries: no PyTorch, TensorFlow, CUDA, GPU validation, or performance benchmark was performed. GPU capability remains unverified; these are future evaluation topics.

## Structure and pacing

- 0:00–0:25 — Project context and Phase 6 objective.
- 0:25–1:00 — Python 3.14.10 and virtual-environment decision.
- 1:00–1:45 — Scientific/ML packages and why this is a focused foundation.
- 1:45–2:35 — VS Code Remote - WSL, interpreter, and Jupyter kernel.
- 2:35–3:15 — Notebook validation and the feature-name warning.
- 3:15–3:45 — Package snapshot, reproducibility limits, and what remains for Phase 7.

## Visual treatment

Use a restrained engineering-documentary style. Show a simple architecture diagram: Windows host → WSL 2 / Arch Linux → VS Code Remote - WSL → Python virtual environment → Jupyter kernel and scientific/ML packages. Use brief terminal/code excerpts only where they clarify the implementation. Show the package list as a compact graphic and the notebook validation as a sequence of three checks. Avoid fabricated screenshots, invented terminal output, animated performance charts, or generic AI imagery.

## Tone and accuracy constraints

Use clear technical narration with measured pacing. Explain decisions and trade-offs. Do not claim GPU support, speedups, production readiness, complete reproducibility, or successful deep-learning framework installation. Do not imply that all future projects should share one virtual environment. Finish by identifying Phase 7 as the next stage for justified framework and hardware-compatibility evaluation.

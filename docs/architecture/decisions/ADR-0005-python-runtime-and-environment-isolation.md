# ADR-0005: Python runtime baseline and environment isolation

- **Status:** Accepted
- **Decision date:** 2026-12-12
- **Phase:** 6 — AI/ML development foundation

## Context

The project requires a maintainable Python foundation for scientific computing, data science, classical machine learning, and Jupyter-based development inside Arch Linux on WSL 2. Python packages should not be installed indiscriminately into the system interpreter. The environment must also integrate cleanly with VS Code Remote - WSL.

The Arch installation provided Python 3.14.10. The project elected to use that version as its foundation baseline, preferring a current forward-looking baseline while accepting that individual projects may have different compatibility constraints.

## Decision

1. Use Python 3.14.10 as the current project foundation interpreter baseline.
2. Keep OS-managed Python and pip under Arch package management.
3. Install project-level Python packages into virtual environments rather than the system interpreter.
4. Maintain a shared starter environment at `~/venvs/ai-ml-foundation` for foundational tools and initial exploration.
5. Register that environment as the Jupyter kernel `Python (ai-ml-foundation)` and select its interpreter in VS Code.
6. Create separate virtual environments for substantial future projects; choose a project-specific Python version when a dependency requires it rather than forcing all projects onto the foundation version.
7. Capture installed package versions using a `pip freeze` snapshot when recording a validated environment state.

## Consequences

### Benefits

- Separates Python package installation from the Arch system package environment.
- Provides a stable, explicit interpreter path for VS Code and Jupyter.
- Makes the initial environment's package set inspectable and recordable.
- Avoids treating one shared environment as the dependency boundary for every future project.

### Trade-offs and constraints

- A shared foundation environment can accumulate unrelated dependencies if used as the environment for every project; project-specific environments remain the preferred isolation boundary.
- A `pip freeze` file records installed Python distributions but does not pin the Python interpreter, Arch system packages, platform, or exact package artifacts. It is not, by itself, proof of reproducibility.
- Python 3.14.10 is the selected baseline for this project, not a guarantee of compatibility with every library or future workload.
- Arch is rolling release, so the system interpreter and OS packages may evolve during maintenance. A future compatibility need may justify a separately managed Python runtime, but no such additional runtime is introduced by this decision.

## Implementation evidence

Phase 6 created `/home/viki/venvs/ai-ml-foundation`, installed the scientific and classical-ML stack, registered the named Jupyter kernel, selected the interpreter in VS Code, and executed a validation notebook using that environment. The user supplied the environment's `pip freeze` snapshot.

## Revisit when

- A required dependency does not support Python 3.14.10.
- Multiple projects require materially different Python versions or dependency constraints.
- A stronger reproducibility requirement calls for a tool such as a project lockfile manager or containerized build environment.

# Building the AI/ML development foundation on WSL 2 and Arch Linux

Phase 6 focused on a practical Python foundation for scientific computing, data analysis, classical machine learning, and notebook-based development. The objective was not to install every AI framework available. It was to establish a clean, usable baseline inside the Arch Linux WSL environment and make VS Code's remote workflow work against the same interpreter.

## Choosing the Python baseline

The Arch installation provided Python 3.14.10, which I selected as the project's foundation interpreter. The decision is forward-looking, but it is not a requirement that every future project use this exact version. Individual dependencies may impose different compatibility constraints, and those projects should be isolated accordingly.

I installed pip through Arch's package manager and created a dedicated virtual environment at `~/venvs/ai-ml-foundation`. This keeps the foundational Python packages separate from the system interpreter. The initial workspace lives under `~/projects`, inside the Linux filesystem rather than a Windows-mounted directory.

## A focused scientific and ML stack

The foundation environment contains NumPy, pandas, SciPy, Matplotlib, scikit-learn, seaborn, JupyterLab, and ipykernel. The installation was constrained to binary distributions. After installation, `pip check` reported no broken requirements, and imports for all eight top-level packages succeeded.

The versions installed during this run were NumPy 2.5.5, pandas 3.1.2, SciPy 1.18.1, Matplotlib 3.11.2, scikit-learn 1.10.0, seaborn 0.13.2, JupyterLab 4.6.7, and ipykernel 7.4.0.

## Connecting Jupyter to VS Code

I registered the environment as a named Jupyter kernel, `Python (ai-ml-foundation)`. In VS Code, the Microsoft Python and Jupyter extensions were confirmed in both the local and WSL contexts, and the selected interpreter was `/home/viki/venvs/ai-ml-foundation/bin/python`.

The end-to-end notebook validation confirmed that the notebook was running from the intended virtual environment. It performed a NumPy matrix multiplication, generated descriptive statistics with pandas, and fitted a scikit-learn linear regression model. The prediction for a feature value of 6 was 12.0.

The scikit-learn example emitted a non-fatal feature-name warning because the model was fitted with a named DataFrame column and predicted using an unnamed array. The cause was identified; using a DataFrame with the same column name avoids that mismatch. This was a useful reminder that a successful numerical result does not make warnings irrelevant.

## Capturing the environment

I captured the installed Python distributions with `pip freeze` in `~/projects/phase6-validation/requirements.lock.txt`. It records the direct packages and transitive dependencies at the time of capture. It is an environment snapshot, not a complete reproducibility guarantee: it does not pin the Python interpreter, Arch system package state, platform, or package artifacts. A fresh-environment recreation test remains a separate validation step.

## What this phase does not claim

This phase did not install PyTorch or TensorFlow, configure CUDA, establish GPU compatibility, or run performance benchmarks. The machine's GPU capability remains unverified. Those decisions belong in the next phase and must be based on the actual hardware and driver stack rather than assumptions.

The outcome is a working Python, scientific-computing, classical-ML, and Jupyter foundation integrated with VS Code Remote - WSL. It is a starting point for project-specific environments, not a universal dependency environment for every future workload.

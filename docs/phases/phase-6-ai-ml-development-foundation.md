# Phase 6 — AI/ML development foundation

**Status:** Implementation complete, based on user-provided command output and notebook validation. Publication status: pending user review and publication.

## Objective

Establish a practical Python-based scientific computing and machine-learning foundation inside Arch Linux on WSL 2, integrated with the existing Windows-hosted VS Code Remote - WSL workflow. The phase prioritizes an isolated Python environment, a Jupyter kernel, and a compact scientific/ML stack rather than installing multiple deep-learning frameworks.

## Scope and boundaries

Included:

- Python 3.14.10 baseline and pip tooling.
- A shared foundation virtual environment.
- NumPy, pandas, SciPy, Matplotlib, scikit-learn, and seaborn.
- JupyterLab and ipykernel, with a named Jupyter kernel.
- VS Code Python/Jupyter extensions and interpreter selection.
- A Linux-native project workspace and a captured package-version snapshot.

Not included:

- PyTorch, TensorFlow, CUDA configuration, or GPU acceleration setup.
- A GPU compatibility determination or performance benchmark.
- Per-project environments for future projects (the foundation environment is shared; future projects should create their own environments where dependency isolation is needed).
- A full plotting validation or a substantive SciPy numerical-workload test.

The machine's GPU model and CUDA capability remain unverified. No GPU capability is assumed.

## Implementation record

**Execution context:** VS Code integrated terminal connected to WSL `ArchLinux`, logged in as `viki`. Linux-native paths under `/home/viki` were used.

### 1. Baseline and workspace

The existing Arch installation provided:

```text
Python: 3.14.10
Python executable: /usr/sbin/python3
venv: available
Git: 2.56.1
```

The Linux filesystem had approximately 954 GB free at the time of the baseline check. Created workspace directories:

```bash
mkdir -p ~/projects ~/venvs
```

Git was already installed during Phase 3; it was not reinstalled in this phase.

### 2. Install pip

**Privilege:** `sudo` required. This updates Arch packages and installs the distribution-managed pip package.

```bash
sudo pacman -Syu --needed python-pip
```

Observed system pip version: `26.3`.

### 3. Create and activate the foundation virtual environment

```bash
python3 -m venv ~/venvs/ai-ml-foundation
source ~/venvs/ai-ml-foundation/bin/activate
```

Verified environment interpreter and pip:

```text
Python: 3.14.10
Python executable: /home/viki/venvs/ai-ml-foundation/bin/python
pip: 26.2.2
pip location: /home/viki/venvs/ai-ml-foundation/lib/python3.14/site-packages/pip
```

The environment is isolated from the system Python package set. The shell prompt displayed `(ai-ml-foundation)` when activated.

### 4. Install the scientific and ML foundation

**Execution context:** Activated `ai-ml-foundation` virtual environment.

The install was constrained to published binary distributions; source builds were not requested:

```bash
python -m pip install --only-binary=:all: \
  numpy \
  pandas \
  scipy \
  matplotlib \
  scikit-learn \
  seaborn \
  jupyterlab \
  ipykernel
```

The completed environment was subsequently validated by the user. `pip check` reported:

```text
No broken requirements found.
```

Installed direct package versions:

| Package | Version |
|---|---:|
| NumPy | 2.5.5 |
| pandas | 3.1.2 |
| SciPy | 1.18.1 |
| Matplotlib | 3.11.2 |
| scikit-learn | 1.10.0 |
| seaborn | 0.13.2 |
| JupyterLab | 4.6.7 |
| ipykernel | 7.4.0 |

The package import validation succeeded for all eight packages.

### 5. Register a named Jupyter kernel

**Execution context:** Activated `ai-ml-foundation` virtual environment.

```bash
python -m ipykernel install --user \
  --name ai-ml-foundation \
  --display-name "Python (ai-ml-foundation)"
```

Observed result:

```text
Installed kernelspec ai-ml-foundation in /home/viki/.local/share/jupyter/kernels/ai-ml-foundation
```

### 6. Configure the VS Code Python/Jupyter workflow

The following Microsoft extensions were confirmed installed both locally and in the WSL remote context:

- `ms-python.python`
- `ms-toolsai.jupyter`

The selected interpreter was:

```text
/home/viki/venvs/ai-ml-foundation/bin/python
```

The validation notebook used the registered kernel `Python (ai-ml-foundation)`.

### 7. Validate notebook execution end to end

Created and executed:

```text
/home/viki/projects/phase6-validation/environment-validation.ipynb
```

The notebook confirmed that `sys.executable` resolved to the foundation virtual environment and printed the package versions listed above. It also exercised:

- A NumPy matrix multiplication, returning `[[7, 10], [15, 22]]`.
- A pandas DataFrame summary using `describe()`.
- A scikit-learn `LinearRegression` fit and prediction, returning `12.0` for feature value 6.

The prediction emitted a non-fatal scikit-learn feature-name warning because the model was fitted using a DataFrame with the feature name `feature` and prediction was supplied as an unnamed array. The warning's cause is understood; use a DataFrame with the same column name for prediction to avoid it:

```python
model.predict(pd.DataFrame({"feature": [6]}))[0]
```

The output confirms that the notebook kernel executed code from the intended environment. It does not establish plotting output, a SciPy numerical routine, or performance characteristics.

### 8. Capture the installed package snapshot

**Execution context:** Activated `ai-ml-foundation` virtual environment.

```bash
python -m pip freeze > ~/projects/phase6-validation/requirements.lock.txt
```

The user supplied the resulting file contents. It records pinned Python distribution entries, including the eight direct packages and their transitive dependencies. The snapshot is stored in the validation project, not in the repository archive.

This `pip freeze` output is an environment snapshot, not a complete cross-platform lock specification: it does not itself pin the Python interpreter, Arch package state, architecture, or package index artifacts. Reproduction should use the same Python baseline and compatible Linux/WSL platform, and should be verified by installing and testing in a fresh environment.

## Architecture and environment model

```mermaid
flowchart TD
    A[Windows 10 host] --> B[WSL 2: ArchLinux]
    B --> C[Linux home: /home/viki]
    C --> D[VS Code Remote - WSL]
    C --> E[~/venvs/ai-ml-foundation]
    C --> F[~/projects/phase6-validation]
    D --> E
    D --> F
    E --> G[Python 3.14.10]
    G --> H[NumPy / pandas / SciPy]
    G --> I[Matplotlib / seaborn]
    G --> J[scikit-learn]
    G --> K[JupyterLab / ipykernel]
```

## Accepted implementation outcomes

- Python 3.14.10 is the selected foundation interpreter baseline for this project.
- Python packages for this foundation are installed inside a dedicated virtual environment, not into the system interpreter.
- The environment is registered as a named Jupyter kernel and selected in VS Code.
- The initial scientific-computing and classical-ML stack is installed and import-tested.
- The notebook's NumPy, pandas, and scikit-learn operations completed with the recorded outputs.
- A package-version snapshot was captured.

## Limitations and follow-on work

- The shared foundation environment is intended as a starter environment, not a universal dependency environment. Create a dedicated virtual environment for each substantial project, with a project-specific Python version if compatibility requires it.
- Python 3.14.10 is the chosen project baseline, not a claim that it is the newest Python release at all times.
- The `pip freeze` snapshot should be retained with the validation record and refreshed when the environment is intentionally changed.
- Deep-learning frameworks and any GPU/CUDA investigation remain Phase 7 work, subject to actual hardware and driver compatibility.
- Backup/export/recovery and operational maintenance remain Phase 8 work.

## Phase exit criteria

- [x] Python 3.14.10 baseline confirmed.
- [x] pip installed and available.
- [x] Dedicated foundation virtual environment created and activated.
- [x] Required scientific and classical-ML packages installed.
- [x] `pip check` reports no broken requirements.
- [x] All eight top-level packages import successfully.
- [x] Named Jupyter kernel registered.
- [x] VS Code Python and Jupyter extensions confirmed in local and WSL contexts.
- [x] VS Code interpreter and notebook kernel point to the foundation environment.
- [x] Notebook validation completed with NumPy, pandas, and scikit-learn operations.
- [x] Package-version snapshot captured and supplied.
- [ ] Phase 6 publication reviewed and confirmed by the user.

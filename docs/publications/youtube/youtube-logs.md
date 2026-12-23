# log 001 - Phase 0-1

Title: AI/ML Setup on a Dell Latitude 7480 (32GB RAM) | Windows 10 + WSL2 Foundation

Description:

Setting up an old Dell Latitude 7480 as a budget AI/ML machine.

Specs: 32GB RAM, 1TB SSD, Windows 10.
Phase 1 scope: Windows 10 as host and the WSL 2 foundation. The WSL 2 installation was established first; Arch Linux and VS Code Remote - WSL were completed in later phases.

Verified at this point: Windows 10 and the WSL 2 foundation.
Coming next: install and initialize the Arch Linux distribution.

Part 1 of the series.

#AIML #WSL2 #ArchLinux #MachineLearning #Linux

# log 002 - Phase 2

Title: Phase 2: Arch Linux on WSL2 – Drive Setup & User Account (ML Dev Environment)

Description:

Phase 2 of my AI/ML laptop build.

- C: drive is for Windows and apps only
- X: drive stores the WSL distribution virtual disk; active Linux project files reside inside the Linux filesystem
- Created a regular user account (UID 1000, bash, wheel group)

Still to do: sudo, full pacman upgrade, VS Code integration, AI/ML frameworks.

Part 2 of the series.

#ArchLinux #WSL2 #Linux #MachineLearning

# log 003 - Phase 3

Arch Linux on WSL2: Sudo, Essential Packages & Working-Directory Fix (Part 3)

Description:

Phase 3 of my AI/ML laptop build (Dell Latitude 7480, WSL2 + Arch Linux).

What I did:
- Installed sudo and gave the wheel group access
- Added /etc/sudoers.d/10-wheel and checked it with visudo -c
- Installed the basics: vim, git, base-devel, curl, wget, unzip, zip, man-db, less
- Corrected the inherited Windows working directory (`/mnt/c/Windows/System32`) with a scoped `.bashrc` rule
- Rule to follow on Arch: always do a full upgrade with sudo pacman -Syu, never partial upgrades

Coming next:
Phase 4: WSL resource limits & interop
Phase 5: VS Code integration
Phase 6+: Python & AI tools

Part 3 of the series. Watch Part 1 and Part 2 first.

#ArchLinux #WSL2 #Linux #MachineLearning #pacman

# log 004 - Phase 4

WSL2 Resource Limits & Filesystem Setup on a 2-Core Laptop (Arch Linux, Part 4)

Description:

Phase 4 of my AI/ML laptop build (Dell Latitude 7480, Windows 10 Pro + WSL2 + Arch Linux).

In this video:
0:10 Baseline: 32GB RAM, 2 cores / 4 threads, Windows 10 Pro 22H2
0:45 Tuning WSL resource limits (memory, CPU, swap)
2:10 Filesystem boundaries: keep Linux projects on the native ext4 filesystem, not on Windows-mounted drives
Also covered: the cmd.exe UNC path warning and why it happens.

Swap file location: X:\WSL\swap.vhdx

Next: Phase 5, VS Code integration (a seamless Windows IDE).

Part 4 of the series.

#WSL2 #ArchLinux #Linux #MachineLearning #WindowsDev

# log 005 - Phase 5

Title: VS Code & WSL Integration: Connecting Windows to Arch Linux (Phase 5)

Context:
This video shows how to connect VS Code on Windows to Arch Linux through WSL 2. You use the VS Code interface on Windows, while your terminal and project files stay in Linux.

It covers:

Installing VS Code and the Remote - WSL extension
Connecting from PowerShell with code --remote wsl+ArchLinux /home/viki
Checking that you're running as a normal user, not root
What's left for later: Python, AI/ML frameworks, debuggers, AI extensions and the GPU/CUDA check

# log 006 - Phase 6

Title: Set Up a Clean AI/ML Environment on Arch Linux (Python venv + VS Code) | Phase 6

In Phase 6, we build the foundation for AI and machine learning on Arch Linux.

What's covered:

• Creating and activating a Python virtual environment
• Installing NumPy, pandas, SciPy, Matplotlib, scikit-learn, seaborn and JupyterLab
• Setting up VS Code and the Jupyter kernel
• Testing it with matrix math, pandas stats and linear regression
• Fixing a prediction input issue with a named DataFrame
• What pip freeze does and doesn't save


#ArchLinux #MachineLearning #Python
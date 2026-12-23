# Phase 4 — LinkedIn

Phase 4 of my WSL + Arch Linux AI/ML development environment is complete.

I configured conservative WSL 2 resource ceilings on a 32 GB, dual-core/four-thread laptop: 20 GB memory, three logical processors, and 8 GB swap, with the swap file located on the dedicated WSL volume.

I verified the effective limits from Arch Linux, confirmed Windows drive mounts and user mapping, and tested Windows command invocation and path translation.

The engineering choice was to keep the configuration minimal: preserve default mount and networking behavior where no concrete need for customization exists. Linux-native development files will remain on the Linux filesystem.

Next: Visual Studio Code Remote - WSL integration.

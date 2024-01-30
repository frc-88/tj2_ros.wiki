# Prerequisites

This assumes you're running a machine (real or virtual) with Ubuntu 20.04 or higher.
These instructions definitely won't work with Windows or macOS machines.

# Source code

Obtain a copy of `https://github.com/frc-88/tj2_ros`

The best way is to install it via git: `git clone https://github.com/frc-88/tj2_ros.git`

I recommend putting it your home folder.

If you expect to contribute (if you want `git push` to work), consult with the repo owners to add you as a contributor.

# Docker installation (no GPU)

You can check if your machine has a GPU using this command: `lspci | grep -i nvidia`

# Docker installation (GPU)

Install CUDA. This varies from system to system. Follow [NVidia's instructions](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#).

# Prerequisites

This assumes you're running a machine (real or virtual) with Ubuntu 20.04 or higher.
These instructions definitely won't work with Windows or macOS machines.

# Source code

Obtain a copy of `https://github.com/frc-88/tj2_ros`

The best way is to install it via git: `git clone https://github.com/frc-88/tj2_ros.git`

I recommend putting it your home folder.

If you expect to contribute (if you want `git push` to work), consult with the repo owners to add you as a contributor.

# Docker installation (no GPU)

-   Check if your machine has a GPU using this command: `lspci | grep -i nvidia`
-   Install docker dependencies: `~/tj2_ros/docker/workstation/install_docker_dependencies`
-   Build container: `~/tj2_ros/docker/workstation/build_container`
-   Build workspace: `~/tj2_ros/docker/workstation/build_tj2_ros`
-   Now, local commands like rviz and joystick should work.
    -   `~/tj2_ros/shortcuts/launch-rviz porygon`
    -   `~/tj2_ros/shortcuts/run-debug-joystick porygon /dev/input/js0`

# Docker installation (GPU)

Install CUDA. This varies from system to system. Follow [NVidia's instructions](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#).

-   Install docker dependencies: `~/tj2_ros/docker/workstation/install_docker_dependencies`
-   Build container: `~/tj2_ros/docker/workstation/build_training_container`
-   Build workspace: `~/tj2_ros/docker/workstation/build_tj2_ros`

# VS Code

-   Install VS Code: https://code.visualstudio.com/docs/setup/setup-overview
-   Install the Remote Development extension: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack
-   Install docker extension: https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker
-   Open `tj2_ros` in VS Code
-   `Ctrl-Shift-P` `Rebuild and Reopen in Container`

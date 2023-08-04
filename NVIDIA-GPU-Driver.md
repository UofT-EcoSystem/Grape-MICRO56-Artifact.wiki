# Overview

The NVIDIA GPU driver has a kernel space and a user space component. We will be using a customized kernel module while keeping the user space component as it is in the official release.

# Setup Instructions

1. Checkout the `open-gpu-kernel-modules` submodule:

   ```Bash
   git submodule update --init submodules/open-gpu-kernel-modules
   cd submodules/open-gpu-kernel-modules
   ```
1. Download the official NVIDIA GPU driver installer:

   ```Bash
   export NVIDIA_DRIVER_VERSION=525.89.02
   wget https://us.download.nvidia.com/XFree86/Linux-x86_64/${NVIDIA_DRIVER_VERSION}/NVIDIA-Linux-x86_64-${NVIDIA_DRIVER_VERSION}.run
   ```
1. Uninstall all existing GPU driver components:

   ```Bash
   sudo apt-get purge -y "^nvidia*" && sudo apt-get autoremove -y
   sudo nvidia-uninstall
   ```
1. 
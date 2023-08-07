Thank you for your interest in **Grape** 🍇.

- [Installation](#installation)
- [Experiment Workflow](#experiment-workflow)

# Installation

Please note that since part of **Grape** 🍇 involves communicating with the NVIDIA GPU kernel module via the `/proc` filesystem (which, to my best knowledge, cannot be handled easily with Docker), all of the following steps are done natively (i.e., outside the Docker environment). We also assume that the OS is either Ubuntu 20.04 or 22.04.

1. Checkout **Grape**'s 🍇 source code:

   ```Bash
   git clone https://github.com/UofT-EcoSystem/Grape-MICRO56-Artifact
   ```
1. Make sure that common software dependencies are installed properly:

   ```Bash
   ./scripts/Installation/0-install_build_essentials.sh
   ```
   
1. Install our customized NVIDIA GPU driver and then reboot the machine:

   ```Bash
   ./scripts/Installation/1-install_NVIDIA_GPU_driver.sh
   sudo reboot
   ```

   When the machine is rebooted, make sure that the message `NVRM: loading customized kernel module from Grape` appears when running the command `sudo dmesg`. If it does not, reinstall the GPU driver and then reboot again:

   ```Bash
   # Note the `--reinstall` option.
   ./scripts/Installation/1-install_NVIDIA_GPU_driver.sh --reinstall
   sudo reboot
   ```
1. Install CUDA:

   ```Bash
   ./scripts/Installation/2-install_CUDA.sh
   ```
1. Build PyTorch:

   ```Bash
   ./scripts/Installation/3-build_PyTorch.sh
   ```
1. Checkout the HuggingFace Transformers submodule (no building or installation is required):

   ```Bash
   git submodule update --init submodules/transformers
   ```
1. Finally, use the `activate` script to modify the environment variables accordingly:

   ```Bash
   source scripts/Installation/activate
   ```

# Experiment Workflow
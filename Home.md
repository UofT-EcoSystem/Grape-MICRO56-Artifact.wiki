Thank you for your interest in the **Grape** 🍇 project. To reproduce the results in the paper, please follow the steps below:

# Prerequisites

Please note that since part of **Grape** 🍇 involves communicating with the NVIDIA GPU kernel module via the `/proc` filesystem, which, to my best knowledge, cannot be handled easily with Docker. Therefore, all of the following steps are done natively (i.e., outside the Docker environment).

1. Checkout **Grape**'s 🍇 source code:
   ```Bash
   /workspace$ git clone https://github.com/UofT-EcoSystem/Grape-MICRO56-Artifact
   ```
1. Install a customized version of the NVIDIA GPU driver (please refer to [**this page**](./NVIDIA-GPU-Driver).

# Evaluation
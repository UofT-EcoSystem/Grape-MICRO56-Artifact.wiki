Thank you for your interest in **Grape** 🍇.

- [Prerequisites](#prerequisites)
- [Evaluation](#evaluation)

# Prerequisites

Please note that since part of **Grape** 🍇 involves communicating with the NVIDIA GPU kernel module via the `/proc` filesystem (which, to my best knowledge, cannot be handled easily with Docker), all of the following steps are done natively (i.e., outside the Docker environment). We also assume that the OS is either Ubuntu 20.04 or 22.04.

1. Make sure that common software dependencies are installed properly:

   ```Bash
   sudo apt-get update
   sudo apt-get install -y --no-install-recommends git \
        wget \
        curl \
        vim \
        build-essential \
        python3-dev \
        python-is-python3
   wget https://bootstrap.pypa.io/get-pip.py
   python get-pip.py && rm -f get-pip.py

   pip install cmake matplotlib pytest

   sudo ./install_build_essentials.sh
   ```
   
1. Checkout **Grape**'s 🍇 source code:

   ```Bash
   git clone https://github.com/UofT-EcoSystem/Grape-MICRO56-Artifact
   ```
1. Install a customized version of the NVIDIA GPU driver (please refer to [**this page**](./NVIDIA-GPU-Driver)).

# Evaluation
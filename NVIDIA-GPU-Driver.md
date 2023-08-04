- [Overview](#overview)
- [Setup Instructions](#setup-instructions)
- [Verification](#verification)

# Overview

The NVIDIA GPU driver has a kernel space and a user space component. We will be using a customized kernel module while keeping the user space component as it is in the official release.

# Setup Instructions

1. Uninstall all existing NVIDIA GPU driver components:

   ```Bash
   sudo apt-get purge -y "^nvidia*" && sudo apt-get autoremove -y
   sudo nvidia-uninstall
   ```
1. Checkout the `open-gpu-kernel-modules` submodule:

   ```Bash
   git submodule update --init submodules/open-gpu-kernel-modules
   cd submodules/open-gpu-kernel-modules
   ```
1. Download the official driver installer:

   ```Bash
   export NVIDIA_DRIVER_VERSION=525.89.02
   wget https://us.download.nvidia.com/XFree86/Linux-x86_64/${NVIDIA_DRIVER_VERSION}/NVIDIA-Linux-x86_64-${NVIDIA_DRIVER_VERSION}.run
   ```
1. Configure the Linux kernel modules to avoid potential installation and runtime errors:

   <table>
   <tr>
   <th>Command</th><th>Issue Resovled</th>
   </tr>
   <tr>
   <td>

   ```Bash
   echo -e "[ req ] \n\
   default_bits = 4096 \n\
   distinguished_name = req_distinguished_name \n\
   prompt = no \n\
   x509_extensions = myexts \n\

   [ req_distinguished_name ] \n\
   CN = Modules \n\
   \n\
   [ myexts ] \n\
   basicConstraints=critical,CA:FALSE \n\
   keyUsage=digitalSignature \n\
   subjectKeyIdentifier=hash \n\
   authorityKeyIdentifier=keyid" >x509.genkey

   sudo apt-get install openssl
   openssl req -new -nodes -utf8 -sha512 -days 36500 -batch -x509 -config x509.genkey -outform DER -out signing_key.x509 -keyout signing_key.pem
   sudo mv signing_key.pem signing_key.x509 $(find /usr/src/linux-*/certs)
   ```

   </td>
   <td>

   ```
   No such file or directory: bss_file.c
   ```
   when the kernel space component is being installed [1].

   </td>
   </tr>
   <tr>
   <td>

   ```Bash
   sudo echo "\
   blacklist nouveau
   options nouveau modeset=0" > /etc/modprobe.d/blacklist-nouveau.conf
   sudo update-initramfs -u
   ```

   </td>
   <td>

   ```
   The Nouveau kernel driver is currently in use
   ```
   when the user space component is being installed [2].

   </td>
   </tr>
   <tr>
   <td>

   ```Bash
   sudo echo "options nvidia NVreg_OpenRmEnableUnsupportedGpus=1" > /etc/modprobe.d/whitelist-unsupported-gpus.conf
   ```

   </td>
   <td>

   ```
   NVRM: GPU 0000:01:00.0: RmInitAdapter failed!
   ``` 
   when the driver is initialized at runtime (for desktop or workstation GPUs such as NVIDIA RTX 3090) [3].

   </td>
   </tr>
   </table>

   [1] https://superuser.com/q/1214116

   [1] https://askubuntu.com/q/841876

   [2] https://github.com/NVIDIA/open-gpu-kernel-modules#compatible-gpus

1. Build and install the kernel space component of the driver:
   
   ```Bash
   make modules -j
   sudo make modules_install -j
   ```
1. Install the user space component and follow the prompts on the terminal:

   ```Bash
   sudo sh NVIDIA-Linux-x86_64-${NVIDIA_DRIVER_VERSION}.run --no-kernel-modules
   ```
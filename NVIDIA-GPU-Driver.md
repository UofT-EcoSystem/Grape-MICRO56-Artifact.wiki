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
1. Uninstall all existing NVIDIA GPU driver components:

   ```Bash
   sudo apt-get purge -y "^nvidia*" && sudo apt-get autoremove -y
   sudo nvidia-uninstall
   ```
1. Modify the Linux kernel module configurations to avoid installation and runtime errors:

   <table>
   <tr>
   <th>Command</th><th>Issue Resovled</th>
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
   [1]

   </td>
   </tr>
   <tr>
   <td>

   ```Bash
   sudo echo "options nvidia NVreg_OpenRmEnableUnsupportedGpus=1" \
     > /etc/modprobe.d/whitelist-unsupported-gpus.conf
   ```

   </td>
   <td>

   ```
   NVRM: GPU 0000:01:00.0: RmInitAdapter failed!
   ``` 
   (for desktop or workstation GPUs such as NVIDIA RTX 3090) [2]

   </td>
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
   authorityKeyIdentifier=keyid" > x509.genkey

   openssl req -new -nodes -utf8 -sha512 -days 36500 -batch -x509 -config x509.genkey \
     -outform DER -out signing_key.x509 -keyout signing_key.pem
   sudo mv signing_key.pem signing_key.x509 `find /usr/src/*-generic/certs`
   ```

   </td>
   </tr>
   </table>

   [1] https://askubuntu.com/questions/841876/how-to-disable-nouveau-kernel-driver

   [2] https://github.com/NVIDIA/open-gpu-kernel-modules#compatible-gpus
1. Build and install  the customized GPU kernel from source:
   
   ```Bash
   make modules -j
   ```

   ```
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
   authorityKeyIdentifier=keyid" > x509.genkey
   ```
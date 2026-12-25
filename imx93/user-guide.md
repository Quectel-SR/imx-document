# Build Environment & Dependencies

Before starting the build process, ensure your host machine is configured with a compatible Linux environment. This section describes the recommended operating system, required dependencies, and environment configuration for the Yocto/BitBake-based build of the Quectel i.MX 93 platform.

## 1. Host System Requirements

- **Operating System:** A 64-bit Linux distribution is required. Ubuntu 20.04 LTS or 22.04 LTS is highly recommended.
- **Disk Space:** At least 150GB of free disk space is recommended to accommodate the source code, build artifacts, and caches.

## 2. Required Dependencies

Install the essential build tools, development libraries, and Python dependencies required by the Yocto Project / BitBake environment using the following command:

```
# sudo apt-get update
# sudo apt-get install -y gawk wget git diffstat unzip texinfo gcc build-essential \
     chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils \
     iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev xterm \
     locales curl file zstd
```

## 3. Environment Configuration

Ensure your system locale is correctly set up to support UTF-8 encoding, which is required by the build system:

```
# sudo locale-gen en_US.UTF-8
```

Once the environment is prepared and all dependencies are installed, you can proceed with the repository initialization and build steps described in the following section.

## Build

```
# repo init -u https://github.com/Quectel-SR/quectel-manifest \
     -b imx-linux-scarthgap -m qct-imx93-6.6.52-2.2.1.xml
# repo sync -j4

# sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
# ./build.sh srg093xw -j 8
```

Manual image build:

```
# MACHINE=imx93-srg093x DISTRO=fsl-imx-xwayland \
    source sources/meta-quectel-imx93/scripts/qct-setup-release.sh -b build_srg093x
# bitbake qct-image-base
```

## Flashing

Connect the board to the host PC via USB. 
Set the TE-A DIP switch to `1000` to enter download mode.
<img width="610" height="539" alt="image" src="https://github.com/user-attachments/assets/baaa8cce-f53b-46cd-a556-4724d7a2c9b9" />

In the image directory, open a command prompt and run:

```bat
# cd images/imx93-srg093x
# uuu.exe uuu.auto
```

After flashing is complete, set the TE-A DIP switch to `0100` to enter normal boot mode.
<img width="610" height="539" alt="image" src="https://github.com/user-attachments/assets/bab2993e-8ee9-414d-98f2-f92caa4f0ecb" />

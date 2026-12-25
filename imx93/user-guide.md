# User Guide

This document describes the host environment, required dependencies, and the
`repo` tool setup needed before building the Quectel iMX 93 (NXP i.MX 93) Linux
image with the Yocto / BitBake workflow.

---

## 1. Build Environment & Dependencies

Before starting the build process, ensure your host machine is configured with a
compatible Linux environment.

### 1.1 Host System Requirements
- **Operating System:** A 64-bit Linux distribution is required. Ubuntu 20.04 LTS or 22.04 LTS is highly recommended.
- **Disk Space:** At least 150GB of free disk space is recommended to accommodate the source code, build artifacts, and caches.

### 1.2 Required Dependencies
Install the essential build tools, development libraries, and Python dependencies required by the Yocto Project / BitBake environment:

```bash
sudo apt-get update
sudo apt-get install -y gawk wget git diffstat unzip texinfo gcc build-essential \
chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils \
iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev xterm \
locales curl file zstd
```

### 1.3 Environment Configuration
Ensure your system locale correctly supports UTF-8 encoding, which is required by the build system:

```bash
sudo locale-gen en_US.UTF-8
```

---

## 2. Repo Tool Setup

Before initializing the repository, make sure the `repo` tool is properly installed and configured on your host machine.

### 2.1 Install the Repo Tool
Install `repo` via the package manager, or download the script directly:

```bash
# Option A: Install via apt (Ubuntu/Debian)
sudo apt-get install repo

# Option B: Manual installation
mkdir -p ~/.bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
chmod a+x ~/.bin/repo
export PATH="${HOME}/.bin:${PATH}"
```

### 2.2 Version & Python Compatibility
- **Version Check:** Keep your `repo` version up to date. Verify the installation by running `repo --version`.
- **Python Environment:** Modern Yocto builds require **Python 3**. If you encounter `SyntaxError: invalid syntax` during `repo init`, it usually means the `repo` script is trying to use an incompatible Python version (e.g., Python 2). Ensure your system's default `python` points to Python 3, or modify the shebang line in the `repo` script to explicitly use `#!/usr/bin/env python3`.

### 2.3 Git Configuration
The `repo` tool relies on Git. Configure your Git identity to avoid "Committer identity unknown" errors during synchronization:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## 3. Build

Once the environment is prepared and all dependencies are installed, run the following commands to initialize the repository and build the image:

```bash
repo init -u https://github.com/Quectel-SR/quectel-manifest \
     -b imx-linux-scarthgap -m qct-imx93-6.6.52-2.2.1.xml
repo sync -j4

sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
```

### Manual image build:

```bash
MACHINE=imx93-srg093x DISTRO=fsl-imx-xwayland \
     source sources/meta-quectel-imx93/scripts/qct-setup-release.sh -b build_srg093x
bitbake qct-image-base
```


## Flashing

Connect the board to the host PC via USB. 
Set the TE-A DIP switch to `1000` to enter download mode.
<img width="610" height="539" alt="image" src="https://github.com/user-attachments/assets/baaa8cce-f53b-46cd-a556-4724d7a2c9b9" />

In the image directory, open a command prompt and run:

```bat
cd images/imx93-srg093x
uuu.exe uuu.auto
```

After flashing is complete, set the TE-A DIP switch to `0100` to enter normal boot mode.
<img width="610" height="539" alt="image" src="https://github.com/user-attachments/assets/bab2993e-8ee9-414d-98f2-f92caa4f0ecb" />

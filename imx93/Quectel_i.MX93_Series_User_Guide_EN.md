# User Guide

The front and rear views of the SRG093X development board are shown below. For purchasing information, see [QuecMall product page 1](https://www.quecmall.com/goods-detail/2c90800ca29d804001a2a292553400af) and [QuecMall product page 2](https://www.quecmall.com/goods-detail/2c90800ba29d806c01a2a2901e4a009e).

If you are unable to purchase the evaluation board (EVB) or development board through these links, contact Quectel sales or a Field Application Engineer (FAE) directly.

**Front View**

<img width="597" height="448" alt="开发板正" src="https://github.com/user-attachments/assets/5bcd4934-588b-4007-aa96-35184913cb7d" />


**Rear View**

<img width="597" height="448" alt="开发板反" src="https://github.com/user-attachments/assets/fa48e25d-1fac-4d5b-82ae-df7f77640c04" />


This document describes the host environment, required dependencies, and the
`repo` tool setup needed before building the Quectel i.MX 93 (NXP i.MX 93) Linux
image with the Yocto / BitBake workflow.

In the command examples below, `#` is a prompt marker, not part of the command. Do not enter it in either a Linux terminal or Windows Command Prompt.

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
# sudo apt-get update
# sudo apt-get install -y gawk wget git diffstat unzip texinfo gcc build-essential \
     chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils \
     iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev xterm \
     locales curl file zstd
```

### 1.3 Environment Configuration
Ensure your system locale correctly supports UTF-8 encoding, which is required by the build system:

```bash
# sudo locale-gen en_US.UTF-8
```

---

## 2. Repo Tool Setup

Before initializing the repository, make sure the `repo` tool is properly installed and configured on your host machine.

### 2.1 Install the Repo Tool
Install `repo` via the package manager, or download the script directly:

```bash
Option A: Install via apt (Ubuntu/Debian)
# sudo apt-get install repo

Option B: Manual installation
# mkdir -p ~/.bin
# curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
# chmod a+x ~/.bin/repo
# export PATH="${HOME}/.bin:${PATH}"
```

### 2.2 Version & Python Compatibility
- **Version Check:** Keep your `repo` version up to date. Verify the installation by running `# repo --version`.
- **Python Environment:** Modern Yocto builds require **Python 3**. If you encounter `SyntaxError: invalid syntax` during `repo init`, it usually means the `repo` script is trying to use an incompatible Python version (e.g., Python 2). Ensure your system's default `python` points to Python 3, or modify the shebang line in the `repo` script to explicitly use `#!/usr/bin/env python3`.

### 2.3 Git Configuration
The `repo` tool relies on Git. Configure your Git identity to avoid "Committer identity unknown" errors during synchronization:

```bash
# git config --global user.name "Your Name"
# git config --global user.email "you@example.com"
```

---

## 3. Build

Once the environment is prepared and all dependencies are installed, download the source code, then build the image using either the automated build script or the manual build commands.

**Note:** If required files(downloadeds) cannot be downloaded during the build, contact our Field Application Engineer (FAE) to obtain the files for the `downloads` directory.

### 3.1 Download the Source Code

Run the following commands to initialize the repository and synchronize the source code:

```bash
# repo init -u https://github.com/Quectel-SR/quectel-manifest \
     -b imx-linux-scarthgap -m qct-imx93-6.6.52-2.2.1.xml
# repo sync -j4
```

### 3.2 Automated Image Build


```bash
# sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
```

### 3.3 Manual Image Build


```bash
# MACHINE=imx93-srg093x DISTRO=fsl-imx-xwayland \
     source sources/meta-quectel-imx93/scripts/qct-setup-release.sh -b build_srg093x
# bitbake qct-image-base
```


## 4. Flashing

### 4.1 Connect the Board

Connect the board to the host PC via the flashing USB port shown below.
The serial port is used for console access, not for flashing.
Connect a 5 V power supply to the board's power connector.

<img width="597" height="448" alt="烧录线示意" src="https://github.com/user-attachments/assets/e8eba7e5-5265-4143-85ae-791db7ad721f" />


### 4.2 Set the Boot Mode

Set the TE-A DIP switch to `1000` to enter download mode.
<img width="610" height="539" alt="image" src="https://github.com/user-attachments/assets/baaa8cce-f53b-46cd-a556-4724d7a2c9b9" />

### 4.3 Flash the Image

Before flashing, check the firmware package in your image directory. An example package is shown below:
<img width="741" height="189" alt="烧录固件包" src="https://github.com/user-attachments/assets/c22ff435-4f54-4e19-9306-c7832ad19a45" />


In the image directory, open a command prompt and run:

```bat
# cd images/imx93-srg093x
# uuu.exe uuu.auto
```

Alternatively, use the following command to flash the board. Replace the bootloader and image filenames with the actual files in your image directory:

```bat
# uuu.exe -b emmc_all imx-boot-imx93-srg093x-sd.bin-flash_singleboot qct-image-factory-imx93-srg093x.rootfs.wic.zst
```

A successful flash for one board reports `Success 1`, `Failure 0`, and `Done`, as shown below:
<img width="1098" height="180" alt="uuu烧录成功示例" src="https://github.com/user-attachments/assets/3173627b-e385-44da-9a8d-2b68050f8e50" />


After flashing is complete, set the TE-A DIP switch to `0100` to enter normal boot mode.
<img width="610" height="539" alt="image" src="https://github.com/user-attachments/assets/bab2993e-8ee9-414d-98f2-f92caa4f0ecb" />

Connect the board's serial port to the host PC, then open Windows Device Manager. Locate `USB-Enhanced-SERIAL-A CH9114`, as shown below:
<img width="336" height="89" alt="设备管理器串口示例" src="https://github.com/user-attachments/assets/b3334da4-ad52-4724-b8aa-c6b483c7920c" />


Open a serial terminal and select the corresponding port (`COM26` in this example). The port number may vary on your PC. Configure the serial terminal as follows:

- **Baud Rate:** 115200
- **Data Bits:** 8
- **Stop Bits:** 1

Power cycle the board to boot from the flashed image.
For the example image shown below, enter `root` at the login prompt. The Linux shell prompt indicates that the board is ready for command-line access.
<img width="1098" height="431" alt="串口进入示例" src="https://github.com/user-attachments/assets/b87f21bf-41af-4101-bdf1-eed9d7977af0" />

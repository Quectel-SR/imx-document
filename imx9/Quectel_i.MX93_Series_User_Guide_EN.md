# Quectel SRG093X and SRG093XW Linux User Guide

This guide applies to the Quectel SRG093X and SRG093XW modules based on the NXP i.MX 93 processor platform. It describes how to set up the host environment and the `repo` tool, download the source code, build a Linux image with Yocto / BitBake, and flash the image to the development board.

The photos and screenshots in this guide show the SRG093X development board. The connector layout and switch position of the SRG093XW development board may differ.

**Front View**

<img width="597" height="448" alt="SRG093X development board, front view" src="https://github.com/user-attachments/assets/5bcd4934-588b-4007-aa96-35184913cb7d" />

**Rear View**

<img width="597" height="448" alt="SRG093X development board, rear view" src="https://github.com/user-attachments/assets/fa48e25d-1fac-4d5b-82ae-df7f77640c04" />

For purchasing information, see [QuecMall product page 1](https://www.quecmall.com/goods-detail/2c90800ca29d804001a2a292553400af) and [QuecMall product page 2](https://www.quecmall.com/goods-detail/2c90800ba29d806c01a2a2901e4a009e). If you are unable to purchase the development board through these links, contact Quectel sales or a Field Application Engineer (FAE).

---

## 1. Build Environment and Dependencies

### 1.1 Host System Requirements

- **Operating System:** A 64-bit Linux distribution is required. Ubuntu 20.04 LTS or 22.04 LTS is recommended.
- **Disk Space:** At least 150 GB of free disk space is recommended for the source code, build artifacts, and caches.
- **User Account:** Use a regular user account. BitBake does not run as `root`.
- **Flashing PC:** The flashing steps in this guide use a Windows PC.

### 1.2 Required Dependencies

Install the build tools, development libraries, and Python packages:

```bash
sudo apt-get update
sudo apt-get install -y gawk wget git diffstat unzip texinfo gcc build-essential \
     chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils \
     iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev xterm \
     locales curl file zstd lz4 less poppler-utils
```

`less` and `poppler-utils` are used to display the license agreements during the build setup.

### 1.3 Locale Configuration

The build system requires the `en_US.UTF-8` locale:

```bash
sudo locale-gen en_US.UTF-8
```

---

## 2. Repo Tool Setup

### 2.1 Install the Repo Tool

**Option A: Download the script (recommended)**

```bash
mkdir -p ~/.bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
chmod a+x ~/.bin/repo
export PATH="${HOME}/.bin:${PATH}"
```

The `export` command applies only to the current terminal. To make it permanent, add it to `~/.bashrc`.

**Option B: Install with apt, if your distribution provides the package**

```bash
sudo apt-get install repo
```

### 2.2 Check the Version

```bash
repo --version
```

The `repo` tool requires Python 3. If `SyntaxError: invalid syntax` appears during `repo init`, the script is probably running with Python 2. Change the first line of the `repo` script to `#!/usr/bin/env python3`.

### 2.3 Git Configuration

Configure your Git identity to avoid "Committer identity unknown" errors during synchronization:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## 3. Build

### 3.1 Download the Source Code

Create a working directory, then initialize the repository and synchronize the source code:

```bash
mkdir -p ~/quectel-imx93
cd ~/quectel-imx93
repo init -u https://github.com/Quectel-SR/quectel-manifest \
     -b imx-linux-scarthgap -m qct-imx93-6.6.52-2.2.1.xml
repo sync -j4
```

Run the build commands below from this working directory. SRG093X and SRG093XW use the same source code but different build parameters:

| Module | `build.sh` parameter | `MACHINE` | Build directory |
|---|---|---|---|
| SRG093X | `srg093x` | `imx93-srg093x` | `build_srg093x` |
| SRG093XW | `srg093xw` | `imx93-srg093xw` | `build_srg093xw` |

### 3.2 Accept the License Agreements

The first build displays several license agreements in the terminal: the NXP BSP and onsemi AP1302 licenses, and also the UUU license when you use `build.sh`. For each license, read the text, press `q` to close it, then enter `y` to accept. The build stops if a license is not accepted.

### 3.3 Automated Build (Recommended)

The script sets up the build environment, builds the image, and packages the files needed for flashing.

For SRG093X:

```bash
sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
```

For SRG093XW:

```bash
sources/meta-quectel-imx93/scripts/build.sh srg093xw -j 8
```

`-j` sets the number of parallel jobs. Use a smaller value if the host runs out of memory.

The firmware package is generated in `images/imx93-srg093x` or `images/imx93-srg093xw`. It includes the bootloader, the system image, `uuu.exe`, and `uuu.auto`.

### 3.4 Manual Build

Use the manual build to run BitBake commands yourself, for example during development. The following example is for SRG093X. For SRG093XW, use the values in the table in [section 3.1](#31-download-the-source-code).

```bash
MACHINE=imx93-srg093x DISTRO=fsl-imx-xwayland \
     source sources/meta-quectel-imx93/scripts/qct-setup-release.sh -b build_srg093x
bitbake qct-image-base
```

If you use SWUpdate, also build the SWUpdate image:

```bash
bitbake swupdate-image
```

To continue in a new terminal, run the following commands before using BitBake:

```bash
cd ~/quectel-imx93
source setup-environment build_srg093x
```

The manual build does not create the `images` directory, `uuu.exe`, or `uuu.auto`. The output files are in `build_srg093x/tmp/deploy/images/imx93-srg093x`. To flash them, see [Method 2](#method-2-flash-with-specified-files) in section 4.4.

### 3.5 If a Download Fails

If required files cannot be downloaded during the build, contact a Quectel FAE to obtain them, and place them in the `downloads` directory under the working directory.

<br>

> Wi-Fi/BT, HaLow, and cellular support are not included in the public source tree. If you need these features, please contact your Quectel FAE or email support@quectel.com.

---

## 4. Flashing

### 4.1 Copy the Firmware to the Windows PC

- **Automated build:** Copy the entire `images/imx93-srg093x` or `images/imx93-srg093xw` directory.
- **Manual build:** Copy the `.bin-flash_singleboot` and `.wic.zst` files from the output directory to a new folder. Download [uuu.exe 1.5.233](https://github.com/nxp-imx/mfgtools/releases/download/uuu_1.5.233/uuu.exe) from the NXP GitHub repository to the same folder.

An example firmware package from an automated build is shown below. File names vary by image and module. The system image built in section 3 starts with `qct-image-base`.

<img width="741" height="189" alt="固件" src="https://github.com/user-attachments/assets/c1c45084-a2ef-497d-9221-fb7cc7199b84" />

### 4.2 Set the Download Mode

1. Turn off the board power.
2. Set the TE-A DIP switch to `1000` to enter download mode.

<img width="610" height="539" alt="DIP switch setting for download mode" src="https://github.com/user-attachments/assets/baaa8cce-f53b-46cd-a556-4724d7a2c9b9" />

### 4.3 Connect the Board

1. Connect the flashing USB port of the board to the Windows PC. The serial port is used for console access, not for flashing.
2. Connect a 5 V power supply to the power connector, then turn on the board.

In the photo below, the power connector is at the upper right. On the left side, the upper USB cable connects to the serial port, and the lower USB cable connects to the flashing port.

<img width="597" height="448" alt="接口示例_EN" src="https://github.com/user-attachments/assets/32b78af5-537b-4da1-96e5-75d15c12781b" />

### 4.4 Flash the Image

Open Command Prompt in the firmware folder on the Windows PC, then use one of the following methods.

#### Method 1: Flash with uuu.auto

Use this method with the firmware package from an automated build:

```bat
.\uuu.exe uuu.auto
```

#### Method 2: Flash with Specified Files

Use this method with files from an automated or manual build. For SRG093XW, replace `srg093x` with `srg093xw` in the file names.

```bat
.\uuu.exe -b emmc_all imx-boot-imx93-srg093x-sd.bin-flash_singleboot qct-image-base-imx93-srg093x.rootfs.wic.zst
```

When one board is flashed successfully, the tool displays `Success 1`, `Failure 0`, and `Done`. The file names in the screenshot are examples:

<img width="1098" height="180" alt="Example of a successful flash" src="https://github.com/user-attachments/assets/3173627b-e385-44da-9a8d-2b68050f8e50" />

### 4.5 Boot the Board

1. Turn off the board power.
2. Set the TE-A DIP switch to `0100` to enter normal boot mode.

   <img width="610" height="539" alt="DIP switch setting for normal boot mode" src="https://github.com/user-attachments/assets/bab2993e-8ee9-414d-98f2-f92caa4f0ecb" />

3. Connect the serial port of the board to the Windows PC.
4. Turn on the board, then open Windows Device Manager and locate `USB-Enhanced-SERIAL-A CH9114`. If it is not listed, install the CH9114 driver.

   <img width="336" height="89" alt="CH9114 serial ports in Device Manager" src="https://github.com/user-attachments/assets/b3334da4-ad52-4724-b8aa-c6b483c7920c" />

5. Open a serial terminal and select the corresponding port. The port is `COM26` in this example and may differ on your PC. Use the following settings:

   | Setting | Value |
   |---|---|
   | Baud rate | 115200 |
   | Data bits | 8 |
   | Parity | None |
   | Stop bits | 1 |
   | Flow control | None |

6. Turn the board off and on again to view the complete boot log.
7. At the login prompt, enter `root`. No password is required. The Linux shell prompt indicates that the board is ready for use.

 <img width="2001" height="786" alt="串口进入示例_EN" src="https://github.com/user-attachments/assets/26e07102-6f9c-4b75-bef4-f5bab1f8e379" />


> **Note:** This image has debugging features enabled and allows `root` login without a password. Use it only for development and evaluation, not for production.

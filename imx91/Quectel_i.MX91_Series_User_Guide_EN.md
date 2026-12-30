# Quectel SRG091X and SRG091XW Linux User Guide

This guide applies to the Quectel SRG091X and SRG091XW modules based on the NXP i.MX 91 processor platform. It describes how to set up the host environment and the `repo` tool, download the source code, build a Linux image with Yocto / BitBake, and flash the image to the development board.

The photos and screenshots in this guide show the SRG091X development board. The connector layout and switch position of the SRG091XW development board may differ.

**Front View**

<img width="597" height="448" alt="开发板正" src="https://github.com/user-attachments/assets/106a0d2b-0cd9-42fd-b198-eeea16f33634" />

**Rear View**

<img width="597" height="448" alt="开发板反" src="https://github.com/user-attachments/assets/79e3a2e0-c478-4fdd-bd00-14abd00172b7" />

For purchasing information,contact Quectel sales or a Field Application Engineer (FAE).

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
mkdir -p ~/quectel-imx91
cd ~/quectel-imx91
repo init -u https://github.com/Quectel-SR/quectel-manifest \
          -b imx-linux-scarthgap \
          -m qct-imx91-6.6.52-2.2.1.xml
repo sync -j4
```

Run the build commands below from this working directory. SRG091X and SRG091XW use the same source code but different build parameters:

| Module | `build.sh` parameter | `MACHINE` | Build directory |
|---|---|---|---|
| SRG091X | `srg091x` | `imx91-srg091x` | `build_srg091x` |
| SRG091XW | `srg091xw` | `imx91-srg091xw` | `build_srg091xw` |

### 3.2 Accept the License Agreements

The first build displays license agreements for the relevant components in the terminal, and also the UUU license when you use `build.sh`. For each license, read the text, press `q` to close it, then enter `y` to accept. The build stops if a license is not accepted.

### 3.3 Automated Build (Recommended)

The script sets up the build environment, builds the image, and packages the files needed for flashing.

For SRG091X:

```bash
sources/meta-quectel-imx91/scripts/build.sh srg091x -j 8
```

For SRG091XW:

```bash
sources/meta-quectel-imx91/scripts/build.sh srg091xw -j 8
```

`-j` sets the number of parallel jobs. Use a smaller value if the host runs out of memory.

The firmware package is generated in `images/imx91-srg091x` or `images/imx91-srg091xw`. It includes the bootloader, the system image, `uuu.exe`, and `uuu.auto`.

### 3.4 Manual Build

Use the manual build to run BitBake commands yourself, for example during development. The following example is for SRG091X. For SRG091XW, use the values in the table in [section 3.1](#31-download-the-source-code).

```bash
MACHINE=imx91-srg091x DISTRO=fsl-imx-xwayland \
     source sources/meta-quectel-imx91/scripts/qct-setup-release.sh -b build_srg091x
bitbake qct-image-base 
```

To rebuild the SWUpdate image separately, run:

```bash
bitbake swupdate-image
```

To continue in a new terminal, run the following commands before using BitBake:

```bash
cd ~/quectel-imx91
source setup-environment build_srg091x
```

The manual build does not create the `images` directory, `uuu.exe`, or `uuu.auto`. The output files are in `build_srg091x/tmp/deploy/images/imx91-srg091x`. To flash them, see [Method 2](#method-2-flash-with-specified-files) in section 4.4.

### 3.5 If a Download Fails

If required files cannot be downloaded during the build, contact a Quectel FAE to obtain them, and place them in the `downloads` directory under the working directory.

<br>

> Wi-Fi/BT, HaLow, and cellular support are not included in the public source tree. If you need these features, please contact your Quectel FAE or email support@quectel.com.

---

## 4. Flashing

### 4.1 Copy the Firmware to the Windows PC

- **Automated build:** Copy the entire `images/imx91-srg091x` or `images/imx91-srg091xw` directory.
- **Manual build:** Copy the `.bin-flash_singleboot` and `.wic.zst` files from the output directory to a new folder. Download [uuu.exe 1.5.233](https://github.com/nxp-imx/mfgtools/releases/download/uuu_1.5.233/uuu.exe) from the NXP GitHub repository to the same folder.

An example firmware package from an automated build is shown below. File names vary by image and module. The system image built in section 3 starts with `qct-image-base`.

<img width="741" height="189" alt="固件包" src="https://github.com/user-attachments/assets/dbb984af-f68b-4941-9821-e4d5dd2cb51f" />

### 4.2 Set the Download Mode

1. Turn off the board power.
2. Set the BOOT DIP switch to `1000` to enter download mode.

<img width="539" height="610" alt="烧录站位" src="https://github.com/user-attachments/assets/e8efd36b-53c6-42fb-8123-b681215fbd80" />

### 4.3 Connect the Board

1. Connect the flashing USB port of the board to the Windows PC. The serial port is used for console access, not for flashing.
2. Connect a 5 V power supply to the power connector, then turn on the board.

In the photo below, the power connector is at the upper right. On the left side, the upper USB cable connects to the serial port, and the lower USB cable connects to the flashing port.

<img width="448" height="597" alt="接线示意图" src="https://github.com/user-attachments/assets/8eb330b4-70c5-4163-b81e-a0da99f7eb19" />

### 4.4 Flash the Image

Open Command Prompt in the firmware folder on the Windows PC, then use one of the following methods.

#### Method 1: Flash with uuu.auto

Use this method with the firmware package from an automated build:

```bat
.\uuu.exe uuu.auto
```

#### Method 2: Flash with Specified Files

Use this method with files from an automated or manual build. For SRG091XW, replace `srg091x` with `srg091xw` in the file names.

```bat
.\uuu.exe -b emmc_all imx-boot-imx91-srg091x-sd.bin-flash_singleboot qct-image-base-imx91-srg091x.rootfs.wic.zst
```

When one board is flashed successfully, the tool displays `Success 1`, `Failure 0`, and `Done`. The file names in the screenshot are examples:

<img width="1103" height="184" alt="uuu烧录成功" src="https://github.com/user-attachments/assets/9009f45a-679d-4a3d-9219-f84a19e1b0f6" />


### 4.5 Boot the Board

1. Turn off the board power.
2. Set the BOOT DIP switch to `0100` to enter normal boot mode.

   <img width="610" height="539" alt="正常使用站位" src="https://github.com/user-attachments/assets/9f2be683-e923-48f4-a14f-8751ce0b51c9" />

3. Connect the serial port of the board to the Windows PC.
4. Turn on the board, then open Windows Device Manager and locate `USB-Enhanced-SERIAL-A CH9114`. If it is not listed, install the CH9114 driver.

   <img width="336" height="89" alt="设备管理器串口示例" src="https://github.com/user-attachments/assets/5f50c1cc-12f0-4631-bb8b-24e9e68746d5" />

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

 <img width="932" height="162" alt="串口进入" src="https://github.com/user-attachments/assets/e85c00c6-1f39-4c0d-8488-bd6e4fa1b1ba" />


> **Note:** This image has debugging features enabled and allows `root` login without a password. Use it only for development and evaluation, not for production.

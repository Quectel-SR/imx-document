# Quectel SRG093X and SRG093XW Cortex-M33 Guide

This document describes how to run the included Cortex-M33 demos on SRG093X and SRG093XW, and how to build your own FreeRTOS or Zephyr firmware.

## 1. Overview

The i.MX 93 processor has a Cortex-M33 core that runs independently of Linux at up to 250 MHz. It is suitable for real-time control and low-power tasks. There are two ways to start it:

| Method | Started by | File type | Typical use |
|---|---|---|---|
| U-Boot | `bootaux` | `.bin` | Firmware that must run before Linux starts |
| Linux | remoteproc | `.elf` | Firmware that Linux starts, stops, or replaces |

### Memory

The firmware normally runs from the tightly coupled memory (TCM). The two cores see the same code TCM at different addresses:

| Memory | Address seen by Cortex-A55 | Address seen by Cortex-M33 | Size |
|---|---|---|---|
| Code TCM | `0x201E0000` | `0x1FFE0000` | 128 KB |
| DDR | `0x80000000` | `0x80000000` | 1 GB: up to `0xBFFFFFFF`. 2 GB: up to `0xFFFFFFFF` |

U-Boot runs on the Cortex-A55, so it copies the firmware to `0x201E0000`. The Cortex-M33 then starts from `0x1FFE0000`.

### Serial Port

Open `USB-Enhanced-SERIAL-B` with 115200 baud, 8 data bits, no parity, and 1 stop bit to view the Cortex-M33 output.

## 2. Start from U-Boot

The boot partition of the default image contains demo firmware in `mcore-demos`. Stop the boot process, enter the U-Boot command line, and list the files:

```text
fatls mmc 0:1 mcore-demos
```

Then load the firmware into DDR, copy it to the TCM, and start the Cortex-M33:

```text
fatload mmc 0:1 0x80000000 mcore-demos/imx93-11x11-evk_m33_TCM_power_mode_switch.bin
cp.b 0x80000000 0x201e0000 0x10000
bootaux 0x1ffe0000 0
```

- `mmc 0:1` is the boot partition on eMMC. For an SD card, use `mmc 1:1`.
- `0x10000` is the number of bytes to copy (64 KB). It must not be smaller than the firmware file. The maximum is `0x20000`.

To start Linux while the Cortex-M33 is running, first run `run prepare_mcore`, and then `run bootcmd`. This keeps the clocks used by the Cortex-M33 enabled in Linux.

## 3. Start from Linux

Check that the `.elf` demo files are in the image:

```bash
ls /lib/firmware/*m33*.elf
```

If no file is found, add the following line to `conf/local.conf`, then rebuild the image:

```bitbake
IMAGE_INSTALL:append = " imx-m33-demos"
```

Start the message echo demo, which uses RPMsg for communication between the cores:

```bash
modprobe imx_rpmsg_tty
echo imx93-11x11-evk_m33_TCM_rpmsg_lite_str_echo_rtos.elf > /sys/class/remoteproc/remoteproc0/firmware
echo start > /sys/class/remoteproc/remoteproc0/state
```

Send a message from Linux to the Cortex-M33:

```bash
ls /dev/ttyRPMSG*
echo "test123" > /dev/ttyRPMSG30
dmesg | tail
```

The message appears on the Cortex-M33 serial port and is returned to Linux. Stop the core before loading other firmware:

```bash
echo stop > /sys/class/remoteproc/remoteproc0/state
```

## 4. Develop with FreeRTOS

1. Open the [MCUXpresso SDK Builder](https://mcuxpresso.nxp.com/select) and search for `imx93`. Select the `MCIMX93-EVK` board or the `MIMX9332xxxxM` processor.
2. Select Linux as the host and Arm GCC as the toolchain. Add the middleware that you need, such as FreeRTOS and Multicore, then build and download the SDK. The source document uses SDK 25.09.00.
3. Build an example, for instance the RPMsg echo demo:

```bash
export ARMGCC_DIR=/path/to/arm-gnu-toolchain
cd <sdk>/boards/mcimx93evk/multicore_examples/rpmsg_lite_str_echo_rtos/remote/armgcc
./build_all.sh
```

4. Copy the `.bin` file to the `mcore-demos` directory of the boot partition, or copy the `.elf` file to `/lib/firmware`, then start it as described above.

To include the firmware in every build, add a recipe to your own layer that installs the `.elf` file and deploys the `.bin` file. Do not modify the NXP layers directly.

## 5. Develop with Zephyr

### 5.1 Set Up the Environment

Follow the [Zephyr Getting Started Guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html). On Windows, you can also use [MCUXpresso for VS Code](https://www.nxp.com/design/design-center/training/TIP-GETTING-STARTED-WITH-MCUXPRESSO-FOR-VS-CODE) with MCUXpresso Installer, and select `Zephyr Developer` and `MCUXpresso SDK Developer`.

### 5.2 Build for the Cortex-M33

```bash
west build -p always -b frdm_imx93/mimx9352/m33 samples/hello_world
```

The output is `build/zephyr/zephyr.bin` and `build/zephyr/zephyr.elf`. This target is for an NXP board. Before using peripherals, check the pin settings against the SRG093X series hardware and create your own board definition if necessary.

Copy the firmware to the eMMC boot partition from Linux on the board:

```bash
mount /dev/mmcblk0p1 /mnt
cp zephyr.bin /mnt/mcore-demos/
sync
umount /mnt
```

For an SD card, use `/dev/mmcblk1p1`. Then restart the board and start the firmware in U-Boot:

```text
fatload mmc 0:1 0x80000000 mcore-demos/zephyr.bin
cp.b 0x80000000 0x201e0000 0x10000
bootaux 0x1ffe0000 0
```

### 5.3 Run Zephyr on the Cortex-A55

Zephyr can also run on the Cortex-A55 instead of Linux. For a module with 1 GB of DDR, add these lines to `prj.conf`:

```text
CONFIG_SRAM_BASE_ADDRESS=0x80000000
CONFIG_KERNEL_VM_BASE=0x80000000
```

Build the image:

```bash
west build -p always -b frdm_imx93/mimx9352/a55 samples/hello_world
```

Copy `zephyr.bin` to the root of the boot partition, then run it in U-Boot:

```text
fatload mmc 0:1 0x80000000 zephyr.bin
dcache flush
icache flush
go 0x80000000
```

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [M33 Development Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG093X%E7%B3%BB%E5%88%97_M33_%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

# Quectel SRG093X 和 SRG093XW Cortex-M33 指南

本文介绍如何在 SRG093X 和 SRG093XW 上运行自带的 Cortex-M33 示例，以及编译自己的 FreeRTOS 或 Zephyr 固件。

## 1. 概述

i.MX 93 处理器包含一个 Cortex-M33 核，独立于 Linux 运行，最高频率为 250 MHz，适合实时控制和低功耗任务。启动方式有两种：

| 方式 | 启动者 | 文件类型 | 典型用途 |
|---|---|---|---|
| U-Boot | `bootaux` | `.bin` | 需要在 Linux 启动前运行的固件 |
| Linux | remoteproc | `.elf` | 由 Linux 启动、停止或更换的固件 |

### 内存

固件通常在 TCM（Tightly Coupled Memory）中运行。两个核访问同一段代码 TCM 时使用不同的地址：

| 内存 | Cortex-A55 访问地址 | Cortex-M33 访问地址 | 容量 |
|---|---|---|---|
| 代码 TCM | `0x201E0000` | `0x1FFE0000` | 128 KB |
| DDR | `0x80000000` | `0x80000000` | 1 GB：至 `0xBFFFFFFF`；2 GB：至 `0xFFFFFFFF` |

U-Boot 运行在 Cortex-A55 上，因此将固件复制到 `0x201E0000`，随后 Cortex-M33 从 `0x1FFE0000` 启动。

### 串口

打开 `USB-Enhanced-SERIAL-B` 查看 Cortex-M33 的输出，参数为 115200 波特率、8 位数据位、无校验、1 位停止位。

## 2. 从 U-Boot 启动

默认镜像的 Boot 分区在 `mcore-demos` 目录中包含示例固件。中断启动过程，进入 U-Boot 命令行并列出文件：

```text
fatls mmc 0:1 mcore-demos
```

然后将固件加载到 DDR，复制到 TCM，并启动 Cortex-M33：

```text
fatload mmc 0:1 0x80000000 mcore-demos/imx93-11x11-evk_m33_TCM_power_mode_switch.bin
cp.b 0x80000000 0x201e0000 0x10000
bootaux 0x1ffe0000 0
```

- `mmc 0:1` 为 eMMC 的 Boot 分区，使用 SD 卡时为 `mmc 1:1`。
- `0x10000` 为复制的字节数（64 KB），不能小于固件文件大小，最大为 `0x20000`。

如需在 Cortex-M33 运行的同时启动 Linux，请先执行 `run prepare_mcore`，再执行 `run bootcmd`，以便 Linux 保持 Cortex-M33 所用的时钟处于开启状态。

## 3. 从 Linux 启动

检查镜像中是否包含 `.elf` 示例文件：

```bash
ls /lib/firmware/*m33*.elf
```

如果没有找到文件，请在 `conf/local.conf` 中添加以下内容并重新编译镜像：

```bitbake
IMAGE_INSTALL:append = " imx-m33-demos"
```

启动消息回传示例，该示例通过 RPMsg 实现核间通信：

```bash
modprobe imx_rpmsg_tty
echo imx93-11x11-evk_m33_TCM_rpmsg_lite_str_echo_rtos.elf > /sys/class/remoteproc/remoteproc0/firmware
echo start > /sys/class/remoteproc/remoteproc0/state
```

从 Linux 向 Cortex-M33 发送消息：

```bash
ls /dev/ttyRPMSG*
echo "test123" > /dev/ttyRPMSG30
dmesg | tail
```

消息会显示在 Cortex-M33 串口上，并回传给 Linux。加载其他固件前，请先停止该核：

```bash
echo stop > /sys/class/remoteproc/remoteproc0/state
```

## 4. 使用 FreeRTOS 开发

1. 打开 [MCUXpresso SDK Builder](https://mcuxpresso.nxp.com/select) 并搜索 `imx93`，选择 `MCIMX93-EVK` 开发板或 `MIMX9332xxxxM` 处理器。
2. 主机选择 Linux，工具链选择 Arm GCC，添加所需的中间件（例如 FreeRTOS 和 Multicore），然后构建并下载 SDK。原文档使用的版本为 SDK 25.09.00。
3. 编译示例，例如 RPMsg 回传示例：

```bash
export ARMGCC_DIR=/path/to/arm-gnu-toolchain
cd <sdk>/boards/mcimx93evk/multicore_examples/rpmsg_lite_str_echo_rtos/remote/armgcc
./build_all.sh
```

4. 将 `.bin` 文件复制到 Boot 分区的 `mcore-demos` 目录，或将 `.elf` 文件复制到 `/lib/firmware`，然后按上述方法启动。

如需在每次编译时自动包含该固件，请在自有 layer 中新增 recipe，安装 `.elf` 文件并部署 `.bin` 文件。请勿直接修改 NXP layer。

## 5. 使用 Zephyr 开发

### 5.1 搭建环境

请参考 [Zephyr 入门指南](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)。在 Windows 上，也可以使用 [MCUXpresso for VS Code](https://www.nxp.com/design/design-center/training/TIP-GETTING-STARTED-WITH-MCUXPRESSO-FOR-VS-CODE) 配合 MCUXpresso Installer，并勾选 `Zephyr Developer` 和 `MCUXpresso SDK Developer`。

### 5.2 编译 Cortex-M33 固件

```bash
west build -p always -b frdm_imx93/mimx9352/m33 samples/hello_world
```

输出文件为 `build/zephyr/zephyr.bin` 和 `build/zephyr/zephyr.elf`。该编译目标对应 NXP 开发板。使用外设前，请对照 SRG093X 系列硬件检查引脚配置，必要时创建自己的 board 定义。

在开发板的 Linux 中，将固件复制到 eMMC 的 Boot 分区：

```bash
mount /dev/mmcblk0p1 /mnt
cp zephyr.bin /mnt/mcore-demos/
sync
umount /mnt
```

使用 SD 卡时，设备为 `/dev/mmcblk1p1`。然后重启开发板，并在 U-Boot 中启动固件：

```text
fatload mmc 0:1 0x80000000 mcore-demos/zephyr.bin
cp.b 0x80000000 0x201e0000 0x10000
bootaux 0x1ffe0000 0
```

### 5.3 在 Cortex-A55 上运行 Zephyr

Zephyr 也可以代替 Linux 运行在 Cortex-A55 上。对于 1 GB DDR 的模组，请在 `prj.conf` 中添加：

```text
CONFIG_SRAM_BASE_ADDRESS=0x80000000
CONFIG_KERNEL_VM_BASE=0x80000000
```

编译镜像：

```bash
west build -p always -b frdm_imx93/mimx9352/a55 samples/hello_world
```

将 `zephyr.bin` 复制到 Boot 分区根目录，然后在 U-Boot 中运行：

```text
fatload mmc 0:1 0x80000000 zephyr.bin
dcache flush
icache flush
go 0x80000000
```

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [M33 开发指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG093X%E7%B3%BB%E5%88%97_M33_%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

# Quectel SRG093X 和 SRG093XW 外设指南

本文介绍如何在 SRG093X 和 SRG093XW 的 Linux 系统中使用 GPIO、I2C、SPI、以太网、USB、ADC、CAN 和 RTC。

## 1. GPIO

只有在设备树中配置为 GPIO 功能，且未被其他驱动占用的引脚，才能作为 GPIO 使用。可用功能请参考[引脚复用](Quectel_i.MX93_Series_Pin_Multiplexing_CN.md)。

### 查找 GPIO 芯片

Linux 中的芯片编号与硬件 GPIO 组的编号并不一致，请通过基地址识别：

```bash
gpiodetect
```

| 输出中的基地址 | 硬件 GPIO 组 | 硬件手册中的引脚 |
|---|---|---|
| `43810000.gpio` | GPIO2 | GPIO_0 ~ GPIO_29 对应 `gpio2.IO[0]` ~ `gpio2.IO[29]` |
| `43820000.gpio` | GPIO3 | SD2、SD3、CCM_CLKO1、CCM_CLKO2 和 JTAG 引脚 |
| `43830000.gpio` | GPIO4 | RGMII、CCM_CLKO3 和 CCM_CLKO4 引脚 |
| `47400000.gpio` | GPIO1 | I2C1、UART、PDM 和 SAI 引脚 |

### 读写 GPIO

请将 `<line>` 替换为实际的线编号。设置输出前，请通过原理图和 `gpioinfo` 确认该引脚空闲，错误的输出电平可能损坏相连电路。

```bash
gpioinfo -c gpiochip0
gpioget -c gpiochip0 <line>
gpioset -t 0 -c gpiochip0 <line>=1
```

`gpioinfo` 可以显示某条线是否已被占用。不使用 `-t 0` 时，`gpioset` 会持续运行并保持电平，直到被终止。程序退出后，不保证电平保持不变。

驱动能力和上下拉等引脚参数在设备树的 `&iomuxc` 节点中设置，格式请参考内核源码中的 `Documentation/devicetree/bindings/pinctrl/fsl,imx93-pinctrl.yaml`。

## 2. I2C

| Linux 设备 | 控制器 | 板上主要器件 |
|---|---|---|
| `/dev/i2c-0` | `lpi2c1` | WM8962 Codec |
| `/dev/i2c-1` | `lpi2c2` | PMIC 和 PCAL6524 GPIO 扩展器 |
| `/dev/i2c-2` | `lpi2c3` | 摄像头、触摸屏、RTC 和 USB Type-C 控制器 |

```bash
ls -l /dev/i2c-*
i2cdetect -y -r 0
```

扫描结果中的 `UU` 表示该地址正被内核驱动使用。

读取未被内核驱动占用的器件寄存器：

```bash
i2cget <bus> <device-address> <register>
```

> **警告：** 不要使用 `i2cset` 向未知器件写入数据。尤其是向 `/dev/i2c-1` 上的 PMIC 写入错误值，可能损坏模组。

## 3. SPI

SRG093X 默认启用 `lpspi3`，对应 `/dev/spidev0.0`：

| 信号 | 引脚 |
|---|---|
| CS | GPIO_8 |
| MISO | GPIO_9 |
| MOSI | GPIO_10 |
| CLK | GPIO_11 |

测试时，在 J1306 上短接 MISO 和 MOSI，然后执行：

```bash
spidev_test -D /dev/spidev0.0 -v
```

`RX` 与 `TX` 数据一致时，表示测试通过。

在 SRG093XW 上，`/dev/spidev0.0` 连接模组内部的 IEEE 802.15.4 射频，不能连接外部器件，也不适用上述回环测试。

## 4. 以太网

打开以太网电源开关 S1101，将网线连接到 J1101 或 J1201，然后检查网络接口和地址：

```bash
ip addr
```

测试吞吐量时，在开发板上启动服务端：

```bash
iperf3 -s -i 1
```

然后在同一网络的 PC 上启动客户端，并将地址替换为开发板的 IP 地址：

```bash
iperf3 -c 192.168.11.65 -i 1 -t 10
```

参考测试中，开发板的 TCP 接收吞吐量约为 760 Mbit/s。实际结果取决于 PC、网络环境和 CPU 负载。

## 5. USB

| 接口 | 模式 | 连接对象 |
|---|---|---|
| USB1 | OTG | J0401（`USB_AP`） |
| USB2 | Host | 默认连接 M.2 接口 J1301 |

USB1 根据所连接的设备自动切换角色。查看当前角色：

```bash
cat /sys/bus/platform/drivers/ci_hdrc/ci_hdrc.0/role
lsusb
```

连接 PC 时角色为 `gadget`，连接 USB 设备时角色为 `host`。默认角色由设备树中 `&usbotg1` 和 `&usbotg2` 的 `dr_mode` 设置。

## 6. ADC

模组提供 4 路 12 位 ADC，输入范围为 0 V ~ 1.8 V。

> **警告：** ADC 输入电压不得超过 1.8 V。

```bash
cat /sys/bus/iio/devices/iio:device0/in_voltage_scale
cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw
```

电压（mV）= 原始值 × 比例系数，例如 4076 × 0.439453125 ≈ 1791 mV。其他通道对应 `in_voltage1_raw` ~ `in_voltage3_raw`。如果存在多个 IIO 设备，请先查看各设备的 `name` 文件。

## 7. CAN

CAN1 默认启用，对应 `can0`，信号位于 J1601。两块开发板互测时，需要 CAN 收发器、共地，并在总线两端各接一个 120 Ω 终端电阻。自行设计底板时，需要外接收发器。

在两块开发板上配置接口：

```bash
ip link set can0 type can bitrate 500000
ip link set can0 up
ip link show can0
```

在开发板 B 上开始接收：

```bash
candump can0
```

然后在开发板 A 上发送一帧数据：

```bash
cansend can0 123#11223344
```

开发板 B 应显示 ID 为 `123`、数据为 `11 22 33 44` 的报文。修改波特率前，请先执行 `ip link set can0 down`。

在 SRG093XW 上，CAN1 与 PDM 麦克风使用相同的引脚，不能同时使用。

## 8. RTC

EVB 配有 RX8130 实时时钟。如需在断电后保持时间，请将备用电池连接到 J1701。

```bash
dmesg | grep -i rtc
hwclock -r
hwclock -w
```

`hwclock -r` 读取 RTC 时间，`hwclock -w` 将系统时间写入 RTC。如果存在多个 RTC，请通过 `-f /dev/rtc0` 或 `-f /dev/rtc1` 指定设备。

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux 外设用户指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E5%A4%96%E8%AE%BE%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

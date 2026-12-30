# Quectel SRG093X 和 SRG093XW 硬件概览

本文介绍 SRG093X 和 SRG093XW 模组、SR-IMXM-EVB 底板以及评估套件。

Quectel SRG093X 和 SRG093XW 为基于 NXP i.MX 93 芯片平台的模组。两者的处理器、存储和封装相同，SRG093XW 增加了 Wi-Fi 6、低功耗蓝牙和 IEEE 802.15.4。硬件文档和标签中也会将 SRG093XW 写作 **SRG093X-W**。

## 1. 模组规格

| 项目 | SRG093X | SRG093XW |
|---|---|---|
| 处理器 | NXP MIMX9332CVVXMAC | NXP MIMX9332CVVXMAC |
| 应用核 | 2 × Arm Cortex-A55，最高 1.7 GHz | 2 × Arm Cortex-A55，最高 1.7 GHz |
| 实时核 | Arm Cortex-M33，最高 250 MHz | Arm Cortex-M33，最高 250 MHz |
| NPU | 该处理器料号不含 NPU | 该处理器料号不含 NPU |
| LPDDR4X | 默认 1 GB，最大 2 GB | 默认 1 GB，最大 2 GB |
| eMMC | 默认 16 GB，最大 256 GB | 默认 16 GB，最大 256 GB |
| 操作系统 | Linux、Zephyr | Linux、Zephyr |
| Wi-Fi | – | 2.4 GHz 和 5 GHz，IEEE 802.11a/b/g/n/ac/ax，20 MHz 带宽 |
| 蓝牙 | – | 低功耗蓝牙 5.4（不支持 BR/EDR） |
| IEEE 802.15.4 | – | Thread、Zigbee |
| 供电电压 | 3.3 V ~ 5.0 V，典型值 3.4 V | 3.3 V ~ 5.0 V，典型值 3.4 V |
| 工作温度 | -40 °C ~ +85 °C | -40 °C ~ +85 °C |
| 尺寸 | 46.0 mm × 41.5 mm × 3.0 mm | 46.0 mm × 41.5 mm × 3.0 mm |
| 封装 | LCC + LGA，301 引脚 | LCC + LGA，301 引脚 |

### 接口最大数量

引脚存在复用关系，因此下列最大值不能同时达到。详见[引脚复用](Quectel_i.MX93_Series_Pin_Multiplexing_CN.md)。

| 接口 | SRG093X | SRG093XW |
|---|---|---|
| MIPI CSI（2 lane） | 1 | 1 |
| MIPI DSI（4 lane） | 1 | 1 |
| LVDS（4 lane） | 1 | 1 |
| 并行 RGB | 1 | – |
| 千兆以太网（RGMII） | 2 | 2 |
| USB 2.0 | 2 | 2 |
| SDIO 3.0 | 2 | 1 |
| SPI | 8 | 4 |
| UART | 8 | 5 |
| I2C | 8 | 7 |
| SAI | 3 | 1 |
| CAN FD | 2 | 2 |
| ADC（12 位） | 4 通道 | 4 通道 |
| GPIO | 92 | 73 |

### 显示与摄像头能力

| 接口 | 最大能力 |
|---|---|
| MIPI DSI | 1920 × 1200 @ 60 fps |
| LVDS | 1366 × 768 或 1280 × 800 @ 60 fps |
| 并行 RGB（仅 SRG093X） | 1366 × 768 或 1280 × 800 @ 60 fps，24 位 |
| MIPI CSI | 1080p @ 30 fps |

处理器只有一个显示控制器，可以驱动其中一个显示接口，也可以将同一画面输出到多个接口。

## 2. 评估套件

套件由搭载模组的 TE-A 板和 SR-IMXM-EVB 底板组成，通常还包含以下配件。实际内容以交付的套件版本为准。

| 配件 | 数量 | 用途 |
|---|---|---|
| 5 V / 3 A 电源适配器 | 1 | 供电 |
| USB Type-C 数据线 | 2 | 调试串口和烧录 |
| EG21-GL 蜂窝模组及天线 | 1 套 | 蜂窝网络测试 |
| 耳机 | 1 | 音频测试 |
| 扬声器 | 1 | 音频播放测试 |
| 摄像头模组 | 1 | 图像采集测试 |
| MIPI DSI 显示屏 | 1 | 显示和触摸测试 |

<img src="./images/srg093xw-evk-kit.png" alt="评估板与配件" width="547" />

## 3. SR-IMXM-EVB 底板

底板尺寸为 110 mm × 160 mm。

**俯视图**

<img src="./images/sr-imxm-evb-top.jpg" alt="SR-IMXM-EVB 俯视图" width="700" />

**正面器件布局**

<img src="./images/sr-imxm-evb-layout.png" alt="SR-IMXM-EVB 正面器件布局" width="700" />

### 3.1 主要接口

| 位号 | 功能 | 说明 |
|---|---|---|
| J0101、J0102 | TE-A 板连接器 | |
| J0201 | 电源输入 | DC 5 V / 3 A |
| J1806 | USB Type-C，调试串口 | 丝印 `DEBUG_UART` |
| J0401 | USB Type-C，USB1 | 丝印 `USB_AP`，用于烧录和 USB OTG |
| J0301 | MIPI CSI 摄像头 | |
| J0601 | MIPI DSI 显示屏 | |
| J0501 | LVDS 显示屏 | |
| J2019 | 并行 RGB 显示屏 | 仅 SRG093X |
| J1101、J1201 | RJ45 以太网 | 10/100/1000 Mbit/s |
| J1001 | SD 卡 | SD 3.0，支持热插拔 |
| J1002 | SIM 卡 | 供 Mini PCIe 蜂窝模组使用 |
| J2201 | Mini PCIe | 蜂窝模组 |
| J1301 | M.2 | Wi-Fi/蓝牙模组 |
| J1401 | M.2 | 蓝牙模组或 Wi-Fi HaLow 模组 |
| J1501 | 耳机 | 4 极，带插入检测 |
| J1502、J1503 | 扬声器 | J1502 为右声道，J1503 为左声道 |
| J1306 | SPI | |
| J1601 | CAN | |
| J1602 | RS-485 | |
| J0506、J0507 | ADC | J0506：ADC0 和 ADC1；J0507：ADC2 和 ADC3 |
| J1901 | 40 针排针，兼容树莓派 | |
| J1701 | RTC 电池 | |

### 3.2 按键与开关

| 位号 | 功能 | 操作 |
|---|---|---|
| S0201 | 主电源开关 | |
| S1101 | 以太网电源开关 | 使用以太网前拨到 ON |
| S1701 | PWRKEY 按键 | 按住至少 200 ms 开机，至少 8 s 关机 |
| S1702 | 复位按键 | |
| S1301 | 4 位功能开关 | 见下表 |

启动模式由 TE-A 板上的拨码开关设置，而不是 S1301。请参考 [Linux 用户指南](Quectel_i.MX93_Series_User_Guide_CN.md#42-设置下载模式)。

**S1301 设置**

所有位默认关闭。RGB 显示模式和树莓派模式不能同时使用。

| 功能 | 位 1 | 位 2 | 位 3 | 位 4 |
|---|---|---|---|---|
| PCM 音频连接至 M.2（默认） | OFF | – | – | 保持 OFF |
| PCM 音频连接至 Mini PCIe | ON | – | – | 保持 OFF |
| RGB666 显示 | – | ON | OFF | 保持 OFF |
| 树莓派排针 | – | ON | ON | 保持 OFF |

### 3.3 调试串口

J1806 在 PC 上枚举出四个串口，参数均为 115200 波特率、8 位数据位、无校验、1 位停止位、无流控。

| Windows 中的端口名称 | 连接对象 |
|---|---|
| USB-Enhanced-SERIAL-A | Cortex-A55（U-Boot 和 Linux 控制台） |
| USB-Enhanced-SERIAL-B | Cortex-M33 |
| USB-Enhanced-SERIAL-C | 蜂窝模组，AT 命令 |
| USB-Enhanced-SERIAL-D | 未使用 |

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [SRG093X 系列产品规格书](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG093X%E7%B3%BB%E5%88%97_%E7%9F%AD%E8%B7%9D%E7%A6%BB%E6%A8%A1%E5%9D%97%E4%BA%A7%E5%93%81%E8%A7%84%E6%A0%BC%E4%B9%A6.pdf) [PDF]
- [SR-IMXM EVB 用户指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SR-IMXM_EVB_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

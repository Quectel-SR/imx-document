# Quectel SRG093X and SRG093XW Hardware Overview

This document describes the SRG093X and SRG093XW modules, the SR-IMXM-EVB carrier board, and the evaluation kit.

The Quectel SRG093X and SRG093XW are modules based on the NXP i.MX 93 processor platform. Both use the same processor, memory, and package. SRG093XW adds Wi-Fi 6, Bluetooth Low Energy, and IEEE 802.15.4. Hardware documents and labels may show SRG093XW as **SRG093X-W**.

## 1. Module Specifications

| Item | SRG093X | SRG093XW |
|---|---|---|
| Processor | NXP MIMX9332CVVXMAC | NXP MIMX9332CVVXMAC |
| Application cores | 2 × Arm Cortex-A55, up to 1.7 GHz | 2 × Arm Cortex-A55, up to 1.7 GHz |
| Real-time core | Arm Cortex-M33, up to 250 MHz | Arm Cortex-M33, up to 250 MHz |
| NPU | Not available on this processor part number | Not available on this processor part number |
| LPDDR4X | 1 GB by default, 2 GB maximum | 1 GB by default, 2 GB maximum |
| eMMC | 16 GB by default, 256 GB maximum | 16 GB by default, 256 GB maximum |
| Operating system | Linux, Zephyr | Linux, Zephyr |
| Wi-Fi | – | 2.4 GHz and 5 GHz, IEEE 802.11a/b/g/n/ac/ax, 20 MHz bandwidth |
| Bluetooth | – | Bluetooth LE 5.4 (BR/EDR is not supported) |
| IEEE 802.15.4 | – | Thread, Zigbee |
| Supply voltage | 3.3 V to 5.0 V, 3.4 V typical | 3.3 V to 5.0 V, 3.4 V typical |
| Operating temperature | -40 °C to +85 °C | -40 °C to +85 °C |
| Dimensions | 46.0 mm × 41.5 mm × 3.0 mm | 46.0 mm × 41.5 mm × 3.0 mm |
| Package | LCC + LGA, 301 pins | LCC + LGA, 301 pins |

### Maximum Number of Interfaces

The pins are multiplexed, so these maximum values cannot all be used at the same time. See [Pin Multiplexing](Quectel_i.MX93_Series_Pin_Multiplexing_EN.md).

| Interface | SRG093X | SRG093XW |
|---|---|---|
| MIPI CSI (2 lanes) | 1 | 1 |
| MIPI DSI (4 lanes) | 1 | 1 |
| LVDS (4 lanes) | 1 | 1 |
| Parallel RGB | 1 | – |
| Gigabit Ethernet (RGMII) | 2 | 2 |
| USB 2.0 | 2 | 2 |
| SDIO 3.0 | 2 | 1 |
| SPI | 8 | 4 |
| UART | 8 | 5 |
| I2C | 8 | 7 |
| SAI | 3 | 1 |
| CAN FD | 2 | 2 |
| ADC (12 bits) | 4 channels | 4 channels |
| GPIO | 92 | 73 |

### Display and Camera Limits

| Interface | Maximum |
|---|---|
| MIPI DSI | 1920 × 1200 at 60 fps |
| LVDS | 1366 × 768 or 1280 × 800 at 60 fps |
| Parallel RGB (SRG093X only) | 1366 × 768 or 1280 × 800 at 60 fps, 24 bits |
| MIPI CSI | 1080p at 30 fps |

The processor has one display controller. It can drive one of the display interfaces, or send the same output to more than one interface.

## 2. Evaluation Kit

The kit consists of a TE-A board, which carries the module, and the SR-IMXM-EVB carrier board. A typical kit also contains the following items. The actual contents depend on the kit version.

| Item | Quantity | Purpose |
|---|---|---|
| 5 V / 3 A power adapter | 1 | Power supply |
| USB Type-C cable | 2 | Debug serial port and flashing |
| EG21-GL cellular module and antenna | 1 set | Cellular network test |
| Headset | 1 | Audio test |
| Speaker | 1 | Audio playback test |
| Camera module | 1 | Image capture test |
| MIPI DSI display | 1 | Display and touch test |

<img src="./images/srg093xw-evk-kit.png" alt="Evaluation board and accessories" width="547" />

## 3. SR-IMXM-EVB Carrier Board

The board measures 110 mm × 160 mm.

**Top View**

<img src="./images/sr-imxm-evb-top.jpg" alt="SR-IMXM-EVB, top view" width="700" />

**Component Layout, Top Side**

<img src="./images/sr-imxm-evb-layout.png" alt="SR-IMXM-EVB component layout, top side" width="700" />

### 3.1 Main Connectors

| Designator | Function | Notes |
|---|---|---|
| J0101, J0102 | TE-A board connectors | |
| J0201 | Power input | 5 V / 3 A DC |
| J1806 | USB Type-C, debug serial port | Marked `DEBUG_UART` |
| J0401 | USB Type-C, USB1 | Marked `USB_AP`. Used for flashing and USB OTG |
| J0301 | MIPI CSI camera | |
| J0601 | MIPI DSI display | |
| J0501 | LVDS display | |
| J2019 | Parallel RGB display | SRG093X only |
| J1101, J1201 | RJ45 Ethernet | 10/100/1000 Mbit/s |
| J1001 | SD card | SD 3.0, hot-plug |
| J1002 | SIM card | For the Mini PCIe cellular module |
| J2201 | Mini PCIe | Cellular module |
| J1301 | M.2 | Wi-Fi/Bluetooth module |
| J1401 | M.2 | Bluetooth or Wi-Fi HaLow module |
| J1501 | Headset | 4-pole, with plug detection |
| J1502, J1503 | Speakers | J1502 is the right channel, J1503 is the left channel |
| J1306 | SPI | |
| J1601 | CAN | |
| J1602 | RS-485 | |
| J0506, J0507 | ADC | J0506: ADC0 and ADC1. J0507: ADC2 and ADC3 |
| J1901 | 40-pin header, compatible with Raspberry Pi | |
| J1701 | RTC battery | |

### 3.2 Buttons and Switches

| Designator | Function | Operation |
|---|---|---|
| S0201 | Main power switch | |
| S1101 | Ethernet power switch | Set to ON before using Ethernet |
| S1701 | PWRKEY button | Hold for at least 200 ms to turn on the module, or at least 8 s to turn it off |
| S1702 | Reset button | |
| S1301 | 4-bit function switch | See the table below |

The boot mode is set with the DIP switch on the TE-A board, not with S1301. See the [Linux User Guide](Quectel_i.MX93_Series_User_Guide_EN.md#42-set-the-download-mode).

**S1301 Settings**

All bits are off by default. RGB display mode and Raspberry Pi mode cannot be used at the same time.

| Function | Bit 1 | Bit 2 | Bit 3 | Bit 4 |
|---|---|---|---|---|
| PCM audio connected to M.2 (default) | OFF | – | – | Keep OFF |
| PCM audio connected to Mini PCIe | ON | – | – | Keep OFF |
| RGB666 display | – | ON | OFF | Keep OFF |
| Raspberry Pi header | – | ON | ON | Keep OFF |

### 3.3 Debug Serial Ports

J1806 provides four serial ports on the PC. All of them use 115200 baud, 8 data bits, no parity, 1 stop bit, and no flow control.

| Port name in Windows | Connected to |
|---|---|
| USB-Enhanced-SERIAL-A | Cortex-A55 (U-Boot and Linux console) |
| USB-Enhanced-SERIAL-B | Cortex-M33 |
| USB-Enhanced-SERIAL-C | Cellular module, AT commands |
| USB-Enhanced-SERIAL-D | Not used |

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [SRG093X Series Product Specification (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG093X%E7%B3%BB%E5%88%97_%E7%9F%AD%E8%B7%9D%E7%A6%BB%E6%A8%A1%E5%9D%97%E4%BA%A7%E5%93%81%E8%A7%84%E6%A0%BC%E4%B9%A6.pdf) [PDF]
- [SR-IMXM EVB User Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SR-IMXM_EVB_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

# Quectel SRG093X and SRG093XW Peripherals Guide

This document describes how to use GPIO, I2C, SPI, Ethernet, USB, ADC, CAN, and the RTC in Linux on SRG093X and SRG093XW.

## 1. GPIO

A pin works as a GPIO only if it is configured as a GPIO in the device tree and is not used by another driver. See [Pin Multiplexing](Quectel_i.MX93_Series_Pin_Multiplexing_EN.md) for the available functions.

### Find the GPIO Chip

In Linux, the chip number does not match the hardware bank number. Use the base address to identify the bank:

```bash
gpiodetect
```

| Base address in the output | Hardware bank | Pin names in the hardware manual |
|---|---|---|
| `43810000.gpio` | GPIO2 | GPIO_0 to GPIO_29 are `gpio2.IO[0]` to `gpio2.IO[29]` |
| `43820000.gpio` | GPIO3 | SD2, SD3, CCM_CLKO1, CCM_CLKO2, and JTAG pins |
| `43830000.gpio` | GPIO4 | RGMII, CCM_CLKO3, and CCM_CLKO4 pins |
| `47400000.gpio` | GPIO1 | I2C1, UART, PDM, and SAI pins |

### Read and Write a GPIO

Replace `<line>` with the line number. Before setting an output, check in the schematic and with `gpioinfo` that the pin is free. A wrong output level can damage connected circuits.

```bash
gpioinfo -c gpiochip0
gpioget -c gpiochip0 <line>
gpioset -t 0 -c gpiochip0 <line>=1
```

`gpioinfo` shows whether a line is already in use. Without `-t 0`, `gpioset` keeps running and holds the level until it is stopped. After it exits, the level is not guaranteed.

Pin settings such as drive strength and pull resistors are set in the `&iomuxc` node of the device tree. For the format, see `Documentation/devicetree/bindings/pinctrl/fsl,imx93-pinctrl.yaml` in the kernel source.

## 2. I2C

| Linux device | Controller | Main devices on the board |
|---|---|---|
| `/dev/i2c-0` | `lpi2c1` | WM8962 codec |
| `/dev/i2c-1` | `lpi2c2` | PMIC and PCAL6524 GPIO expander |
| `/dev/i2c-2` | `lpi2c3` | Camera, touch panel, RTC, and USB Type-C controller |

```bash
ls -l /dev/i2c-*
i2cdetect -y -r 0
```

In the scan result, `UU` means that a kernel driver is using the address.

To read a register of a device that is not used by a kernel driver:

```bash
i2cget <bus> <device-address> <register>
```

> **Warning:** Do not write to unknown devices with `i2cset`. In particular, a wrong value written to the PMIC on `/dev/i2c-1` can damage the module.

## 3. SPI

On SRG093X, `lpspi3` is enabled by default as `/dev/spidev0.0`:

| Signal | Pin |
|---|---|
| CS | GPIO_8 |
| MISO | GPIO_9 |
| MOSI | GPIO_10 |
| CLK | GPIO_11 |

To test the interface, connect MISO and MOSI on J1306, then run:

```bash
spidev_test -D /dev/spidev0.0 -v
```

The test passes when the `RX` data is the same as the `TX` data.

On SRG093XW, `/dev/spidev0.0` is connected to the IEEE 802.15.4 radio inside the module. It is not available for external devices, and this loopback test does not apply.

## 4. Ethernet

Turn on the Ethernet power switch S1101 and connect a network cable to J1101 or J1201. Check the interfaces and addresses:

```bash
ip addr
```

To measure throughput, start the server on the board:

```bash
iperf3 -s -i 1
```

Then start the client on a PC in the same network, and replace the address with that of the board:

```bash
iperf3 -c 192.168.11.65 -i 1 -t 10
```

A reference test reached about 760 Mbit/s for TCP reception on the board. The result depends on the PC, the network, and the CPU load.

## 5. USB

| Port | Mode | Connected to |
|---|---|---|
| USB1 | OTG | J0401 (`USB_AP`) |
| USB2 | Host | M.2 connector J1301 by default |

USB1 changes its role automatically according to the connected device. To check the current role:

```bash
cat /sys/bus/platform/drivers/ci_hdrc/ci_hdrc.0/role
lsusb
```

The role is `gadget` when the board is connected to a PC, and `host` when a USB device is connected. In the device tree, the default roles are set by `dr_mode` in `&usbotg1` and `&usbotg2`.

## 6. ADC

The module provides four 12-bit ADC channels, with an input range of 0 V to 1.8 V.

> **Warning:** Do not apply more than 1.8 V to an ADC input.

```bash
cat /sys/bus/iio/devices/iio:device0/in_voltage_scale
cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw
```

The voltage in mV is the raw value multiplied by the scale. For example, 4076 × 0.439453125 ≈ 1791 mV. For the other channels, use `in_voltage1_raw` to `in_voltage3_raw`. If there is more than one IIO device, check the `name` file of each device first.

## 7. CAN

CAN1 is enabled by default as `can0`, with signals on J1601. The two boards in a test need a CAN transceiver, a common ground, and a 120 Ω termination resistor at each end of the bus. On your own carrier board, add an external transceiver.

Configure the interface on both boards:

```bash
ip link set can0 type can bitrate 500000
ip link set can0 up
ip link show can0
```

Start receiving on board B:

```bash
candump can0
```

Then send a frame from board A:

```bash
cansend can0 123#11223344
```

Board B should show ID `123` with the data `11 22 33 44`. To change the bit rate, first run `ip link set can0 down`.

On SRG093XW, CAN1 and the PDM microphones use the same pins and cannot be used at the same time.

## 8. RTC

The EVB has an RX8130 real-time clock. Connect a backup battery to J1701 to keep the time when the board is turned off.

```bash
dmesg | grep -i rtc
hwclock -r
hwclock -w
```

`hwclock -r` reads the RTC, and `hwclock -w` writes the system time to the RTC. If there is more than one RTC, select the device with `-f /dev/rtc0` or `-f /dev/rtc1`.

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Peripheral User Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E5%A4%96%E8%AE%BE%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

# Quectel SRG093X and SRG093XW Hardware Design Guide

This document summarizes the main rules for designing a carrier board for SRG093X and SRG093XW. For the full pin list, reference circuits, footprint, and packaging drawings, refer to the hardware design manual linked at the end.

## 1. Power Supply

| Item | Requirement |
|---|---|
| VBAT pins | 160 to 164 |
| Input voltage | 3.3 V to 5.0 V, 3.4 V recommended |
| Supply capability | At least 3 A |
| VBAT trace width | At least 3 mm. Use wider traces for longer routes |
| Decoupling near the VBAT pins | 100 μF low ESR, 4.7 μF, 100 nF, 33 pF, 10 pF |
| Surge protection | High-power TVS diode at the power input |

- Peak current can reach about 3 A. If VBAT drops below 3.3 V, the module may turn off unexpectedly.
- Use an LDO when the input voltage is close to VBAT. Use a switching converter when the difference is large.
- Do not cut the power while the module is running. This may damage the data in the eMMC. Turn off the module with PWRKEY first, then disconnect the supply.

### Power Outputs

| Pin | Voltage | Maximum current | Typical use |
|---|---|---|---|
| VDD_3V3 | 3.3 V | 500 mA | Peripherals |
| VDD_1V8 | 1.8 V | 50 mA | Level shifting, pull-ups |
| SD_VDD (148) | 3.3 V | 400 mA | SD card supply |
| SD_PU_VDD (149) | 1.8 V or 3.3 V | 50 mA | SD card pull-ups |

## 2. Power On, Power Off, and Reset

| Signal | Pin | Behavior |
|---|---|---|
| PWRKEY | 99 | Active low. A short low pulse turns the module on. Holding it low for more than 8 s turns the module off |
| RESET_N | 153 | Active low. Hold it low for more than 8 s to restart the module |

- The module turns on automatically when VBAT is applied.
- Both signals have an internal 100 kΩ pull-up. Drive them with an open-collector or open-drain circuit.
- When a button is used for PWRKEY, add a 1 kΩ series resistor and a TVS diode close to the button.
- Do not drive any other pin before the module is powered.

## 3. Boot Mode

The boot pins are sampled at power-on and return to their normal functions after U-Boot starts. Make sure that external circuits do not change their levels at power-on.

| Pin | Number | Normal boot (eMMC) | USB1 download |
|---|---|---|---|
| UART1_TXD | 4 | 0 | 1 |
| UART2_TXD | 6 | 1 | 0 |
| SAI_TXFS | 52 | 0 | 0 |
| SAI_TXD | 54 | 0 | 0 |

The reference design uses a 4-bit switch with 4.7 kΩ pull-ups to VDD_1V8 and 100 kΩ pull-downs.

## 4. Test Points

Reserve test points for the following signals. They are needed for debugging and firmware recovery:

- **USB1_DP (101), USB1_DM (102), USB1_VBUS (105):** default firmware download port
- **UART1_TXD (4), UART1_RXD (5):** Cortex-A55 debug port
- **UART2_TXD (6), UART2_RXD (7):** Cortex-M33 debug port
- **PWRKEY, RESET_N, and the boot pins**

## 5. Interface Notes

- **UART, I2C, and GPIO** use 1.8 V levels. Add a level shifter for 3.3 V devices.
- **I2C** pins are open-drain and need external pull-ups to 1.8 V.
- **ADC** input range is 0 V to 1.8 V.
- **RGMII** uses 1.8 V levels. The PHY must use the same I/O voltage.
- **SD card:** SD2 supports 1.8 V and 3.3 V. SD3 supports 1.8 V only and is available on SRG093X only.
- **USB:** The module does not supply 5 V to USB devices. USB Type-C needs an external CC logic device.
- **GPIO_8 to GPIO_12, GPIO_18, and GPIO_21 to GPIO_24** are reserved on SRG093XW. Leave them unconnected.
- **Unused and RESERVED pins** must be left unconnected. Connect all GND pins to ground.

## 6. PCB Routing Rules

| Interface | Impedance | Length matching | Maximum length |
|---|---|---|---|
| USB 2.0 | 90 Ω differential | Within a pair: 0.5 mm | 250 mm |
| MIPI CSI, MIPI DSI | 100 Ω differential ±10% | Within a pair: 0.3 mm. Between pairs: 0.9 mm | 150 mm |
| RGMII | 50 Ω ±10% | Within the TX group: 3 mm. Within the RX group: 3 mm | 125 mm |
| Parallel RGB | 50 Ω ±10% | Data to clock: 4.5 mm | 127 mm |
| Antenna | 50 Ω | – | As short as possible |

- Include the trace length inside the module when matching lengths. The values are listed in the hardware design manual. They differ considerably for the parallel RGB pins.
- Keep a continuous ground plane under high-speed signals, and keep them away from power supplies, crystals, and RF traces.
- ESD device capacitance: up to 3 pF for USB 2.0, and less than 1 pF for MIPI.
- RGMII: add 22 Ω series resistors, and shield the clock signals separately with ground.

## 7. Antenna (SRG093XW)

| Design | ANT_WIFI/BLE/15.4 (pin 167) | ANT_BLE/15.4 (pin 2) |
|---|---|---|
| One antenna | Wi-Fi, Bluetooth LE, and 802.15.4 | Not connected |
| Two antennas | Wi-Fi | Bluetooth LE and 802.15.4 |

- Reserve a dual-L matching network and an ESD device close to the antenna. Fit a 0 Ω series resistor by default and leave the shunt parts unfitted.
- If DC voltage is present at the antenna port, fit a series capacitor, 10 pF recommended.
- Antenna VSWR must be 2 or less.
- Do not use thermal relief on the ground pins next to the RF pins. Use 135° corners for RF traces.

## 8. Electrical Limits

Exceeding the absolute maximum ratings may permanently damage the module.

| Absolute maximum rating | Minimum | Maximum |
|---|---|---|
| VBAT | -0.3 V | 5.5 V |
| USB_VBUS | -0.3 V | 3.95 V |
| Digital pins, 1.8 V I/O | -0.3 V | 2.15 V |
| Digital pins, 3.3 V I/O | -0.3 V | 3.8 V |

> **Note:** The USB_VBUS limit is lower than the 5 V USB bus voltage. USB1_VBUS works at 3.069 V to 3.45 V. Do not connect 5 V directly. In the reference design, the 5 V bus is connected to USB1_VBUS through a 30 kΩ series resistor, with a 100 nF capacitor recommended at the pin.

| 1.8 V I/O level | Minimum | Maximum |
|---|---|---|
| VIH | 1.26 V | 1.89 V |
| VIL | 0 V | 0.54 V |
| VOH | 1.44 V | 1.89 V |
| VOL | 0 V | 0.36 V |

## 9. Thermal Design

- Keep the module away from other heat sources.
- Keep copper areas complete and add as many thermal vias as possible.
- If a heatsink is used, mount it on the module shield with thermal interface material, cover the whole module, and fix it with four screws.

## 10. Storage and Soldering

| Item | Requirement |
|---|---|
| Moisture sensitivity level | MSL 3 |
| Storage in the sealed bag | 12 months at 23 ±5 °C and 35% to 60% relative humidity |
| Floor life after opening | 168 hours at 23 ±5 °C and below 60% relative humidity |
| Baking, when required | 120 ±5 °C for 24 hours. Remove the module from the tray or reel first |
| Stencil thickness for the module pads | 0.18 mm to 0.20 mm |
| Peak reflow temperature | 235 °C to 246 °C |
| Time above 217 °C | 40 s to 65 s |
| Maximum number of reflow cycles | 1. Mount the module during reflow of the second side |
| Clearance to other components | At least 3 mm |

Baking is required if the storage conditions or floor life are exceeded, if the sealed bag leaks, or before rework. Do not clean the module with ultrasonic equipment, because this may damage the crystals.

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [SRG093X Series Hardware Design Manual (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG093X%E7%B3%BB%E5%88%97_%E7%A1%AC%E4%BB%B6%E8%AE%BE%E8%AE%A1%E6%89%8B%E5%86%8C.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

# Quectel SRG093X and SRG093XW Pin Multiplexing

This document lists the multiplexed functions of the SRG093X and SRG093XW pins. Use it to check pin conflicts when you design a carrier board or change the device tree.

## 1. How to Read the Tables

| Column | Meaning |
|---|---|
| Pin | Pin number of the module |
| XW | √: available on SRG093XW. –: RESERVED on SRG093XW, leave it unconnected. All pins are available on SRG093X |
| Wake | √: can be used as an interrupt that wakes the system |
| Reset | State after reset, before software configures the pin. I: input. O: output. PD: pull-down. PU: pull-up |
| ALT0 to ALT7 | Functions that can be selected. Names follow the NXP i.MX 93 signal names |

- All pins in the tables use 1.8 V levels by default. The SD2 pins switch to 3.3 V for 3.3 V SD cards.
- Pins that are not listed cannot be used as GPIOs.
- A function can appear on several pins. Select it on only one pin.
- The function of a pin is set in the `&iomuxc` node of the device tree. Macro names are in `arch/arm64/boot/dts/freescale/imx93-pinfunc.h` in the kernel source. For example, GPIO_9 used as SPI3 input is `MX93_PAD_GPIO_IO09__LPSPI3_SIN`.
- UART1_TXD, UART2_TXD, SAI_TXFS, and SAI_TXD also select the boot mode at power-on. External circuits must not change their levels at power-on.

## 2. Pin Tables

### 2.1 GPIO

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 98 | GPIO_0 | √ | – | I, PD | gpio2.IO[0] | i2c3.SDA | isi.PCLK | lcdif.PCLK | spi6.PCS0 | uart5.TX | i2c5.SDA | flexio1.FLEXIO[0] |
| 97 | GPIO_1 | √ | – | I, PD | gpio2.IO[1] | i2c3.SCL | isi.D[0] | lcdif.DE | spi6.SIN | uart5.RX | i2c5.SCL | flexio1.FLEXIO[1] |
| 95 | GPIO_2 | √ | – | I, PD | gpio2.IO[2] | i2c4.SDA | isi.FRAME_VALID | lcdif.VSYNC | spi6.SOUT | uart5.CTS_B | i2c6.SDA | flexio1.FLEXIO[2] |
| 94 | GPIO_3 | √ | – | I, PD | gpio2.IO[3] | i2c4.SCL | isi.LINE_VALID | lcdif.HSYNC | spi6.SCK | uart5.RTS_B | i2c6.SCL | flexio1.FLEXIO[3] |
| 88 | GPIO_4 | √ | – | I, PD | gpio2.IO[4] | tpm3.CH0 | pdm.CLK | lcdif.D[0] | spi7.PCS0 | uart6.TX | i2c6.SDA | flexio1.FLEXIO[4] |
| 89 | GPIO_5 | √ | – | I, PD | gpio2.IO[5] | tpm4.CH0 | pdm.BIT_STREAM[0] | lcdif.D[1] | spi7.SIN | uart6.RX | i2c6.SCL | flexio1.FLEXIO[5] |
| 90 | GPIO_6 | √ | – | I, PD | gpio2.IO[6] | tpm5.CH0 | pdm.BIT_STREAM[1] | lcdif.D[2] | spi7.SOUT | uart6.CTS_B | i2c7.SDA | flexio1.FLEXIO[6] |
| 92 | GPIO_7 | √ | – | I, PD | gpio2.IO[7] | spi3.PCS1 | isi.D[1] | lcdif.D[3] | spi7.SCK | uart6.RTS_B | i2c7.SCL | flexio1.FLEXIO[7] |
| 60 | GPIO_8 | – | – | I, PD | gpio2.IO[8] | spi3.PCS0 | isi.D[2] | lcdif.D[4] | tpm6.CH0 | uart7.TX | i2c7.SDA | flexio1.FLEXIO[8] |
| 59 | GPIO_9 | – | – | I, PD | gpio2.IO[9] | spi3.SIN | isi.D[3] | lcdif.D[5] | tpm3.EXTCLK | uart7.RX | i2c7.SCL | flexio1.FLEXIO[9] |
| 58 | GPIO_10 | – | – | I, PD | gpio2.IO[10] | spi3.SOUT | isi.D[4] | lcdif.D[6] | tpm4.EXTCLK | uart7.CTS_B | i2c8.SDA | flexio1.FLEXIO[10] |
| 57 | GPIO_11 | – | – | I, PD | gpio2.IO[11] | spi3.SCK | isi.D[5] | lcdif.D[7] | tpm5.EXTCLK | uart7.RTS_B | i2c8.SCL | flexio1.FLEXIO[11] |
| 61 | GPIO_12 | – | – | I, PD | gpio2.IO[12] | tpm3.CH2 | pdm.BIT_STREAM[2] | lcdif.D[8] | spi8.PCS0 | uart8.TX | i2c8.SDA | sai3.RX_SYNC |
| 91 | GPIO_13 | √ | – | I, PD | gpio2.IO[13] | tpm4.CH2 | pdm.BIT_STREAM[3] | lcdif.D[9] | spi8.SIN | uart8.RX | i2c8.SCL | flexio1.FLEXIO[13] |
| 9 | GPIO_14 | √ | – | I, PD | gpio2.IO[14] | uart3.TX | isi.D[6] | lcdif.D[10] | spi8.SOUT | uart8.CTS_B | uart4.TX | flexio1.FLEXIO[14] |
| 10 | GPIO_15 | √ | – | I, PD | gpio2.IO[15] | uart3.RX | isi.D[7] | lcdif.D[11] | spi8.SCK | uart8.RTS_B | uart4.RX | flexio1.FLEXIO[15] |
| 19 | GPIO_16 | √ | – | I, PD | gpio2.IO[16] | sai3.TX_BCLK | pdm.BIT_STREAM[2] | lcdif.D[12] | uart3.CTS_B | spi4.PCS2 | uart4.CTS_B | flexio1.FLEXIO[16] |
| 18 | GPIO_17 | √ | – | I, PD | gpio2.IO[17] | sai3.MCLK | isi.D[8] | lcdif.D[13] | uart3.RTS_B | spi4.PCS1 | uart4.RTS_B | flexio1.FLEXIO[17] |
| 42 | GPIO_18 | – | – | I, PD | gpio2.IO[18] | sai3.RX_BCLK | isi.D[9] | lcdif.D[14] | spi5.PCS0 | spi4.PCS0 | tpm5.CH2 | flexio1.FLEXIO[18] |
| 21 | GPIO_19 | √ | – | I, PD | gpio2.IO[19] | sai3.RX_SYNC | pdm.BIT_STREAM[3] | lcdif.D[15] | spi5.SIN | spi4.SIN | tpm6.CH2 | sai3.TX_DATA[0] |
| 20 | GPIO_20 | √ | – | I, PD | gpio2.IO[20] | sai3.RX_DATA[0] | pdm.BIT_STREAM[0] | lcdif.D[16] | spi5.SOUT | spi4.SOUT | tpm3.CH1 | flexio1.FLEXIO[20] |
| 41 | GPIO_21 | – | – | I, PD | gpio2.IO[21] | sai3.TX_DATA[0] | pdm.CLK | lcdif.D[17] | spi5.SCK | spi4.SCK | tpm4.CH1 | sai3.RX_BCLK |
| 40 | GPIO_22 | – | – | I, PD | gpio2.IO[22] | usdhc3.CLK | spdif1.IN | lcdif.D[18] | tpm5.CH1 | tpm6.EXTCLK | i2c5.SDA | flexio1.FLEXIO[22] |
| 39 | GPIO_23 | – | – | I, PD | gpio2.IO[23] | usdhc3.CMD | spdif1.OUT | lcdif.D[19] | tpm6.CH1 | – | i2c5.SCL | flexio1.FLEXIO[23] |
| 38 | GPIO_24 | – | – | I, PD | gpio2.IO[24] | usdhc3.DATA0 | – | lcdif.D[20] | tpm3.CH3 | dap.TDO_TRACESWO | spi6.PCS1 | flexio1.FLEXIO[24] |
| 84 | GPIO_25 | √ | – | I, PD | gpio2.IO[25] | usdhc3.DATA1 | can2.TX | lcdif.D[21] | tpm4.CH3 | dap.TCLK_SWCLK | spi7.PCS1 | flexio1.FLEXIO[25] |
| 17 | GPIO_26 | √ | – | I, PD | gpio2.IO[26] | usdhc3.DATA2 | pdm.BIT_STREAM[1] | lcdif.D[22] | tpm5.CH3 | dap.TDI | spi8.PCS1 | sai3.TX_SYNC |
| 83 | GPIO_27 | √ | – | I, PD | gpio2.IO[27] | usdhc3.DATA3 | can2.RX | lcdif.D[23] | tpm6.CH3 | dap.TMS_SWDIO | spi5.PCS1 | flexio1.FLEXIO[27] |
| 14 | GPIO_28 | √ | – | I, PD | gpio2.IO[28] | i2c3.SDA | – | – | – | – | – | flexio1.FLEXIO[28] |
| 15 | GPIO_29 | √ | – | I, PD | gpio2.IO[29] | i2c3.SCL | – | – | – | – | – | flexio1.FLEXIO[29] |

### 2.2 Clock Outputs

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 196 | CCM_CLKO1 | – | √ | O, low | ccmsrcgpcmix.CLKO1 | – | – | – | flexio1.FLEXIO[26] | gpio3.IO[26] | – | – |
| 198 | CCM_CLKO2 | √ | √ | O, low | ccmsrcgpcmix.CLKO2 | – | – | – | flexio1.FLEXIO[27] | gpio3.IO[27] | – | – |
| 194 | CCM_CLKO3 | √ | √ | I, PD | ccmsrcgpcmix.CLKO3 | – | – | – | flexio2.FLEXIO[28] | gpio4.IO[28] | – | – |
| 192 | CCM_CLKO4 | √ | √ | I, PD | ccmsrcgpcmix.CLKO4 | – | – | – | flexio2.FLEXIO[29] | gpio4.IO[29] | – | – |

### 2.3 JTAG

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 48 | JTAG_TDI | – | √ | I, PU | dap.TDI | mqs2.LEFT | – | can2.TX | flexio2.FLEXIO[30] | gpio3.IO[28] | uart5.RX | – |
| 49 | JTAG_TMS | – | √ | I, PU | dap.TMS_SWDIO | – | – | – | flexio2.FLEXIO[31] | gpio3.IO[29] | uart5.RTS_B | – |
| 50 | JTAG_TCK | – | √ | I, PD | dap.TCLK_SWCLK | – | – | – | flexio1.FLEXIO[30] | gpio3.IO[30] | uart5.CTS_B | – |
| 47 | JTAG_TDO | – | √ | I | dap.TDO_TRACESWO | mqs2.RIGHT | – | can2.RX | flexio1.FLEXIO[31] | gpio3.IO[31] | uart5.TX | – |

### 2.4 RGMII

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 30 | RGMII1_MDC | √ | √ | I, PD | enet_qos.MDC | uart3.DCD_B | i3c2.SCL | usb1.OTG_ID | flexio2.FLEXIO[0] | gpio4.IO[0] | – | – |
| 29 | RGMII1_MDIO | √ | √ | I, PD | enet_qos.MDIO | uart3.RIN_B | i3c2.SDA | usb1.OTG_PWR | flexio2.FLEXIO[1] | gpio4.IO[1] | – | – |
| 34 | RGMII1_TX3 | √ | √ | I, PD | enet_qos.RGMII_TD3 | – | can2.TX | usb2.OTG_ID | flexio2.FLEXIO[2] | gpio4.IO[2] | – | – |
| 35 | RGMII1_TX2 | √ | √ | I, PD | enet_qos.RGMII_TD2 | In: enet_qos.TX_CLK<br>Out: ccmsrcgpcmix.ENET_CLK_ROOT | can2.RX | usb2.OTG_OC | flexio2.FLEXIO[3] | gpio4.IO[3] | – | – |
| 36 | RGMII1_TX1 | √ | √ | I, PD | enet_qos.RGMII_TD1 | uart3.RTS_B | i3c2.PUR | usb1.OTG_OC | flexio2.FLEXIO[4] | gpio4.IO[4] | i3c2.PUR_B | – |
| 33 | RGMII1_TX0 | √ | √ | I, PD | enet_qos.RGMII_TD0 | uart3.TX | – | – | flexio2.FLEXIO[5] | gpio4.IO[5] | – | – |
| 31 | RGMII1_TX_CTL | √ | √ | I, PD | enet_qos.RGMII_TX_CTL | uart3.DTR_B | – | – | flexio2.FLEXIO[6] | gpio4.IO[6] | – | – |
| 32 | RGMII1_TXC | √ | √ | I, PD | enet_qos.RGMII_TXC | enet_qos.TX_ER | – | – | flexio2.FLEXIO[7] | gpio4.IO[7] | – | – |
| 24 | RGMII1_RX_CTL | √ | √ | I, PD | enet_qos.RGMII_RX_CTL | uart3.DSR_B | – | usb2.OTG_PWR | flexio2.FLEXIO[8] | gpio4.IO[8] | – | – |
| 25 | RGMII1_RXC | √ | √ | I, PD | enet_qos.RGMII_RXC | enet_qos.RX_ER | – | – | flexio2.FLEXIO[9] | gpio4.IO[9] | – | – |
| 23 | RGMII1_RX0 | √ | √ | I, PD | enet_qos.RGMII_RD0 | uart3.RX | – | – | flexio2.FLEXIO[10] | gpio4.IO[10] | – | – |
| 27 | RGMII1_RX1 | √ | √ | I, PD | enet_qos.RGMII_RD1 | uart3.CTS_B | – | lptmr2.ALT1 | flexio2.FLEXIO[11] | gpio4.IO[11] | – | – |
| 26 | RGMII1_RX2 | √ | √ | I, PD | enet_qos.RGMII_RD2 | – | – | lptmr2.ALT2 | flexio2.FLEXIO[12] | gpio4.IO[12] | – | – |
| 28 | RGMII1_RX3 | √ | √ | I, PD | enet_qos.RGMII_RD3 | – | – | lptmr2.ALT3 | flexio2.FLEXIO[13] | gpio4.IO[13] | – | – |
| 224 | RGMII2_MDC | √ | √ | I, PD | enet2.MDC | uart4.DCD_B | sai2.RX_SYNC | – | flexio2.FLEXIO[14] | gpio4.IO[14] | – | – |
| 225 | RGMII2_MDIO | √ | √ | I, PD | enet2.MDIO | uart4.RIN_B | sai2.RX_BCLK | – | flexio2.FLEXIO[15] | gpio4.IO[15] | – | – |
| 228 | RGMII2_TX3 | √ | √ | I, PD | enet2.RGMII_TD3 | – | sai2.RX_DATA[0] | – | flexio2.FLEXIO[16] | gpio4.IO[16] | – | – |
| 229 | RGMII2_TX2 | √ | √ | I, PD | enet2.RGMII_TD2 | In: enet2.TX_CLK<br>Out: ccmsrcgpcmix.ENET_REF_CLK_ROOT | sai2.RX_DATA[1] | – | flexio2.FLEXIO[17] | gpio4.IO[17] | – | – |
| 227 | RGMII2_TX1 | √ | √ | I, PD | enet2.RGMII_TD1 | uart4.RTS_B | sai2.RX_DATA[2] | – | flexio2.FLEXIO[18] | gpio4.IO[18] | – | – |
| 226 | RGMII2_TX0 | √ | √ | I, PD | enet2.RGMII_TD0 | uart4.TX | sai2.RX_DATA[3] | – | flexio2.FLEXIO[19] | gpio4.IO[19] | – | – |
| 231 | RGMII2_TX_CTL | √ | √ | I, PD | enet2.RGMII_TX_CTL | uart4.DTR_B | sai2.TX_SYNC | – | flexio2.FLEXIO[20] | gpio4.IO[20] | – | – |
| 230 | RGMII2_TXC | √ | √ | I, PD | enet2.RGMII_TXC | enet2.TX_ER | sai2.TX_BCLK | – | flexio2.FLEXIO[21] | gpio4.IO[21] | – | – |
| 237 | RGMII2_RX_CTL | √ | √ | I, PD | enet2.RGMII_RX_CTL | uart4.DSR_B | sai2.TX_DATA[0] | – | flexio2.FLEXIO[22] | gpio4.IO[22] | – | – |
| 236 | RGMII2_RXC | √ | √ | I, PD | enet2.RGMII_RXC | enet2.RX_ER | sai2.TX_DATA[1] | – | flexio2.FLEXIO[23] | gpio4.IO[23] | – | – |
| 232 | RGMII2_RX0 | √ | √ | I, PD | enet2.RGMII_RD0 | uart4.RX | sai2.TX_DATA[2] | – | flexio2.FLEXIO[24] | gpio4.IO[24] | – | – |
| 233 | RGMII2_RX1 | √ | √ | I, PD | enet2.RGMII_RD1 | spdif1.IN | sai2.TX_DATA[3] | – | flexio2.FLEXIO[25] | gpio4.IO[25] | – | – |
| 234 | RGMII2_RX2 | √ | √ | I, PD | enet2.RGMII_RD2 | uart4.CTS_B | sai2.MCLK | mqs2.RIGHT | flexio2.FLEXIO[26] | gpio4.IO[26] | – | – |
| 235 | RGMII2_RX3 | √ | √ | I, PD | enet2.RGMII_RD3 | spdif1.OUT | spdif1.IN | mqs2.LEFT | flexio2.FLEXIO[27] | gpio4.IO[27] | – | – |

### 2.5 SD3 / SDIO

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 72 | SD3_CLK | – | √ | I, PD | usdhc3.CLK | flexspi.A_SCLK | – | – | flexio1.FLEXIO[20] | gpio3.IO[20] | – | – |
| 71 | SD3_CMD | – | √ | I, PD | usdhc3.CMD | flexspi.A_SS0_B | – | – | flexio1.FLEXIO[21] | gpio3.IO[21] | – | – |
| 69 | SD3_DATA0 | – | √ | I, PD | usdhc3.DATA0 | flexspi.A_DATA[0] | – | – | flexio1.FLEXIO[22] | gpio3.IO[22] | – | – |
| 68 | SD3_DATA1 | – | √ | I, PD | usdhc3.DATA1 | flexspi.A_DATA[1] | – | – | flexio1.FLEXIO[23] | gpio3.IO[23] | – | – |
| 67 | SD3_DATA2 | – | √ | I, PD | usdhc3.DATA2 | flexspi.A_DATA[2] | – | – | flexio1.FLEXIO[24] | gpio3.IO[24] | – | – |
| 66 | SD3_DATA3 | – | √ | I, PD | usdhc3.DATA3 | flexspi.A_DATA[3] | – | – | flexio1.FLEXIO[25] | gpio3.IO[25] | – | – |

### 2.6 SD2 / SD Card

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 81 | SD_DET | √ | – | I, PD | usdhc2.CD_B | enet_qos.1588_EVENT0_IN | i3c2.SCL | – | flexio1.FLEXIO[0] | gpio3.IO[0] | – | – |
| 74 | SD2_CLK | √ | – | I, PD | usdhc2.CLK | enet_qos.1588_EVENT0_OUT | i3c2.SDA | – | flexio1.FLEXIO[1] | gpio3.IO[1] | – | – |
| 75 | SD2_CMD | √ | – | I, PD | usdhc2.CMD | enet2.1588_EVENT0_IN | i3c2.PUR | i3c2.PUR_B | flexio1.FLEXIO[2] | gpio3.IO[2] | – | – |
| 77 | SD2_DATA0 | √ | – | I, PD | usdhc2.DATA0 | enet2.1588_EVENT0_OUT | can2.TX | – | flexio1.FLEXIO[3] | gpio3.IO[3] | – | – |
| 78 | SD2_DATA1 | √ | – | I, PD | usdhc2.DATA1 | enet2.1588_EVENT1_IN | can2.RX | – | flexio1.FLEXIO[4] | gpio3.IO[4] | – | – |
| 79 | SD2_DATA2 | √ | – | I, PD | usdhc2.DATA2 | enet2.1588_EVENT1_OUT | mqs2.RIGHT | – | flexio1.FLEXIO[5] | gpio3.IO[5] | – | – |
| 80 | SD2_DATA3 | √ | – | I, PD | usdhc2.DATA3 | lptmr2.ALT1 | mqs2.LEFT | – | flexio1.FLEXIO[6] | gpio3.IO[6] | – | – |

### 2.7 I2C

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 13 | I2C1_SCL | √ | – | I, PD | i2c1.SCL | i3c1.SCL | uart1.DCD_B | tpm2.CH0 | – | gpio1.IO[0] | – | – |
| 12 | I2C1_SDA | √ | – | I, PD | i2c1.SDA | i3c1.SDA | uart1.RIN_B | tpm2.CH1 | – | gpio1.IO[1] | – | – |
| 220 | I2C2_SCL | √ | – | I, PD | i2c2.SCL | – | – | – | – | – | – | – |
| 221 | I2C2_SDA | √ | – | I, PD | i2c2.SDA | – | – | – | – | – | – | – |

### 2.8 UART

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | UART1_RXD | √ | – | I, PD | uart1.RX | seco.RX | spi2.SIN | tpm1.CH0 | – | gpio1.IO[4] | – | – |
| 4 | UART1_TXD | √ | – | I, PD | uart1.TX | seco.TX | spi2.PCS0 | tpm1.CH1 | – | gpio1.IO[5]<br>ccmsrcgpcmix.BOOT_MODE[0] | – | – |
| 7 | UART2_RXD | √ | – | I, PD | uart2.RX | uart1.CTS_B | spi2.SOUT | tpm1.CH2 | sai1.MCLK | gpio1.IO[6] | – | – |
| 6 | UART2_TXD | √ | – | I, PD | uart2.TX | uart1.RTS_B | spi2.SCK | tpm1.CH3 | – | gpio1.IO[7]<br>ccmsrcgpcmix.BOOT_MODE[1] | – | – |

### 2.9 PDM

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 204 | PDM_CLK | √ | – | I, PD | pdm.CLK | mqs1.LEFT | – | – | lptmr1.ALT1 | gpio1.IO[8] | can1.TX | – |
| 202 | PDM_DATA0 | √ | – | I, PD | pdm.BIT_STREAM[0] | mqs1.RIGHT | spi1.PCS1 | tpm1.EXTCLK | lptmr1.ALT2 | gpio1.IO[9] | can1.RX | – |
| 200 | PDM_DATA1 | √ | – | I, PD | pdm.BIT_STREAM[1] | m33.NMI | spi2.PCS1 | tpm2.EXTCLK | lptmr1.ALT3 | gpio1.IO[10] | – | – |

### 2.10 SAI

| Pin | Name | XW | Wake | Reset | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 52 | SAI_TXFS | √ | – | I, PD | sai1.TX_SYNC | sai1.TX_DATA[1] | spi1.PCS0 | uart2.DTR_B | mqs1.LEFT | gpio1.IO[11]<br>ccmsrcgpcmix.BOOT_MODE[2] | – | – |
| 55 | SAI_TXC | – | – | I, PD | sai1.TX_BCLK | uart2.CTS_B | spi1.SIN | uart1.DSR_B | can1.RX | gpio1.IO[12] | – | – |
| 54 | SAI_TXD | √ | – | I, PD | sai1.TX_DATA[0] | uart2.RTS_B | spi1.SCK | uart1.DTR_B | can1.TX | gpio1.IO[13]<br>ccmsrcgpcmix.BOOT_MODE[3] | – | – |
| 53 | SAI_RXD | – | – | I, PD | sai1.RX_DATA[0] | sai1.MCLK | spi1.SOUT | uart2.DSR_B | mqs1.RIGHT | gpio1.IO[14] | – | – |

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [SRG093X Series GPIO Configuration V1.0](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/reference/Quectel_SRG093X_Series_GPIO_Configuration_V1.0.xlsx) [XLSX]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

# Quectel SRG093X and SRG093XW Display Guide

This document describes how to use and adapt MIPI DSI, parallel RGB, and LVDS panels on SRG093X and SRG093XW.

## 1. Supported Panels

The public source code includes drivers and device trees for the following panels:

| Interface | Panel | Resolution | Kernel driver | Device tree | Modules |
|---|---|---|---|---|---|
| MIPI DSI (default) | Himax HX8399, 4 lanes | 1080 × 1920 | `panel-quectel-mipi-hx8399.c` | Default device tree of the module | SRG093X, SRG093XW |
| Parallel RGB | Ilitek ILI6137, 5.0 inch | 800 × 480 | `panel-quectel-rgb.c` | `imx93-quectel-rgb-panel.dtb` | SRG093X |
| LVDS | 8.0 inch TFT | 800 × 1280 | `panel-quectel-lvds.c` | `imx93-quectel-lvds-panel.dtb` | SRG093X, SRG093XW |

The drivers are in `drivers/gpu/drm/panel/`, and the device trees are in `arch/arm64/boot/dts/freescale/` in the kernel source.

The processor has one display controller (LCDIF), so all active interfaces show the same output.

## 2. Connect the Panel

Turn off the board before connecting a panel.

| Interface | EVB connector | Additional setting |
|---|---|---|
| MIPI DSI | J0601 | None |
| Parallel RGB | J2019 | S1301: bit 2 ON, bit 3 OFF |
| LVDS | J0501 | Not supported on EVB V1.2. Check the EVB version printed on the board |

- Parallel RGB uses many GPIO pins and conflicts with other functions, including the audio codec. On the TE-A board, the codec is connected by default. Contact a Quectel FAE before changing the hardware to use RGB.
- Parallel RGB is not available on SRG093XW, because some of the pins are used inside the module.

## 3. Select the Panel

The MIPI panel works without any configuration. To use another panel, stop the boot process, enter the U-Boot command line, and select the device tree.

RGB panel:

```text
setenv fdtfile imx93-quectel-rgb-panel.dtb
saveenv
run bootcmd
```

LVDS panel:

```text
setenv fdtfile imx93-quectel-lvds-panel.dtb
saveenv
run bootcmd
```

To return to the MIPI panel, set `fdtfile` to `imx93-quectel-srg093x.dtb` for SRG093X or `imx93-quectel-srg093xw.dtb` for SRG093XW, then run `saveenv`.

## 4. Test the Display

Stop Weston first, because it occupies the display:

```bash
systemctl stop weston
modetest
```

In the `Connectors` section, find the connector with the status `connected`, and note its ID and mode. The connector is `DSI-1` for MIPI and `DPI-1` for RGB. Then show the test pattern. In this example, the connector ID is 35 and the mode is 1080x1920:

```bash
modetest -s 35:1080x1920
```

Press Ctrl+C to stop the test, then restart Weston and display an image:

```bash
systemctl start weston
gst-launch-1.0 filesrc location=test.png ! pngdec ! imagefreeze ! videoconvert ! waylandsink
```

To rotate the image by 90° clockwise, add `! videoflip method=clockwise` before `! waylandsink`.

## 5. Backlight

All three panels use the same PWM backlight, with 101 levels from 0 to 100. The default level is 80 and the PWM frequency is 25 kHz.

```bash
cat /sys/class/backlight/backlight/max_brightness
cat /sys/class/backlight/backlight/actual_brightness
echo 50 > /sys/class/backlight/backlight/brightness
```

`max_brightness` and `actual_brightness` are read-only. Use `brightness` to change the level.

## 6. Boot Logo

1. Prepare an image that is not larger than the panel resolution, then convert it to a 224-color PPM file on the host:

```bash
sudo apt-get install netpbm
pngtopnm logo.png > logo.pnm
pnmquant 224 logo.pnm > logo_224.pnm
pnmtoplainpnm logo_224.pnm > logo_linux_clut224.ppm
```

2. Replace `drivers/video/logo/logo_linux_clut224.ppm` in the kernel source with this file. Keep the file name.
3. Rebuild the kernel and flash the image.

To center the logo and show it only once, add these kernel parameters to `bootargs` through the U-Boot variable `mmcargs`:

```text
fbcon=logo-pos:center,logo-count:1
```

To hide the Yocto progress bar during startup:

```bash
systemctl disable psplash-start
systemctl disable psplash-systemd
```

## 7. Adapt a New Panel

1. **Driver:** Add a DRM panel driver in `drivers/gpu/drm/panel/`, or modify the closest existing driver. Follow the power-on, reset, and initialization sequence in the panel data sheet.
2. **Timing:** Set the values of `struct drm_display_mode` according to the panel data sheet.
3. **Clock:** Calculate the pixel clock and the video PLL clock, and set both in `assigned-clock-rates` of the `&lcdif` node.
4. **PLL table:** If the PLL frequency is not in `drivers/clk/imx/clk-fracn-gppll.c`, add an entry for it.
5. **Device tree:** Describe the panel, its GPIOs, supplies, backlight, and data connections.
6. **Kernel configuration:** Add the driver to `Kconfig`, `Makefile`, and `imx_v8_defconfig`.

### Clock Calculation

The pixel clock is `htotal × vtotal × frame rate`. The video PLL clock depends on the interface:

| Interface | Video PLL clock | Example panel | Pixel clock | Video PLL clock |
|---|---|---|---|---|
| MIPI DSI, RGB888, 4 lanes | Pixel clock × 24 / 4 / 2 = pixel clock × 3 | HX8399 | 141.947 MHz | 425.841 MHz |
| Parallel RGB | Pixel clock × 3 | ILI6137 | 33.453 MHz | 100.359 MHz |
| LVDS, 4 lanes | Pixel clock × 7 | 8.0 inch TFT | 69.790 MHz | 488.530 MHz |

For example, HX8399 has `htotal` = 1080 + 60 + 12 + 70 = 1222 and `vtotal` = 1920 + 9 + 4 + 3 = 1936. At 60 fps, the pixel clock is 1222 × 1936 × 60 ≈ 141.947 MHz.

### Main MIPI DSI Properties

| Property | Description |
|---|---|
| `dsi-lanes` | Number of data lanes, 1 to 4 |
| `video-mode` | 0: burst mode. 1: non-burst mode with sync events. 2: non-burst mode with sync pulses |
| `reset-gpios` | Panel reset pin |
| `backlight` | Backlight node |
| `width-mm`, `height-mm` | Physical size of the panel |

### Troubleshooting

| Symptom | Check |
|---|---|
| Backlight is off | Backlight supply, PWM pin, and `brightness` value |
| Backlight is on, but there is no image | Panel power-on and reset sequence, initialization commands, and data connections |
| Image flickers or is shifted | Timing values, pixel clock, and video PLL clock |
| `modetest` shows no connected panel | `fdtfile` value in U-Boot, panel driver, and `status` in the device tree |

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Display Driver Development Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E6%98%BE%E7%A4%BA%E9%A9%B1%E5%8A%A8_%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

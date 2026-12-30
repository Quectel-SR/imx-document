# Quectel SRG093X and SRG093XW Camera Guide

This document describes how to use the MIPI CSI camera on SRG093X and SRG093XW, and what to change for another camera module.

## 1. Camera Path

The default configuration supports the AR0144 camera module with an onsemi AP1302 image signal processor (ISP):

`AR0144 sensor → AP1302 ISP → MIPI CSI (2 lanes) → i.MX 93 ISI → /dev/video0`

The AP1302 converts the raw sensor data to formats such as YUYV, so image processing does not load the Cortex-A55 cores.

| Component | Kernel driver | I2C address |
|---|---|---|
| AP1302 ISP | `drivers/media/i2c/ap1302.c` | `0x3c` on `lpi2c3` |
| ADP5585 I/O expander, controls camera power | `drivers/mfd/adp5585.c`, `drivers/gpio/gpio-adp5585.c`, `drivers/pwm/pwm-adp5585.c` | `0x34` on `lpi2c3` |

## 2. Connect and Check the Camera

1. Turn off the board and connect the camera module to J0301.
2. Turn on the board, log in to Linux, and check the kernel log:

```bash
dmesg | grep -E 'ap1302|mx8-img-md'
```

The camera is ready when the log contains `Load firmware successfully` and `Registered mxc_isi.0.capture as /dev/video0`. A `Direct firmware load ... failed with error -2` message may appear earlier in the log. It can be ignored if the firmware is loaded successfully later.

3. List the video device, pixel formats, and resolutions:

```bash
v4l2-ctl --list-devices
v4l2-ctl -d0 --list-formats
v4l2-ctl -d0 --list-framesizes YUYV
```

The reported resolutions are 1920 × 1080, 1280 × 800, 1280 × 720, and 640 × 480. The examples below use 1280 × 800.

## 3. Preview and Capture

Preview on the display:

```bash
gst-launch-1.0 -v v4l2src device=/dev/video0 ! \
    "video/x-raw,format=YUY2,width=1280,height=800" ! queue ! waylandsink
```

Save 10 frames to a file with GStreamer:

```bash
gst-launch-1.0 -v v4l2src device=/dev/video0 num-buffers=10 ! \
    "video/x-raw,format=YUY2,width=1280,height=800" ! queue ! filesink location=test.yuv
```

Or save 10 frames with `v4l2-ctl`:

```bash
v4l2-ctl -d0 --set-fmt-video=width=1280,height=800,pixelformat=YUYV \
    --stream-mmap=4 --stream-count=10 --stream-to=test.yuv
```

Each 1280 × 800 YUYV frame is 2,048,000 bytes. To view the file on a PC:

```bash
ffplay -f rawvideo -pixel_format yuyv422 -video_size 1280x800 test.yuv
```

## 4. Use Another Camera Module

### 4.1 With AP1302

The AP1302 needs firmware that matches the sensor. The AR0144 firmware is already included in the image as `/lib/firmware/imx/camera/ap1302.fw`. For another sensor:

1. Obtain the firmware for the sensor from the [onsemi AP1302 firmware repository](https://github.com/ONSemiconductor/ap1302_binaries/tree/main/NXP_i.MX93), and read the license terms.
2. Rename the file to `ap1302.fw` and copy it to `/lib/firmware/imx/camera/` on the board.
3. Check the camera supplies in `imx93-quectel-srg093x-common.dts`. The default configuration provides 1.2 V, 1.8 V, 2.8 V, and 3.3 V through the ADP5585. Adjust the voltages and the power-on sequence to the new camera module.
4. Restart the board and check the kernel log again.

### 4.2 Without AP1302

A V4L2 driver for the sensor or for another ISP is required. In the device tree, connect its output `port` to `mipi_csi_ep`, and set these properties of the `&mipi_csi` endpoint according to the sensor:

| Property | Default value | Description |
|---|---|---|
| `data-lanes` | `<2>` | Number of CSI data lanes |
| `cfg-clk-range` | `<28>` | D-PHY configuration clock range |
| `hs-clk-range` | `<0x2b>` | D-PHY high-speed clock range, which depends on the data rate of each lane |

For camera module selection, contact a Quectel FAE.

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Camera Development Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG093X%E7%B3%BB%E5%88%97_Linux_%E6%91%84%E5%83%8F%E5%A4%B4%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

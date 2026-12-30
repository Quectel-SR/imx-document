# Quectel SRG093X 和 SRG093XW 摄像头指南

本文介绍如何在 SRG093X 和 SRG093XW 上使用 MIPI CSI 摄像头，以及更换其他摄像头模组时需要修改的内容。

## 1. 摄像头数据通路

默认配置支持 AR0144 摄像头模组，搭配 onsemi AP1302 图像信号处理器（ISP）：

`AR0144 传感器 → AP1302 ISP → MIPI CSI（2 lane）→ i.MX 93 ISI → /dev/video0`

AP1302 将传感器原始数据转换为 YUYV 等格式，因此图像处理不占用 Cortex-A55 的算力。

| 器件 | 内核驱动 | I2C 地址 |
|---|---|---|
| AP1302 ISP | `drivers/media/i2c/ap1302.c` | `lpi2c3` 上的 `0x3c` |
| ADP5585 I/O 扩展器，控制摄像头供电 | `drivers/mfd/adp5585.c`、`drivers/gpio/gpio-adp5585.c`、`drivers/pwm/pwm-adp5585.c` | `lpi2c3` 上的 `0x34` |

## 2. 连接并检查摄像头

1. 关闭开发板电源，将摄像头模组连接到 J0301。
2. 给开发板上电并登录 Linux，查看内核日志：

```bash
dmesg | grep -E 'ap1302|mx8-img-md'
```

日志中出现 `Load firmware successfully` 和 `Registered mxc_isi.0.capture as /dev/video0` 时，表示摄像头已就绪。日志前部可能出现 `Direct firmware load ... failed with error -2`，如果固件随后加载成功，可以忽略该信息。

3. 查看视频设备、像素格式和分辨率：

```bash
v4l2-ctl --list-devices
v4l2-ctl -d0 --list-formats
v4l2-ctl -d0 --list-framesizes YUYV
```

列出的分辨率包括 1920 × 1080、1280 × 800、1280 × 720 和 640 × 480。以下示例使用 1280 × 800。

## 3. 预览与采集

在显示屏上预览：

```bash
gst-launch-1.0 -v v4l2src device=/dev/video0 ! \
    "video/x-raw,format=YUY2,width=1280,height=800" ! queue ! waylandsink
```

使用 GStreamer 将 10 帧数据保存到文件：

```bash
gst-launch-1.0 -v v4l2src device=/dev/video0 num-buffers=10 ! \
    "video/x-raw,format=YUY2,width=1280,height=800" ! queue ! filesink location=test.yuv
```

或使用 `v4l2-ctl` 保存 10 帧数据：

```bash
v4l2-ctl -d0 --set-fmt-video=width=1280,height=800,pixelformat=YUYV \
    --stream-mmap=4 --stream-count=10 --stream-to=test.yuv
```

每帧 1280 × 800 YUYV 数据为 2,048,000 字节。在 PC 上查看该文件：

```bash
ffplay -f rawvideo -pixel_format yuyv422 -video_size 1280x800 test.yuv
```

## 4. 使用其他摄像头模组

### 4.1 使用 AP1302

AP1302 需要与传感器匹配的固件。镜像中已包含 AR0144 的固件，路径为 `/lib/firmware/imx/camera/ap1302.fw`。更换其他传感器时：

1. 从 [onsemi AP1302 固件仓库](https://github.com/ONSemiconductor/ap1302_binaries/tree/main/NXP_i.MX93)获取对应传感器的固件，并阅读许可条款。
2. 将文件重命名为 `ap1302.fw`，并复制到开发板的 `/lib/firmware/imx/camera/` 目录。
3. 检查 `imx93-quectel-srg093x-common.dts` 中的摄像头供电配置。默认配置通过 ADP5585 提供 1.2 V、1.8 V、2.8 V 和 3.3 V，请根据新摄像头模组调整电压和上电时序。
4. 重启开发板，并再次检查内核日志。

### 4.2 不使用 AP1302

需要提供传感器或其他 ISP 的 V4L2 驱动。在设备树中，将其输出 `port` 连接到 `mipi_csi_ep`，并根据传感器设置 `&mipi_csi` endpoint 的以下属性：

| 属性 | 默认值 | 说明 |
|---|---|---|
| `data-lanes` | `<2>` | CSI 数据 lane 数量 |
| `cfg-clk-range` | `<28>` | D-PHY 配置时钟范围 |
| `hs-clk-range` | `<0x2b>` | D-PHY 高速时钟范围，取决于每 lane 的数据速率 |

如需摄像头模组选型支持，请联系 Quectel FAE。

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux 摄像头开发指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG093X%E7%B3%BB%E5%88%97_Linux_%E6%91%84%E5%83%8F%E5%A4%B4%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

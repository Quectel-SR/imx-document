# Quectel SRG093X 和 SRG093XW 显示指南

本文介绍如何在 SRG093X 和 SRG093XW 上使用和适配 MIPI DSI、并行 RGB 和 LVDS 显示屏。

## 1. 支持的显示屏

公开源码包含以下显示屏的驱动和设备树：

| 接口 | 显示屏 | 分辨率 | 内核驱动 | 设备树 | 适用模组 |
|---|---|---|---|---|---|
| MIPI DSI（默认） | Himax HX8399，4 lane | 1080 × 1920 | `panel-quectel-mipi-hx8399.c` | 模组的默认设备树 | SRG093X、SRG093XW |
| 并行 RGB | Ilitek ILI6137，5.0 英寸 | 800 × 480 | `panel-quectel-rgb.c` | `imx93-quectel-rgb-panel.dtb` | SRG093X |
| LVDS | 8.0 英寸 TFT | 800 × 1280 | `panel-quectel-lvds.c` | `imx93-quectel-lvds-panel.dtb` | SRG093X、SRG093XW |

驱动位于内核源码的 `drivers/gpu/drm/panel/` 目录，设备树位于 `arch/arm64/boot/dts/freescale/` 目录。

处理器只有一个显示控制器（LCDIF），因此所有启用的显示接口输出相同画面。

## 2. 连接显示屏

连接显示屏前，请先关闭开发板电源。

| 接口 | EVB 连接器 | 其他设置 |
|---|---|---|
| MIPI DSI | J0601 | 无 |
| 并行 RGB | J2019 | S1301：位 2 为 ON，位 3 为 OFF |
| LVDS | J0501 | EVB V1.2 不支持，请查看板上印刷的 EVB 版本 |

- 并行 RGB 占用大量 GPIO，与音频 Codec 等功能存在引脚冲突。TE-A 板默认连接 Codec，如需改动硬件以使用 RGB，请先联系 Quectel FAE。
- SRG093XW 的部分相关引脚已在模组内部使用，因此不支持并行 RGB。

## 3. 选择显示屏

使用 MIPI 显示屏时无需配置。使用其他显示屏时，请中断启动过程，进入 U-Boot 命令行并选择设备树。

RGB 显示屏：

```text
setenv fdtfile imx93-quectel-rgb-panel.dtb
saveenv
run bootcmd
```

LVDS 显示屏：

```text
setenv fdtfile imx93-quectel-lvds-panel.dtb
saveenv
run bootcmd
```

如需恢复 MIPI 显示屏，请将 `fdtfile` 设为 `imx93-quectel-srg093x.dtb`（SRG093X）或 `imx93-quectel-srg093xw.dtb`（SRG093XW），然后执行 `saveenv`。

## 4. 测试显示

Weston 会占用显示设备，请先停止：

```bash
systemctl stop weston
modetest
```

在 `Connectors` 部分找到状态为 `connected` 的连接器，记录其 ID 和显示模式。MIPI 对应 `DSI-1`，RGB 对应 `DPI-1`。然后显示测试图案，以下示例中连接器 ID 为 35，显示模式为 1080x1920：

```bash
modetest -s 35:1080x1920
```

按 Ctrl+C 结束测试，然后重新启动 Weston 并显示图片：

```bash
systemctl start weston
gst-launch-1.0 filesrc location=test.png ! pngdec ! imagefreeze ! videoconvert ! waylandsink
```

如需将画面顺时针旋转 90°，可在 `! waylandsink` 之前添加 `! videoflip method=clockwise`。

## 5. 背光

三种显示屏共用同一套 PWM 背光，亮度分为 0 ~ 100 共 101 级，默认为 80，PWM 频率为 25 kHz。

```bash
cat /sys/class/backlight/backlight/max_brightness
cat /sys/class/backlight/backlight/actual_brightness
echo 50 > /sys/class/backlight/backlight/brightness
```

`max_brightness` 和 `actual_brightness` 为只读，请通过 `brightness` 修改亮度。

## 6. 启动 Logo

1. 准备一张不大于显示屏分辨率的图片，并在主机上转换为 224 色 PPM 文件：

```bash
sudo apt-get install netpbm
pngtopnm logo.png > logo.pnm
pnmquant 224 logo.pnm > logo_224.pnm
pnmtoplainpnm logo_224.pnm > logo_linux_clut224.ppm
```

2. 用该文件替换内核源码中的 `drivers/video/logo/logo_linux_clut224.ppm`，文件名保持不变。
3. 重新编译内核并烧录镜像。

如需将 Logo 居中且只显示一个，可通过 U-Boot 变量 `mmcargs` 在 `bootargs` 中加入以下内核参数：

```text
fbcon=logo-pos:center,logo-count:1
```

隐藏启动过程中的 Yocto 进度条：

```bash
systemctl disable psplash-start
systemctl disable psplash-systemd
```

## 7. 适配新显示屏

1. **驱动：** 在 `drivers/gpu/drm/panel/` 中新增 DRM panel 驱动，或修改最接近的现有驱动。上电、复位和初始化时序应遵循显示屏规格书。
2. **时序参数：** 按照显示屏规格书设置 `struct drm_display_mode` 中的各项参数。
3. **时钟：** 计算像素时钟和视频 PLL 时钟，并在 `&lcdif` 节点的 `assigned-clock-rates` 中设置。
4. **PLL 表：** 如果 `drivers/clk/imx/clk-fracn-gppll.c` 中没有所需的 PLL 频率，需要新增对应条目。
5. **设备树：** 描述显示屏及其 GPIO、供电、背光和数据连接。
6. **内核配置：** 在 `Kconfig`、`Makefile` 和 `imx_v8_defconfig` 中加入该驱动。

### 时钟计算

像素时钟 = `htotal × vtotal × 帧率`。视频 PLL 时钟取决于接口类型：

| 接口 | 视频 PLL 时钟 | 示例显示屏 | 像素时钟 | 视频 PLL 时钟 |
|---|---|---|---|---|
| MIPI DSI，RGB888，4 lane | 像素时钟 × 24 / 4 / 2 = 像素时钟 × 3 | HX8399 | 141.947 MHz | 425.841 MHz |
| 并行 RGB | 像素时钟 × 3 | ILI6137 | 33.453 MHz | 100.359 MHz |
| LVDS，4 lane | 像素时钟 × 7 | 8.0 英寸 TFT | 69.790 MHz | 488.530 MHz |

以 HX8399 为例：`htotal` = 1080 + 60 + 12 + 70 = 1222，`vtotal` = 1920 + 9 + 4 + 3 = 1936，60 fps 时像素时钟为 1222 × 1936 × 60 ≈ 141.947 MHz。

### MIPI DSI 主要属性

| 属性 | 说明 |
|---|---|
| `dsi-lanes` | 数据 lane 数量，1 ~ 4 |
| `video-mode` | 0：突发模式；1：带同步事件的非突发模式；2：带同步脉冲的非突发模式 |
| `reset-gpios` | 显示屏复位引脚 |
| `backlight` | 背光节点 |
| `width-mm`、`height-mm` | 显示屏物理尺寸 |

### 常见问题

| 现象 | 检查项 |
|---|---|
| 背光不亮 | 背光供电、PWM 引脚和 `brightness` 值 |
| 背光亮但无画面 | 显示屏上电和复位时序、初始化命令及数据连接 |
| 画面闪烁或偏移 | 时序参数、像素时钟和视频 PLL 时钟 |
| `modetest` 中没有已连接的显示屏 | U-Boot 中的 `fdtfile`、显示屏驱动和设备树中的 `status` |

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux 显示驱动开发指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E6%98%BE%E7%A4%BA%E9%A9%B1%E5%8A%A8_%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

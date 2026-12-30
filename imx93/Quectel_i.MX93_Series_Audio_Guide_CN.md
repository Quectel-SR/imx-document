# Quectel SRG093X 和 SRG093XW 音频指南

本文介绍如何在 SR-IMXM-EVB 上测试 SRG093X 和 SRG093XW 的音频播放与录音功能。

## 1. 音频设备

| 声卡 | 硬件 | 适用范围 |
|---|---|---|
| `wm8962audio` | SAI3 上的 WM8962 Codec：耳机、扬声器和麦克风 | SRG093X、SRG093XW |
| `bt-sco-audio` | SAI1 上的 PCM，用于蜂窝模组或蓝牙模组语音 | SRG093X |
| `micfil-audio` | PDM 麦克风 | SRG093XW，需使用单独的设备树 |

## 2. 连接硬件

1. 关闭开发板电源，将耳机连接到 J1501，或将扬声器连接到 J1502（右声道）和 J1503（左声道）。
2. 检查 TE-A 板上的 5 个音频选择电阻。这些电阻必须竖向焊接，Codec 才能接通。如果不是，请联系 Quectel FAE。

## 3. 检查声卡

```bash
cat /proc/asound/cards
aplay -l
arecord -l
```

列表中应包含 `wm8962audio`。声卡编号会随启用的设备而变化，因此以下示例使用声卡名称而不是编号。

## 4. 播放

播放镜像中自带的示例文件：

```bash
aplay -D sysdefault:CARD=wm8962audio /unit_tests/ASRC/audio8k16S.wav
```

## 5. 录音

以 48 kHz 采样率录制 10 秒双声道音频，然后播放：

```bash
arecord -D sysdefault:CARD=wm8962audio -r 48000 -f S16_LE -c 2 -d 10 test.wav
aplay -D sysdefault:CARD=wm8962audio test.wav
```

| 选项 | 含义 |
|---|---|
| `-D` | 音频设备 |
| `-r` | 采样率，单位 Hz |
| `-f` | 采样格式 |
| `-c` | 声道数 |
| `-d` | 时长，单位秒 |

## 6. 音量

列出控制项及其编号：

```bash
amixer -c wm8962audio controls
```

然后通过 `numid` 设置控制项。设置前请先确认其名称和取值范围。`<numid>` 和 `<value>` 为占位符：

```bash
amixer -c wm8962audio cget numid=<numid>
amixer -c wm8962audio cset numid=<numid> <value>,<value>
```

使用耳机时，请从较低音量开始调节。也可以使用 `alsamixer -c wm8962audio` 在文本界面中设置。

## 7. SRG093XW 的 PDM 麦克风

PDM 麦克风与 CAN1 使用相同的引脚，因此该配置会禁用 CAN。在 U-Boot 中选择设备树：

```text
setenv fdtfile imx93-quectel-srg093xw-pdm-mic.dtb
saveenv
run bootcmd
```

启动后，`arecord -l` 应列出 `micfil-audio`。如需恢复默认配置，请将 `fdtfile` 设为 `imx93-quectel-srg093xw.dtb`。

## 8. 常见问题

| 现象 | 检查项 |
|---|---|
| 未列出 `wm8962audio` | 5 个电阻的焊接方向，以及 `dmesg` 中包含 `wm8962` 的信息 |
| 正常播放但没有声音 | 耳机或扬声器连接，以及 `alsamixer` 中的静音开关和音量 |
| 录音无声 | `alsamixer` 中的输入通路和麦克风增益 |
| 提示设备忙 | PipeWire 或其他程序是否正在使用声卡 |

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux 音频功能测试指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E9%9F%B3%E9%A2%91%E5%8A%9F%E8%83%BD%E6%B5%8B%E8%AF%95%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

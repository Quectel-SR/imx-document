# Quectel SRG093X and SRG093XW Audio Guide

This document describes how to test audio playback and recording on SRG093X and SRG093XW with the SR-IMXM-EVB.

## 1. Audio Devices

| Sound card | Hardware | Availability |
|---|---|---|
| `wm8962audio` | WM8962 codec on SAI3: headset, speakers, and microphone | SRG093X, SRG093XW |
| `bt-sco-audio` | PCM on SAI1, for voice with a cellular or Bluetooth module | SRG093X |
| `micfil-audio` | PDM microphones | SRG093XW, with a separate device tree |

## 2. Connect the Hardware

1. Turn off the board. Connect a headset to J1501, or connect speakers to J1502 (right) and J1503 (left).
2. Check the five audio selection resistors on the TE-A board. They must be fitted vertically to connect the codec. If they are not, contact a Quectel FAE.

## 3. Check the Sound Card

```bash
cat /proc/asound/cards
aplay -l
arecord -l
```

`wm8962audio` should be listed. The card number can change with the enabled devices, so the examples below use the card name instead of the number.

## 4. Playback

Play the sample file that is included in the image:

```bash
aplay -D sysdefault:CARD=wm8962audio /unit_tests/ASRC/audio8k16S.wav
```

## 5. Recording

Record 10 seconds of stereo audio at 48 kHz, then play it back:

```bash
arecord -D sysdefault:CARD=wm8962audio -r 48000 -f S16_LE -c 2 -d 10 test.wav
aplay -D sysdefault:CARD=wm8962audio test.wav
```

| Option | Meaning |
|---|---|
| `-D` | Audio device |
| `-r` | Sampling rate in Hz |
| `-f` | Sample format |
| `-c` | Number of channels |
| `-d` | Duration in seconds |

## 6. Volume

List the controls and their numbers:

```bash
amixer -c wm8962audio controls
```

Then set a control by its `numid`. Check the name and the allowed range of the control first. `<numid>` and `<value>` are placeholders:

```bash
amixer -c wm8962audio cget numid=<numid>
amixer -c wm8962audio cset numid=<numid> <value>,<value>
```

Start with a low volume when using a headset. `alsamixer -c wm8962audio` provides the same settings in a text interface.

## 7. PDM Microphones on SRG093XW

The PDM microphones use the same pins as CAN1, so CAN is disabled in this configuration. In U-Boot, select the device tree:

```text
setenv fdtfile imx93-quectel-srg093xw-pdm-mic.dtb
saveenv
run bootcmd
```

After startup, `arecord -l` should list `micfil-audio`. To return to the default configuration, set `fdtfile` to `imx93-quectel-srg093xw.dtb`.

## 8. Troubleshooting

| Symptom | Check |
|---|---|
| `wm8962audio` is not listed | Direction of the five resistors, and `dmesg` messages that contain `wm8962` |
| Playback runs, but there is no sound | Headset or speaker connection, mute switches, and volume in `alsamixer` |
| Recording is silent | Input path and microphone gain in `alsamixer` |
| Device is busy | Whether PipeWire or another program is using the sound card |

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Audio Function Test Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E9%9F%B3%E9%A2%91%E5%8A%9F%E8%83%BD%E6%B5%8B%E8%AF%95%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

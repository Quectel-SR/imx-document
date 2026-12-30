# Quectel SRG093X 和 SRG093XW 蜂窝网络指南

本文介绍如何将 Quectel 蜂窝模组接入 SRG093X 和 SRG093XW、建立数据连接并测试语音通话。

> **获取方式：** 公开源码不包含 Wi-Fi/BT、HaLow 和蜂窝等功能。如需获取本文所需的软件，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

## 1. 支持的模组

| 蜂窝模组 | 连接方式 | 默认网络驱动 | 网络接口 |
|---|---|---|---|
| EG21-GL、EG25-GL（Mini PCIe） | J2201 | `qmi_wwan_q` 或 `qmi_wwan` | `wwan0` |
| EG916Q-GL（Mini PCIe） | J2201 | `cdc_ether`（ECM） | `usb0` 或 `usb1` |
| EG800AK-EU | 安装在 UMTS&LTE EVB 上，连接至 `USB_AP` | `cdc_ether`（ECM） | `usb0` 或 `usb1` |

## 2. 准备硬件

1. 关闭开发板电源，安装蜂窝模组和天线，并将已激活的 SIM 卡插入 J1002。
2. 检查 USB2 的连接。EVB 默认将 USB2 连接到 M.2 接口 J1301，而不是 Mini PCIe 接口。使用 Mini PCIe 接口时，需要去掉 R1403 和 R1404，并在 R1402、R1430、R1405 和 R1409 处焊接 0 Ω 电阻。如果套件已附带蜂窝模组，请先确认是否已完成该改动。如需协助，请联系 Quectel FAE。
3. 连接电源并给开发板上电。

## 3. 检查驱动

```bash
lsusb
dmesg | grep -E 'option|qmi_wwan|cdc'
ls /dev/ttyUSB*
ip link
```

`lsusb` 应列出 Quectel 厂商 ID 为 `2c7c` 的设备。EG21-GL 和 EG25-GL 的串口通常如下：

| 端口 | 功能 |
|---|---|
| `/dev/ttyUSB0` | 诊断 |
| `/dev/ttyUSB1` | GNSS |
| `/dev/ttyUSB2` | AT 命令 |
| `/dev/ttyUSB3` | Modem（PPP） |

连接其他 USB 串口设备时，编号会发生变化。

## 4. 建立数据连接

`quectel-CM` 会自动识别模组及其驱动，建立连接并获取 IP 地址：

```bash
quectel-CM &
```

`quectel-CM` 需保持运行，退出后连接会断开。使用日志中显示的接口名称检查连接：

```bash
ip addr show wwan0
ip route show
ping -I wwan0 -c 4 8.8.8.8
```

断开连接时，请执行 `killall quectel-CM`。

### 常用选项

| 选项 | 说明 |
|---|---|
| `-s <apn> [user password auth]` | APN 和认证信息。`auth`：0 = 无认证，1 = PAP，2 = CHAP |
| `-p <pin>` | SIM 卡 PIN 码 |
| `-4`、`-6` | 使用 IPv4 或 IPv6，同时使用两个选项时为双栈。默认为 IPv4 |
| `-i <interface>` | 连接多个模组时，指定使用的网络接口 |
| `-n <pdn>` | PDN 编号，默认为 1。使用 Verizon 网络时须设为 3 |
| `-f <file>` | 将日志保存到文件 |
| `-v` | 显示 QMI 和 MBIM 消息 |
| `-b` | 网桥模式，仅支持 QMI |

例如，网络需要指定 APN 时：

```bash
quectel-CM -s <apn> &
```

## 5. AT 命令

在 PC 上以 115200 波特率打开 `USB-Enhanced-SERIAL-C`，或在 Linux 中使用 AT 端口。AT 端口被其他程序占用时（例如 ECM 模式下的 `quectel-CM`），请勿同时使用。

| 命令 | 功能 | 正常返回 |
|---|---|---|
| `AT+CPIN?` | SIM 卡状态 | `+CPIN: READY` |
| `AT+CSQ` | 信号强度 | 第一个值为 0 ~ 31，`99` 表示未知 |
| `AT+COPS?` | 当前运营商 | 运营商名称或代码 |
| `AT+CREG?` | 网络注册状态 | `0,1`（本地网络）或 `0,5`（漫游） |
| `AT+CEREG?` | LTE 注册状态 | `0,1`（本地网络）或 `0,5`（漫游） |
| `AT+CGDCONT?` | APN 设置 | PDP 上下文列表 |
| `AT+QCFG="usbnet"` | USB 网络模式 | `0`：QMI；`1`：ECM；`2`：MBIM；`3`：RNDIS |

具体命令和取值因蜂窝模组而异，请参考所用模组的 AT 命令手册。

## 6. 语音通话

语音功能使用 SRG093X 和 EG25-GL 进行测试。SRG093XW 的 SAI1 引脚已在模组内部使用，因此不支持语音通话。

1. 将 S1301 的位 1 设为 ON，使 PCM 信号连接到 Mini PCIe 接口。
2. 将耳机连接到 J1501。
3. 设置 EG25-GL 的 PCM 接口，然后将开发板断电并重新上电：

```text
AT+QDAI=1,1,0,2,0,1,1,1
```

4. 在 Linux 中将 PCM 音频与耳机连通：

```bash
systemctl --user start pipewire wireplumber
pw-loopback --capture alsa_input.platform-sound-bt-sco.mono-fallback \
    --playback alsa_output.platform-sound-wm8962.stereo-fallback &
pw-loopback --capture alsa_input.platform-sound-wm8962.stereo-fallback \
    --playback alsa_output.platform-sound-bt-sco.mono-fallback &
```

5. 通过 AT 端口拨打电话，使用 `ATH` 挂断：

```text
ATD<phone-number>;
```

## 7. 驱动移植

在自有内核中使用时，需要启用以下选项：

```text
CONFIG_USB_SERIAL=y
CONFIG_USB_SERIAL_WWAN=y
CONFIG_USB_SERIAL_OPTION=y
CONFIG_USB_NET_DRIVERS=y
CONFIG_USB_USBNET=y
CONFIG_USB_NET_QMI_WWAN=m
CONFIG_USB_WDM=y
CONFIG_USB_NET_CDCETHER=m
```

`drivers/usb/serial/` 中的串口驱动还需要以下修改：

| 文件 | 修改 | 原因 |
|---|---|---|
| `option.c` | 缺少模组的 USB ID 时进行添加 | 使驱动能够识别模组 |
| `option.c` | 排除网络接口 | 避免串口驱动占用网络接口 |
| `option.c` | 添加 `reset_resume` | USB 休眠后恢复端口 |
| `usb_wwan.c` | 为输出传输设置 `URB_ZERO_PACKET` | 确保长度为包大小整数倍的传输能够正常结束 |

使用 Quectel 的 `qmi_wwan_q` 驱动时，在 `drivers/net/usb/Makefile` 中必须将其放在 `qmi_wwan` 之前。如需与蜂窝模组和内核匹配的驱动版本，请联系 Quectel FAE。

## 8. 常见问题

| 现象 | 检查项 |
|---|---|
| `lsusb` 中没有该模组 | USB2 电阻改动、供电和模组安装 |
| 没有 `/dev/ttyUSB*` 设备 | 内核选项和 `option.c` 中的 USB ID |
| `SIM_ABSENT` 或 SIM 卡未就绪 | SIM 卡方向、激活状态和 PIN 码 |
| 未注册到网络 | 天线、信号强度、支持的频段和运营商限制 |
| 已连接但无法上网 | 是否只有一条默认路由，且使用蜂窝网络接口 |
| 可以访问 IP 地址，但无法访问域名 | `/etc/resolv.conf` 中的 DNS 服务器 |
| `udhcpc` 已获取地址，但接口没有地址 | `udhcpc` 的 `default.script` 是否存在且可执行 |

反馈问题时，请提供 `quectel-CM -v` 日志，以及 `AT+CPIN?`、`AT+CSQ`、`AT+COPS?` 和 `AT+CEREG?` 的返回结果，并先删除其中的电话号码和 SIM 卡号。

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux 蜂窝模组接入用户指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E8%9C%82%E7%AA%9D%E6%A8%A1%E5%9D%97%E6%8E%A5%E5%85%A5_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]
- [QConnectManager Linux 用户指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/reference/Quectel_QConnectManager_Linux_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC_V1.0.pdf) [PDF]
- [UMTS/LTE/5G Linux USB 驱动用户指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/reference/Quectel_UMTS_LTE_5G_Linux_USB_Driver_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC_V1.2.pdf) [PDF]
- [EC2x&EG2x&EG9x&EM05 AT 命令手册（英文）](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/reference/Quectel_EC2x%26EG2x%26EG9x%26EM05_Series_AT_Commands_Manual_V2.2.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

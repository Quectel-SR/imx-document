# Quectel SRG093X 和 SRG093XW 蓝牙指南

本文介绍如何测试 SRG093XW 的蓝牙功能，以及 SRG093X 外接蓝牙模组时的蓝牙功能。

> **获取方式：** 公开源码不包含 Wi-Fi/BT、HaLow 和蜂窝等功能。如需获取本文所需的软件，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

## 1. 支持的功能

| 硬件 | 低功耗蓝牙 | 经典蓝牙（BR/EDR），包括 A2DP 音频 |
|---|---|---|
| SRG093XW（内置） | 支持 | 不支持 |
| SRG093X，在 M.2 接口 J1301 安装 FGS060N 模组 | 支持 | 支持 |

使用 SRG093X 时，请用跳线帽短接 EVB 上的 J1307、J1309、J1310 和 J1311，以连接蓝牙 UART。测试前请先连接天线。

## 2. 启动蓝牙

```bash
modprobe btnxpuart
hciconfig hci0 up
hciconfig -a
systemctl status bluetooth
```

`hci0` 应处于 `UP RUNNING` 状态。如果蓝牙服务未运行，请执行 `systemctl start bluetooth`。

## 3. 低功耗蓝牙服务端

本测试中，开发板作为服务端，安装了 nRF Connect 应用的手机作为客户端。启动 `bluetoothctl`，然后输入：

```text
menu gatt
register-service e2d36f99-8909-4136-9a49-d825508b297b
register-characteristic 0x1234 read
register-characteristic 0x5678 write
register-application
back
menu advertise
name Quectel
back
advertise on
```

请根据提示进行输入，例如服务是否为主服务，以及各特征的初始值。在手机上打开 `SCANNER` 页面，连接设备，并对两个特征进行读写。

## 4. 低功耗蓝牙客户端

1. 在手机上打开 nRF Connect 的 `ADVERTISER` 页面，配置包含 `FFF1`（通知）和 `FFF2`（写入）特征的 GATT 服务端，然后开始广播。
2. 在开发板上启动 `bluetoothctl` 并连接手机：

```text
scan le
scan off
devices
connect <device-address>
menu gatt
list-attributes
```

3. 接收数据：启用通知，然后从手机发送数据：

```text
select-attribute 0000fff1-0000-1000-8000-00805f9b34fb
notify on
```

4. 发送数据：写入一个值，并在手机上查看：

```text
select-attribute 0000fff2-0000-1000-8000-00805f9b34fb
write 0x01
```

## 5. 蓝牙音频（SRG093X 外接模组）

A2DP 音频需要经典蓝牙，因此 SRG093XW 不支持。

1. 启动音频服务：

```bash
systemctl --user start pipewire wireplumber
```

2. 在 `bluetoothctl` 中搜索并连接手机、耳机或音箱：

```text
scan on
scan off
devices
pair <device-address>
connect <device-address>
```

3. 列出音频设备并设置默认输出。请将 `<id>` 替换为 `Sinks` 部分显示的编号：

```bash
wpctl status
wpctl set-default <id>
```

| 测试 | 默认输出 | 操作 |
|---|---|---|
| 手机到开发板（Sink） | 开发板声卡 | 在手机上播放音乐，在开发板端收听 |
| 开发板到耳机或音箱（Source） | 蓝牙耳机或音箱 | 在开发板上执行 `pw-play <file>.wav` 播放音频 |

## 6. 常见问题

| 现象 | 检查项 |
|---|---|
| 找不到 `hci0` | 软件包、`dmesg` 信息，以及外接模组时的四个跳线 |
| 扫描不到设备 | 天线连接，以及对端设备是否正在广播或可被发现 |
| 音频设备已连接但没有声音 | `wpctl status` 中的默认输出，以及两端设备的音量 |

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux 蓝牙用户指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E8%93%9D%E7%89%99%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

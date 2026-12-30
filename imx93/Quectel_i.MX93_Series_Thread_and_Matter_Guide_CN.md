# Quectel SRG093X 和 SRG093XW Thread 与 Matter 指南

本文介绍如何在两块开发板之间建立 Thread 网络，以及如何通过以太网、Thread 和 Wi-Fi 运行 Matter 灯控示例。示例使用两块 SRG093XW 开发板。

> **获取方式：** 公开源码不包含 Wi-Fi/BT、HaLow 和蜂窝等功能。如需获取本文所需的软件，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

## 1. 概述

- **Thread** 是基于 IEEE 802.15.4 的 IPv6 网状网络，属于网络层。
- **Matter** 是基于 IPv6 的应用层协议，可运行在以太网、Wi-Fi 或 Thread 之上。新设备加入 Wi-Fi 或 Thread 网络时，使用低功耗蓝牙进行配网。

SRG093XW 内置 IEEE 802.15.4 射频。SRG093X 需要在 M.2 接口外接支持 Thread 的模组，例如 FGA66X。

## 2. 启动 OpenThread

在两块开发板上分别执行以下命令。Thread 使用的 Wi-Fi/802.15.4 固件（`sduartspi`）与 Wi-Fi 指南中的固件（`sduart`）不同。如果已使用另一固件加载驱动，请先重启开发板。

```bash
insmod /usr/lib/modules/nxp/mlan.ko
insmod /usr/lib/modules/nxp/sdw610.ko fw_name=nxp/sduartspi_iw610.bin.se \
    cfg80211_wext=0xf auto_ds=2 ps_mode=2 \
    txpwrlimit_cfg=nxp/rgpower_US.bin host_mlme=1
```

请选择与所在国家或地区对应的射频功率文件，然后启动 OpenThread 守护进程。

SRG093XW：

```bash
ot-daemon -v 'spinel+spi:///dev/spidev0.0?gpio-reset-device=/dev/gpiochip0&gpio-int-device=/dev/gpiochip0&gpio-int-line=12&gpio-reset-line=13&spi-mode=0&spi-speed=1000000&spi-reset-delay=0' &
```

SRG093X 外接模组：

```bash
ot-daemon -v 'spinel+spi:///dev/spidev0.0?gpio-reset-device=/dev/gpiochip0&gpio-int-device=/dev/gpiochip4&gpio-int-line=10&gpio-reset-line=13&spi-mode=0&spi-speed=1000000&spi-reset-delay=0' &
```

两者的区别仅在于中断 GPIO。如果守护进程无法启动，请使用 `gpiodetect` 检查 GPIO 芯片编号。

## 3. 建立 Thread 网络

### 3.1 开发板 A：Leader

`factoryreset` 会删除已有的 Thread 配置，`dataset init new` 会创建一个使用随机密钥的新网络。

```bash
ot-ctl thread stop
ot-ctl ifconfig down
ot-ctl factoryreset
ot-ctl dataset init new
ot-ctl dataset channel 15
ot-ctl dataset networkname ThreadTest
ot-ctl dataset commit active
ot-ctl ifconfig up
ot-ctl thread start
ot-ctl state
```

稍等片刻后，状态应为 `leader`。导出 dataset，其中包含网络参数和网络密钥：

```bash
ot-ctl dataset active -x
```

> **注意：** 任何人获得该 dataset 后都可以加入网络，请勿公开。

### 3.2 开发板 B：Child

将 `<dataset>` 替换为开发板 A 导出的十六进制值：

```bash
ot-ctl thread stop
ot-ctl ifconfig down
ot-ctl factoryreset
ot-ctl dataset set active <dataset>
ot-ctl mode rn
ot-ctl ifconfig up
ot-ctl thread start
ot-ctl state
```

状态应为 `child`。模式 `rn` 将开发板设为接收机常开的最小功能 Thread 设备（MTD），因此会保持为 child。不执行该命令时，开发板可能成为 router。

### 3.3 检查连接

在两块开发板上分别获取 Mesh-Local 地址：

```bash
ot-ctl ipaddr mleid
```

在开发板 A 上 ping 开发板 B：

```bash
ot-ctl ping <address-of-board-B>
```

测量吞吐量时，请使用 `iperf` 而不是 `iperf3`。在开发板 A 上执行：

```bash
iperf -s -u -V -i 1 -w 400k -p 5005 -B <address-of-board-A>
```

在开发板 B 上执行：

```bash
iperf -c <address-of-board-A> -B <address-of-board-B> -u -V -b 250k -l 500 -i 1 -t 20 -p 5005
```

## 4. Thread 发射功率

| 命令 | 功能 |
|---|---|
| `ot-ctl txpwrlimit` | 查看功率上限和信道 26 钳位状态 |
| `ot-ctl txpwrlimit 20 enableRFCH26Clamp` | 将上限设为 10 dBm，并将信道 26 固定为 0 dBm |
| `ot-ctl txpower` | 查看当前发射功率 |
| `ot-ctl txpower 8` | 将发射功率设为 8 dBm |

- `txpwrlimit` 的单位为 0.5 dBm，`20` 表示 10 dBm。取值范围为 1 ~ 44，`0` 表示不限制。
- `txpower` 的单位为 1 dBm。

> **重要：** 面向欧盟市场或需要通过 CE RED 认证的产品，必须启用信道 26 钳位并始终保持启用。其他地区应根据当地射频法规设置功率上限。

## 5. Matter

Matter 示例在开发板 A 上使用 `chip-lighting-app` 模拟灯，在开发板 B 上使用 `chip-tool` 作为控制器。配对密码 `20202021` 和鉴别码 `3840` 为公开的测试值，请勿用于产品。

### 5.1 通过以太网

将两块开发板连接到同一局域网。在开发板 A 上启动灯应用：

```bash
chip-lighting-app
```

在开发板 B 上，将灯配对为节点 1，打开灯并读取状态。配对码可在开发板 A 的日志中查看（manual pairing code）：

```bash
chip-tool pairing code 1 34970112332
chip-tool onoff on 1 1
chip-tool onoff read on-off 1 1
```

日志中显示该节点 `success` 时，表示配对完成。命令末尾依次为节点 ID 和端点 ID，本例中均为 1。

### 5.2 通过 Thread

1. 按照第 3 节在两块开发板上建立 Thread 网络。
2. 在两块开发板上启动蓝牙：

```bash
modprobe btnxpuart
hciconfig hci0 up
```

3. 在开发板 A 上启用低功耗蓝牙隐私功能，并启动灯应用：

```bash
systemctl stop bluetooth
btmgmt -i hci0 power off
btmgmt -i hci0 le on
btmgmt -i hci0 privacy on
btmgmt -i hci0 power on
systemctl start bluetooth
chip-lighting-app --thread
```

4. 在开发板 B 上配对，将 `<dataset>` 替换为第 3.1 节导出的值：

```bash
chip-tool pairing ble-thread 1 hex:<dataset> 20202021 3840
chip-tool onoff on 1 1
chip-tool onoff read on-off 1 1
```

### 5.3 通过 Wi-Fi

1. 准备一个两块开发板都能连接的 2.4 GHz 热点，例如路由器，并将开发板 B 连接到该热点。
2. 在两块开发板上，按照 [Wi-Fi 指南](Quectel_i.MX93_Series_WiFi_Guide_CN.md#2-加载驱动)加载 Wi-Fi 驱动，并按照第 5.2 节启动蓝牙。
3. 在开发板 A 上，按照第 5.2 节启用低功耗蓝牙隐私功能，然后启动灯应用：

```bash
ip link set mlan0 up
chip-lighting-app --wifi
```

4. 在开发板 B 上，使用热点的名称和密码进行配对：

```bash
chip-tool pairing ble-wifi 1 <network-name> <password> 20202021 3840
chip-tool onoff on 1 1
chip-tool onoff read on-off 1 1
```

### 5.4 重新配对

示例的数据保存在 `/tmp` 中。如需从头配对，请在开发板 B 上执行 `chip-tool pairing unpair 1` 移除节点，然后停止开发板 A 上的 `chip-lighting-app` 并删除其保存的数据：

```bash
rm -f /tmp/chip_kvs /tmp/chip_*.ini
```

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux Thread 用户指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_Thread_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]
- [Linux Matter 用户指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X-W%26SRG093X-W_Linux_Matter_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

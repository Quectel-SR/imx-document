# Quectel SRG093X 和 SRG093XW Wi-Fi 指南

本文介绍如何测试 SRG093XW 内置 Wi-Fi 的 STA 模式和 AP 模式。

> **获取方式：** 公开源码不包含 Wi-Fi/BT、HaLow 和蜂窝等功能。如需获取本文所需的软件，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

## 1. 准备工作

使用 Wi-Fi 前，请先将天线连接到 TE-A 板。检查 Wi-Fi 设备是否已被识别：

```bash
cat /sys/bus/sdio/devices/mmc2\:0001\:1/uevent
```

输出中应包含 `SDIO_ID=0471:0215`。

## 2. 加载驱动

根据设备使用的国家或地区选择射频功率文件：

| 文件 | 地区 |
|---|---|
| `nxp/rgpower_US.bin` | 美国 |
| `nxp/rgpower_EU.bin` | 欧洲 |

以下示例适用于美国：

```bash
insmod /usr/lib/modules/nxp/mlan.ko
insmod /usr/lib/modules/nxp/sdw610.ko fw_name=nxp/sduart_iw610.bin.se \
    cfg80211_wext=0xf auto_ds=2 ps_mode=2 \
    txpwrlimit_cfg=nxp/rgpower_US.bin host_mlme=1
```

`dmesg` 中应显示 `wlan: Driver loaded successfully`。驱动会创建以下网络接口：

| 接口 | 用途 |
|---|---|
| `mlan0` | STA |
| `uap0` | AP |
| `wfd0` | Wi-Fi Direct |

将监管域设置为相同的国家或地区，然后检查：

```bash
iw reg set US
iw reg get
```

> **注意：** 射频功率文件和监管域必须与设备使用的国家或地区一致。

## 3. STA 模式

创建 `/etc/wifi/wpa_supplicant.conf`，并将占位符替换为实际的网络名称和密码：

```text
ctrl_interface=/var/run/wpa_supplicant
update_config=1
network={
    ssid="<network-name>"
    key_mgmt=WPA-PSK
    psk="<password>"
}
```

连接开放网络时，请将 `key_mgmt` 和 `psk` 两行替换为 `key_mgmt=NONE`。

连接网络并获取 IP 地址：

```bash
killall wpa_supplicant udhcpc
wpa_supplicant -B -D nl80211 -i mlan0 -c /etc/wifi/wpa_supplicant.conf
udhcpc -i mlan0
ip addr show mlan0
```

`killall` 用于结束之前的进程，可以忽略 `no process found` 提示。然后使用 `ping` 访问路由器地址，检查网络连接。

## 4. AP 模式

### 4.1 配置 hostapd

创建 `/etc/hostapd.conf`。模组支持 20 MHz 信道带宽。

以下示例在信道 6 上创建 2.4 GHz 热点：

```text
interface=uap0
driver=nl80211
ctrl_interface=/var/run/hostapd
ssid=<network-name>
country_code=US
hw_mode=g
channel=6
ieee80211n=1
ht_capab=[SHORT-GI-20]
ieee80211ax=1
auth_algs=1
wpa=2
wpa_key_mgmt=WPA-PSK SAE
wpa_passphrase=<password>
rsn_pairwise=CCMP
ieee80211w=1
sae_pwe=2
```

以上安全配置同时允许 WPA2 和 WPA3 客户端连接。密码长度为 8 ~ 63 个字符。

创建 5 GHz 热点时，请修改或添加以下内容：

```text
hw_mode=a
channel=36
ieee80211ac=1
vht_oper_chwidth=0
```

可用信道取决于国家或地区。`country_code` 应与第 2 节的设置一致。

### 4.2 启动 AP

创建 `/etc/dnsmasq.conf`，用于为客户端分配 IP 地址：

```text
interface=uap0
bind-interfaces
port=0
dhcp-range=192.168.11.2,192.168.11.20
```

然后启动 AP 和 DHCP 服务：

```bash
hostapd -B /etc/hostapd.conf
ip addr add 192.168.11.1/24 dev uap0
dnsmasq -C /etc/dnsmasq.conf
```

使用手机或 PC 连接该热点，并通过 `ping 192.168.11.1` 检查连接。此配置不提供互联网访问。

## 5. 常见问题

| 现象 | 检查项 |
|---|---|
| 找不到 SDIO 设备 | 模组型号（须为 SRG093XW）、软件包，以及 `dmesg` 中的 `mmc2` 信息 |
| 驱动无法加载 | `/lib/firmware/nxp` 中的固件和射频功率文件，以及驱动对应的内核版本 |
| hostapd 无法启动 | 接口名称、信道和 `country_code`，可执行 `hostapd -dd /etc/hostapd.conf` 查看详细信息 |
| 客户端已连接但没有 IP 地址 | `uap0` 的地址，以及 `dnsmasq` 是否正在运行 |
| 信号弱或吞吐量低 | 天线连接、信道干扰和距离 |

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux Wi-Fi 功能验证指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X-W%26SRG093X-W_Linux_Wi-Fi_%E5%8A%9F%E8%83%BD%E9%AA%8C%E8%AF%81%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

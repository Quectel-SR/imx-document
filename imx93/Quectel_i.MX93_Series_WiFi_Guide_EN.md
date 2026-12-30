# Quectel SRG093X and SRG093XW Wi-Fi Guide

This document describes how to test the internal Wi-Fi of SRG093XW in station (STA) mode and access point (AP) mode.

> **Availability:** Wi-Fi/BT, HaLow, and cellular support are not included in the public source tree. To obtain the software needed for this document, contact your Quectel FAE or email support@quectel.com.

## 1. Preparation

Connect the antennas to the TE-A board before you use Wi-Fi. Check that the Wi-Fi device is detected:

```bash
cat /sys/bus/sdio/devices/mmc2\:0001\:1/uevent
```

The output should contain `SDIO_ID=0471:0215`.

## 2. Load the Driver

Select the RF power file for the country or region where the device is used:

| File | Region |
|---|---|
| `nxp/rgpower_US.bin` | United States |
| `nxp/rgpower_EU.bin` | Europe |

The following example is for the United States:

```bash
insmod /usr/lib/modules/nxp/mlan.ko
insmod /usr/lib/modules/nxp/sdw610.ko fw_name=nxp/sduart_iw610.bin.se \
    cfg80211_wext=0xf auto_ds=2 ps_mode=2 \
    txpwrlimit_cfg=nxp/rgpower_US.bin host_mlme=1
```

`dmesg` should show `wlan: Driver loaded successfully`. The driver creates these interfaces:

| Interface | Use |
|---|---|
| `mlan0` | Station |
| `uap0` | Access point |
| `wfd0` | Wi-Fi Direct |

Set the regulatory domain to the same country, then check it:

```bash
iw reg set US
iw reg get
```

> **Note:** The RF power file and the regulatory domain must match the country or region where the device is used.

## 3. Station Mode

Create `/etc/wifi/wpa_supplicant.conf`, and replace the placeholders with your network name and password:

```text
ctrl_interface=/var/run/wpa_supplicant
update_config=1
network={
    ssid="<network-name>"
    key_mgmt=WPA-PSK
    psk="<password>"
}
```

For an open network, replace the `key_mgmt` and `psk` lines with `key_mgmt=NONE`.

Connect to the network and obtain an IP address:

```bash
killall wpa_supplicant udhcpc
wpa_supplicant -B -D nl80211 -i mlan0 -c /etc/wifi/wpa_supplicant.conf
udhcpc -i mlan0
ip addr show mlan0
```

The `killall` command stops earlier instances. The message `no process found` can be ignored. Then use `ping` with the address of the router to check the connection.

## 4. Access Point Mode

### 4.1 Configure hostapd

Create `/etc/hostapd.conf`. The module supports a channel bandwidth of 20 MHz.

This example creates a 2.4 GHz access point on channel 6:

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

The security settings allow both WPA2 and WPA3 clients. The password must have 8 to 63 characters.

For a 5 GHz access point, change or add these lines:

```text
hw_mode=a
channel=36
ieee80211ac=1
vht_oper_chwidth=0
```

The allowed channels depend on the country or region. Set `country_code` to the same country as in section 2.

### 4.2 Start the Access Point

Create `/etc/dnsmasq.conf` to assign IP addresses to the clients:

```text
interface=uap0
bind-interfaces
port=0
dhcp-range=192.168.11.2,192.168.11.20
```

Then start the access point and the DHCP server:

```bash
hostapd -B /etc/hostapd.conf
ip addr add 192.168.11.1/24 dev uap0
dnsmasq -C /etc/dnsmasq.conf
```

Connect a phone or PC to the access point, then use `ping 192.168.11.1` to check the connection. This configuration does not provide Internet access.

## 5. Troubleshooting

| Symptom | Check |
|---|---|
| SDIO device is not found | Module type (must be SRG093XW), software package, and `dmesg` messages for `mmc2` |
| Driver does not load | Firmware and RF power files in `/lib/firmware/nxp`, and the kernel version of the driver |
| hostapd does not start | Interface name, channel, and `country_code`. Run `hostapd -dd /etc/hostapd.conf` to view the details |
| Client connects but gets no IP address | Address of `uap0`, and whether `dnsmasq` is running |
| Low signal or throughput | Antenna connection, channel interference, and distance |

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Wi-Fi Function Verification Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X-W%26SRG093X-W_Linux_Wi-Fi_%E5%8A%9F%E8%83%BD%E9%AA%8C%E8%AF%81%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

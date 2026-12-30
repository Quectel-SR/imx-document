# Quectel SRG093X and SRG093XW Thread and Matter Guide

This document describes how to create a Thread network between two boards, and how to run a Matter lighting example over Ethernet, Thread, and Wi-Fi. The examples use two SRG093XW boards.

> **Availability:** Wi-Fi/BT, HaLow, and cellular support are not included in the public source tree. To obtain the software needed for this document, contact your Quectel FAE or email support@quectel.com.

## 1. Overview

- **Thread** is an IPv6 mesh network based on IEEE 802.15.4. It is a network layer.
- **Matter** is an application protocol based on IPv6. It runs over Ethernet, Wi-Fi, or Thread. Bluetooth LE is used to add a new device to a Wi-Fi or Thread network.

SRG093XW has an internal IEEE 802.15.4 radio. SRG093X needs an external module that supports Thread, such as FGA66X, in the M.2 slot.

## 2. Start OpenThread

Run these commands on both boards. Thread uses different Wi-Fi/802.15.4 firmware (`sduartspi`) from the Wi-Fi guide (`sduart`). If the driver is already loaded with the other firmware, restart the board first.

```bash
insmod /usr/lib/modules/nxp/mlan.ko
insmod /usr/lib/modules/nxp/sdw610.ko fw_name=nxp/sduartspi_iw610.bin.se \
    cfg80211_wext=0xf auto_ds=2 ps_mode=2 \
    txpwrlimit_cfg=nxp/rgpower_US.bin host_mlme=1
```

Select the RF power file for your country or region. Then start the OpenThread daemon.

SRG093XW:

```bash
ot-daemon -v 'spinel+spi:///dev/spidev0.0?gpio-reset-device=/dev/gpiochip0&gpio-int-device=/dev/gpiochip0&gpio-int-line=12&gpio-reset-line=13&spi-mode=0&spi-speed=1000000&spi-reset-delay=0' &
```

SRG093X with an external module:

```bash
ot-daemon -v 'spinel+spi:///dev/spidev0.0?gpio-reset-device=/dev/gpiochip0&gpio-int-device=/dev/gpiochip4&gpio-int-line=10&gpio-reset-line=13&spi-mode=0&spi-speed=1000000&spi-reset-delay=0' &
```

The only difference is the interrupt GPIO. Use `gpiodetect` to check the GPIO chip numbers if the daemon does not start.

## 3. Create a Thread Network

### 3.1 Board A: Leader

`factoryreset` deletes the existing Thread settings. `dataset init new` creates a new network with a random key.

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

After a short time, the state should be `leader`. Export the dataset, which contains the network settings and the network key:

```bash
ot-ctl dataset active -x
```

> **Note:** Anyone who has the dataset can join the network. Do not publish it.

### 3.2 Board B: Child

Replace `<dataset>` with the hexadecimal value exported from board A:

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

The state should be `child`. The mode `rn` makes the board a Minimal Thread Device with the receiver always on, so it stays a child. Without this command, the board may become a router.

### 3.3 Check the Connection

Get the mesh-local address on each board:

```bash
ot-ctl ipaddr mleid
```

On board A, ping board B:

```bash
ot-ctl ping <address-of-board-B>
```

To measure throughput, use `iperf`, not `iperf3`. On board A:

```bash
iperf -s -u -V -i 1 -w 400k -p 5005 -B <address-of-board-A>
```

On board B:

```bash
iperf -c <address-of-board-A> -B <address-of-board-B> -u -V -b 250k -l 500 -i 1 -t 20 -p 5005
```

## 4. Thread Transmit Power

| Command | Function |
|---|---|
| `ot-ctl txpwrlimit` | Shows the power limit and the channel 26 clamp state |
| `ot-ctl txpwrlimit 20 enableRFCH26Clamp` | Sets the limit to 10 dBm and fixes channel 26 at 0 dBm |
| `ot-ctl txpower` | Shows the current transmit power |
| `ot-ctl txpower 8` | Sets the transmit power to 8 dBm |

- The unit of `txpwrlimit` is 0.5 dBm. The value `20` means 10 dBm. The range is 1 to 44, and `0` means no limit.
- The unit of `txpower` is 1 dBm.

> **Important:** For products sold in the European Union or that need CE RED certification, the channel 26 clamp must be enabled and must stay enabled. For other regions, set the power limit according to the local RF regulations.

## 5. Matter

The Matter example uses `chip-lighting-app` on board A as the light, and `chip-tool` on board B as the controller. The setup passcode `20202021` and discriminator `3840` are public test values. Do not use them in products.

### 5.1 Over Ethernet

Connect both boards to the same local network. On board A, start the light:

```bash
chip-lighting-app
```

On board B, pair the light as node 1, turn it on, and read its state. The pairing code is shown in the log of board A as the manual pairing code:

```bash
chip-tool pairing code 1 34970112332
chip-tool onoff on 1 1
chip-tool onoff read on-off 1 1
```

Pairing is complete when the log shows `success` for the node. The commands end with the node ID and the endpoint ID, which are both 1 in this example.

### 5.2 Over Thread

1. Set up the Thread network on both boards as described in section 3.
2. Start Bluetooth on both boards:

```bash
modprobe btnxpuart
hciconfig hci0 up
```

3. On board A, enable Bluetooth LE privacy and start the light:

```bash
systemctl stop bluetooth
btmgmt -i hci0 power off
btmgmt -i hci0 le on
btmgmt -i hci0 privacy on
btmgmt -i hci0 power on
systemctl start bluetooth
chip-lighting-app --thread
```

4. On board B, pair the light. Replace `<dataset>` with the value exported in section 3.1:

```bash
chip-tool pairing ble-thread 1 hex:<dataset> 20202021 3840
chip-tool onoff on 1 1
chip-tool onoff read on-off 1 1
```

### 5.3 Over Wi-Fi

1. Prepare a 2.4 GHz access point that both boards can reach, such as a router. Connect board B to it.
2. On both boards, load the Wi-Fi driver as described in the [Wi-Fi Guide](Quectel_i.MX93_Series_WiFi_Guide_EN.md#2-load-the-driver), and start Bluetooth as described in section 5.2.
3. On board A, enable Bluetooth LE privacy as described in section 5.2, then start the light:

```bash
ip link set mlan0 up
chip-lighting-app --wifi
```

4. On board B, pair the light with the name and password of the access point:

```bash
chip-tool pairing ble-wifi 1 <network-name> <password> 20202021 3840
chip-tool onoff on 1 1
chip-tool onoff read on-off 1 1
```

### 5.4 Pair Again

The example stores its data in `/tmp`. To pair again from the beginning, run `chip-tool pairing unpair 1` on board B to remove the node. Then stop `chip-lighting-app` on board A and delete its stored data:

```bash
rm -f /tmp/chip_kvs /tmp/chip_*.ini
```

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Thread User Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_Thread_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]
- [Linux Matter User Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X-W%26SRG093X-W_Linux_Matter_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

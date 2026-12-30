# Quectel SRG093X and SRG093XW Bluetooth Guide

This document describes how to test Bluetooth on SRG093XW, and on SRG093X with an external Bluetooth module.

> **Availability:** Wi-Fi/BT, HaLow, and cellular support are not included in the public source tree. To obtain the software needed for this document, contact your Quectel FAE or email support@quectel.com.

## 1. Supported Functions

| Hardware | Bluetooth LE | Bluetooth Classic (BR/EDR), including A2DP audio |
|---|---|---|
| SRG093XW (internal) | Supported | Not supported |
| SRG093X with an FGS060N module in M.2 slot J1301 | Supported | Supported |

For SRG093X, fit jumpers on J1307, J1309, J1310, and J1311 of the EVB to connect the Bluetooth UART. Connect the antenna before testing.

## 2. Start Bluetooth

```bash
modprobe btnxpuart
hciconfig hci0 up
hciconfig -a
systemctl status bluetooth
```

`hci0` should be in the `UP RUNNING` state. If the Bluetooth service is not running, start it with `systemctl start bluetooth`.

## 3. Bluetooth LE Server

In this test, the board is the server and a phone with the nRF Connect app is the client. Start `bluetoothctl`, then enter:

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

Answer the prompts that appear, such as whether the service is primary and the initial value of each characteristic. On the phone, open the `SCANNER` page, connect to the device, and read and write the two characteristics.

## 4. Bluetooth LE Client

1. On the phone, open the `ADVERTISER` page in nRF Connect. Set up a GATT server with the characteristics `FFF1` (notify) and `FFF2` (write), then start advertising.
2. On the board, start `bluetoothctl` and connect to the phone:

```text
scan le
scan off
devices
connect <device-address>
menu gatt
list-attributes
```

3. To receive data, enable notifications and send data from the phone:

```text
select-attribute 0000fff1-0000-1000-8000-00805f9b34fb
notify on
```

4. To send data, write a value and check it on the phone:

```text
select-attribute 0000fff2-0000-1000-8000-00805f9b34fb
write 0x01
```

## 5. Bluetooth Audio (SRG093X with an External Module)

A2DP audio needs Bluetooth Classic, so it is not available on SRG093XW.

1. Start the audio services:

```bash
systemctl --user start pipewire wireplumber
```

2. In `bluetoothctl`, find and connect the phone, headset, or speaker:

```text
scan on
scan off
devices
pair <device-address>
connect <device-address>
```

3. List the audio devices and set the default output. Replace `<id>` with the ID shown in the `Sinks` section:

```bash
wpctl status
wpctl set-default <id>
```

| Test | Default output | Operation |
|---|---|---|
| Phone to board (sink) | Sound card of the board | Play music on the phone and listen on the board |
| Board to headset or speaker (source) | Bluetooth headset or speaker | Play audio on the board with `pw-play <file>.wav` |

## 6. Troubleshooting

| Symptom | Check |
|---|---|
| `hci0` is not found | Software package, `dmesg` messages, and the four jumpers when an external module is used |
| Device is not found in the scan | Antenna connection, and whether the other device is advertising or discoverable |
| Audio device connects but there is no sound | Default output in `wpctl status`, and the volume of both devices |

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Bluetooth User Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E8%93%9D%E7%89%99%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

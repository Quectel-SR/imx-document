# Quectel SRG093X and SRG093XW Cellular Guide

This document describes how to connect a Quectel cellular module to SRG093X and SRG093XW, set up a data connection, and test voice calls.

> **Availability:** Wi-Fi/BT, HaLow, and cellular support are not included in the public source tree. To obtain the software needed for this document, contact your Quectel FAE or email support@quectel.com.

## 1. Supported Modules

| Cellular module | Connection | Default network driver | Network interface |
|---|---|---|---|
| EG21-GL, EG25-GL (Mini PCIe) | J2201 | `qmi_wwan_q` or `qmi_wwan` | `wwan0` |
| EG916Q-GL (Mini PCIe) | J2201 | `cdc_ether` (ECM) | `usb0` or `usb1` |
| EG800AK-EU | On a UMTS&LTE EVB, connected to `USB_AP` | `cdc_ether` (ECM) | `usb0` or `usb1` |

## 2. Prepare the Hardware

1. Turn off the board. Install the cellular module, the antenna, and an activated SIM card in J1002.
2. Check the USB2 connection. By default, the EVB connects USB2 to the M.2 slot J1301, not to the Mini PCIe slot. To use the Mini PCIe slot, remove R1403 and R1404, and fit 0 Ω resistors at R1402, R1430, R1405, and R1409. If your kit already contains a cellular module, check whether this change has been made. Contact a Quectel FAE if you need help.
3. Connect the power supply and turn on the board.

## 3. Check the Drivers

```bash
lsusb
dmesg | grep -E 'option|qmi_wwan|cdc'
ls /dev/ttyUSB*
ip link
```

`lsusb` should list a device with the Quectel vendor ID `2c7c`. For EG21-GL and EG25-GL, the serial ports are usually:

| Port | Function |
|---|---|
| `/dev/ttyUSB0` | Diagnostics |
| `/dev/ttyUSB1` | GNSS |
| `/dev/ttyUSB2` | AT commands |
| `/dev/ttyUSB3` | Modem (PPP) |

The numbers change if other USB serial devices are connected.

## 4. Set Up a Data Connection

`quectel-CM` detects the module and its driver, sets up the connection, and obtains the IP address:

```bash
quectel-CM &
```

Keep `quectel-CM` running. The connection is closed when it exits. Check the connection with the interface name shown in the log:

```bash
ip addr show wwan0
ip route show
ping -I wwan0 -c 4 8.8.8.8
```

To close the connection, run `killall quectel-CM`.

### Common Options

| Option | Description |
|---|---|
| `-s <apn> [user password auth]` | APN and authentication. `auth`: 0 = none, 1 = PAP, 2 = CHAP |
| `-p <pin>` | PIN of the SIM card |
| `-4`, `-6` | IPv4 or IPv6. Use both options for dual stack. The default is IPv4 |
| `-i <interface>` | Network interface to use when several modules are connected |
| `-n <pdn>` | PDN number. The default is 1. Verizon networks require 3 |
| `-f <file>` | Saves the log to a file |
| `-v` | Shows the QMI and MBIM messages |
| `-b` | Bridge mode, QMI only |

For example, for a network that needs a specific APN:

```bash
quectel-CM -s <apn> &
```

## 5. AT Commands

Open `USB-Enhanced-SERIAL-C` on the PC with 115200 baud, or use the AT port in Linux. Do not use the AT port while another program, such as `quectel-CM` in ECM mode, is using it.

| Command | Function | Normal response |
|---|---|---|
| `AT+CPIN?` | SIM card state | `+CPIN: READY` |
| `AT+CSQ` | Signal strength | First value from 0 to 31. `99` means unknown |
| `AT+COPS?` | Current operator | Operator name or code |
| `AT+CREG?` | Network registration | `0,1` (home network) or `0,5` (roaming) |
| `AT+CEREG?` | LTE registration | `0,1` (home network) or `0,5` (roaming) |
| `AT+CGDCONT?` | APN settings | List of PDP contexts |
| `AT+QCFG="usbnet"` | USB network mode | `0`: QMI. `1`: ECM. `2`: MBIM. `3`: RNDIS |

The commands and values depend on the cellular module. Refer to the AT command manual of the module that you use.

## 6. Voice Calls

Voice is tested with SRG093X and EG25-GL. It is not supported with SRG093XW, because the SAI1 pins are used inside the module.

1. Set bit 1 of S1301 to ON to connect the PCM signals to the Mini PCIe slot.
2. Connect a headset to J1501.
3. Set the PCM interface of EG25-GL, then turn the board off and on again:

```text
AT+QDAI=1,1,0,2,0,1,1,1
```

4. In Linux, connect the PCM audio to the headset:

```bash
systemctl --user start pipewire wireplumber
pw-loopback --capture alsa_input.platform-sound-bt-sco.mono-fallback \
    --playback alsa_output.platform-sound-wm8962.stereo-fallback &
pw-loopback --capture alsa_input.platform-sound-wm8962.stereo-fallback \
    --playback alsa_output.platform-sound-bt-sco.mono-fallback &
```

5. Make a call from the AT port. Use `ATH` to end the call:

```text
ATD<phone-number>;
```

## 7. Driver Porting

For your own kernel, the required options are:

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

The serial driver in `drivers/usb/serial/` also needs these changes:

| File | Change | Reason |
|---|---|---|
| `option.c` | Add the USB ID of the module if it is missing | So that the driver recognizes the module |
| `option.c` | Exclude the network interfaces | So that the serial driver does not occupy the network interface |
| `option.c` | Add `reset_resume` | To restore the ports after USB suspend |
| `usb_wwan.c` | Set `URB_ZERO_PACKET` for output transfers | To complete transfers whose length is a multiple of the packet size |

If the Quectel driver `qmi_wwan_q` is used, it must be placed before `qmi_wwan` in `drivers/net/usb/Makefile`. Contact a Quectel FAE for the driver version that matches your cellular module and kernel.

## 8. Troubleshooting

| Symptom | Check |
|---|---|
| Module is not listed by `lsusb` | USB2 resistor changes, power supply, and module installation |
| No `/dev/ttyUSB*` device | Kernel options and the USB ID in `option.c` |
| `SIM_ABSENT` or SIM not ready | SIM card direction, activation, and PIN |
| Not registered on the network | Antenna, signal strength, supported bands, and operator restrictions |
| Connected, but no Internet access | Only one default route exists and it uses the cellular interface |
| IP address works, but domain names do not | DNS servers in `/etc/resolv.conf` |
| `udhcpc` obtains an address, but the interface has none | The `default.script` file of `udhcpc` exists and is executable |

When reporting a problem, provide the `quectel-CM -v` log and the results of `AT+CPIN?`, `AT+CSQ`, `AT+COPS?`, and `AT+CEREG?`. Remove phone numbers and SIM card numbers first.

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Cellular Module Access Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E8%9C%82%E7%AA%9D%E6%A8%A1%E5%9D%97%E6%8E%A5%E5%85%A5_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC.pdf) [PDF]
- [QConnectManager Linux User Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/reference/Quectel_QConnectManager_Linux_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC_V1.0.pdf) [PDF]
- [UMTS/LTE/5G Linux USB Driver User Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/reference/Quectel_UMTS_LTE_5G_Linux_USB_Driver_%E7%94%A8%E6%88%B7%E6%8C%87%E5%AF%BC_V1.2.pdf) [PDF]
- [EC2x&EG2x&EG9x&EM05 AT Commands Manual (English)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/reference/Quectel_EC2x%26EG2x%26EG9x%26EM05_Series_AT_Commands_Manual_V2.2.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

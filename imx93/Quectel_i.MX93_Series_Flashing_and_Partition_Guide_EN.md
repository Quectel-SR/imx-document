# Quectel SRG093X and SRG093XW Flashing and Partition Guide

This document adds to the [Linux User Guide](Quectel_i.MX93_Series_User_Guide_EN.md). It covers flashing from Linux, booting from an SD card, build recovery, and partition sizes. For the standard build and Windows flashing steps, refer to the user guide.

The examples use SRG093X. For SRG093XW, replace `srg093x` with `srg093xw`.

## 1. Check the USB Connection

Set the TE-A DIP switch to `1000`, connect the `USB_AP` port to the PC, and turn on the board. Then run:

```bat
.\uuu.exe -lsusb
```

An `MX93` device should be listed. If nothing is listed, check the board power, the DIP switch, and the USB cable, then turn the board off and on again.

## 2. Flash from Linux

Windows is not required for flashing. Download UUU 1.5.233 for Linux from the [NXP mfgtools releases](https://github.com/nxp-imx/mfgtools/releases/tag/uuu_1.5.233), then run it in the firmware folder:

```bash
sudo uuu uuu.auto
```

## 3. Boot from an SD Card

1. Set the DIP switch to `1000` and insert an SD card into J1001.
2. In the firmware folder on the Windows PC, write the image to the SD card. **All data on the card is erased.**

```bat
.\uuu.exe -b sd_all imx-boot-imx93-srg093x-sd.bin-flash_singleboot qct-image-base-imx93-srg093x.rootfs.wic.zst
```

3. Turn off the board, set the DIP switch to `1100`, and turn the board on again.

| DIP switch | Mode |
|---|---|
| `1000` | USB download |
| `0100` | Boot from eMMC |
| `1100` | Boot from SD card |

## 4. Recover from an Interrupted Build

If a build times out or is interrupted, stop the remaining BitBake processes, clean the image, and build again. Run these commands in the working directory:

```bash
pkill -f bitbake
source setup-environment build_srg093x
bitbake -c clean qct-image-base
cd ..
sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
```

The first command stops all BitBake processes of the current user, including builds in other directories.

The `downloads` directory uses about 30 GB. You can keep a copy and link it into a new working directory to avoid downloading the source code again.

## 5. Image Layout

| Area | File system | Contents |
|---|---|---|
| Bootloader | None, fixed offset | U-Boot and other boot firmware. This area is not a partition |
| Partition 1, `boot` | FAT32 | Linux kernel, device trees, and Cortex-M33 demos |
| Partition 2, `root` | ext4 | Root file system |

In Linux, eMMC is `/dev/mmcblk0` and the SD card is `/dev/mmcblk1`. In U-Boot, they are `mmc 0` and `mmc 1`.

If you change partition sizes or start addresses, make sure that no partition overlaps the bootloader area.

## 6. Change the Root File System Size

Add one of these variables to `build_srg093x/conf/local.conf`:

| Variable | Meaning |
|---|---|
| `IMAGE_ROOTFS_SIZE` | Root file system size, in KB |
| `IMAGE_OVERHEAD_FACTOR` | Multiplier applied to the initial image size |
| `IMAGE_ROOTFS_EXTRA_SPACE` | Additional free space, in KB |

The following example adds 2 GB of free space:

```bitbake
IMAGE_ROOTFS_EXTRA_SPACE = "2097152"
```

See the [Yocto Project Reference Manual](https://docs.yoctoproject.org/5.0/ref-manual/variables.html) for details about these variables.

## 7. Change the Boot Partition Size

The boot partition is defined in the kickstart template `imx-imx-boot-bootpart.wks.in`. The `--size` parameter sets the size in MB. The default is 256 MB:

```text
part /boot --source bootimg-partition --ondisk mmcblk --fstype=vfat --label boot --active --align 8192 --size 256
```

Do not edit the template in `sources/meta-freescale`. Copy it to the `wic` directory of your own layer with a new name, change `--size`, and select it in `local.conf` or in your machine configuration:

```bitbake
WKS_FILE = "my-imx93-bootpart.wks.in"
```

Rebuild and flash the complete image after changing a partition size. Flashing erases the existing data.

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Build and Flashing Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_%E7%BC%96%E8%AF%91%26%E7%83%A7%E5%BD%95%E6%8C%87%E5%AF%BC.pdf) [PDF]
- [Linux Partition Adjustment Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E5%88%86%E5%8C%BA%E8%B0%83%E6%95%B4%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

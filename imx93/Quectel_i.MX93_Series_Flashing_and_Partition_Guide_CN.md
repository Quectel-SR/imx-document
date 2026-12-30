# Quectel SRG093X 和 SRG093XW 烧录与分区指南

本文是 [Linux 用户指南](Quectel_i.MX93_Series_User_Guide_CN.md)的补充，介绍 Linux 环境烧录、SD 卡启动、编译恢复和分区大小调整。标准编译步骤和 Windows 烧录步骤请参考用户指南。

示例以 SRG093X 为例。使用 SRG093XW 时，请将 `srg093x` 替换为 `srg093xw`。

## 1. 检查 USB 连接

将 TE-A 板的拨码开关设为 `1000`，用 USB 线连接 `USB_AP` 接口和 PC，然后给开发板上电并执行：

```bat
.\uuu.exe -lsusb
```

正常情况下会列出 `MX93` 设备。如果没有任何输出，请检查开发板供电、拨码开关和 USB 线，然后重新上电再试。

## 2. 在 Linux 中烧录

烧录并非必须使用 Windows。从 [NXP mfgtools 发布页](https://github.com/nxp-imx/mfgtools/releases/tag/uuu_1.5.233)下载 Linux 版 UUU 1.5.233，然后在固件目录中执行：

```bash
sudo uuu uuu.auto
```

## 3. 从 SD 卡启动

1. 将拨码开关设为 `1000`，并将 SD 卡插入 J1001。
2. 在 Windows PC 的固件目录中，将镜像写入 SD 卡。**卡上的所有数据都会被清除。**

```bat
.\uuu.exe -b sd_all imx-boot-imx93-srg093x-sd.bin-flash_singleboot qct-image-base-imx93-srg093x.rootfs.wic.zst
```

3. 关闭开发板电源，将拨码开关设为 `1100`，然后重新上电。

| 拨码开关 | 模式 |
|---|---|
| `1000` | USB 下载 |
| `0100` | 从 eMMC 启动 |
| `1100` | 从 SD 卡启动 |

## 4. 编译中断后的恢复

编译超时或中断时，先结束残留的 BitBake 进程，清理镜像后重新编译。请在工作目录中执行：

```bash
pkill -f bitbake
source setup-environment build_srg093x
bitbake -c clean qct-image-base
cd ..
sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
```

第一条命令会结束当前用户的所有 BitBake 进程，包括其他目录中正在进行的编译。

`downloads` 目录约占用 30 GB。可以保留一份副本，并链接到新的工作目录，以避免重复下载源码。

## 5. 镜像布局

| 区域 | 文件系统 | 内容 |
|---|---|---|
| 引导程序 | 无，固定偏移地址 | U-Boot 及其他启动固件。该区域不是独立分区 |
| 分区 1，`boot` | FAT32 | Linux 内核、设备树和 Cortex-M33 示例程序 |
| 分区 2，`root` | ext4 | 根文件系统 |

在 Linux 中，eMMC 为 `/dev/mmcblk0`，SD 卡为 `/dev/mmcblk1`；在 U-Boot 中，分别为 `mmc 0` 和 `mmc 1`。

修改分区大小或起始地址时，请确保分区不与引导程序区域重叠。

## 6. 调整根文件系统大小

在 `build_srg093x/conf/local.conf` 中添加以下变量之一：

| 变量 | 含义 |
|---|---|
| `IMAGE_ROOTFS_SIZE` | 根文件系统大小，单位 KB |
| `IMAGE_OVERHEAD_FACTOR` | 应用于初始镜像大小的倍率系数 |
| `IMAGE_ROOTFS_EXTRA_SPACE` | 额外增加的空闲空间，单位 KB |

以下示例增加 2 GB 空闲空间：

```bitbake
IMAGE_ROOTFS_EXTRA_SPACE = "2097152"
```

这些变量的详细说明请参考 [Yocto Project 参考手册](https://docs.yoctoproject.org/5.0/ref-manual/variables.html)。

## 7. 调整 Boot 分区大小

Boot 分区由 kickstart 模板 `imx-imx-boot-bootpart.wks.in` 定义，`--size` 参数设置分区大小，单位为 MB，默认为 256 MB：

```text
part /boot --source bootimg-partition --ondisk mmcblk --fstype=vfat --label boot --active --align 8192 --size 256
```

请不要直接修改 `sources/meta-freescale` 中的模板。应将其复制到自有 layer 的 `wic` 目录并重新命名，修改 `--size` 后，在 `local.conf` 或 machine 配置中指定：

```bitbake
WKS_FILE = "my-imx93-bootpart.wks.in"
```

调整分区大小后，需重新编译并烧录完整镜像。烧录会清除原有数据。

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [编译与烧录指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_%E7%BC%96%E8%AF%91%26%E7%83%A7%E5%BD%95%E6%8C%87%E5%AF%BC.pdf) [PDF]
- [Linux 分区调整指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_%E5%88%86%E5%8C%BA%E8%B0%83%E6%95%B4%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

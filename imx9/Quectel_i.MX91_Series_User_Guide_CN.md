# Quectel SRG091X 和 SRG091XW Linux 用户指南

本指南适用于基于 NXP i.MX 91 芯片平台的 Quectel SRG091X 和 SRG091XW 模组，介绍如何配置主机环境和 `repo` 工具、下载源代码、使用 Yocto / BitBake 编译 Linux 镜像，以及将镜像烧录到开发板。

本指南中的照片和截图以 SRG091X 开发板为例。SRG091XW 开发板的接口布局和拨码开关位置可能不同。

**正面视图**

<img width="597" height="448" alt="开发板正" src="https://github.com/user-attachments/assets/5959714b-f2cb-483e-9547-acc284913767" />

**背面视图**

<img width="597" height="448" alt="开发板反" src="https://github.com/user-attachments/assets/d5566ab4-7388-4e7a-a5f7-543e3a284d6e" />

有关购买信息，请联系 Quectel 销售人员或现场应用工程师（Field Application Engineer，FAE）。

---

## 1. 编译环境与依赖项

### 1.1 主机系统要求

- **操作系统：** 需要使用 64 位 Linux 发行版，建议使用 Ubuntu 20.04 LTS 或 22.04 LTS。
- **磁盘空间：** 建议至少预留 150 GB 可用磁盘空间，用于存放源代码、编译产物和缓存。
- **用户账号：** 请使用普通用户账号。BitBake 不能以 `root` 用户运行。
- **烧录电脑：** 本指南中的烧录步骤使用 Windows 电脑。

### 1.2 必需的依赖项

安装编译工具、开发库和 Python 软件包：

```bash
sudo apt-get update
sudo apt-get install -y gawk wget git diffstat unzip texinfo gcc build-essential \
     chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils \
     iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev xterm \
     locales curl file zstd lz4 less poppler-utils
```

其中 `less` 和 `poppler-utils` 用于在配置编译环境时显示许可协议。

### 1.3 区域设置

编译系统需要 `en_US.UTF-8` 区域设置：

```bash
sudo locale-gen en_US.UTF-8
```

---

## 2. Repo 工具配置

### 2.1 安装 Repo 工具

**方式 A：下载脚本（推荐）**

```bash
mkdir -p ~/.bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
chmod a+x ~/.bin/repo
export PATH="${HOME}/.bin:${PATH}"
```

`export` 命令仅对当前终端有效。如需长期生效，请将其添加到 `~/.bashrc`。

**方式 B：如果所用发行版提供该软件包，可通过 apt 安装**

```bash
sudo apt-get install repo
```

### 2.2 检查版本

```bash
repo --version
```

`repo` 工具需要 Python 3。如果执行 `repo init` 时出现 `SyntaxError: invalid syntax`，通常表示脚本正在使用 Python 2 运行。请将 `repo` 脚本的第一行修改为 `#!/usr/bin/env python3`。

### 2.3 Git 配置

请配置 Git 用户信息，避免同步过程中出现“Committer identity unknown”错误：

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## 3. 编译

### 3.1 下载源代码

创建工作目录，然后初始化代码仓库并同步源代码：

```bash
mkdir -p ~/quectel-imx91
cd ~/quectel-imx91
repo init -u https://github.com/Quectel-SR/quectel-manifest \
          -b imx-linux-scarthgap \
          -m qct-imx91-6.6.52-2.2.1.xml
repo sync -j4
```

请在该工作目录下执行后续编译命令。SRG091X 和 SRG091XW 使用同一套源代码，但编译参数不同：

| 模组 | `build.sh` 参数 | `MACHINE` | 编译目录 |
|---|---|---|---|
| SRG091X | `srg091x` | `imx91-srg091x` | `build_srg091x` |
| SRG091XW | `srg091xw` | `imx91-srg091xw` | `build_srg091xw` |

### 3.2 接受许可协议

首次编译时，终端会依次显示相关组件的许可协议；使用 `build.sh` 时还包括 UUU 许可。请逐一阅读，按 `q` 关闭协议文本，再输入 `y` 接受。如果未接受任一许可，编译会停止。

### 3.3 自动编译（推荐）

脚本会配置编译环境、编译镜像，并打包烧录所需的文件。

SRG091X：

```bash
sources/meta-quectel-imx91/scripts/build.sh srg091x -j 8
```

SRG091XW：

```bash
sources/meta-quectel-imx91/scripts/build.sh srg091xw -j 8
```

`-j` 用于设置并行任务数。如果主机内存不足，请减小该值。

固件包生成在 `images/imx91-srg091x` 或 `images/imx91-srg091xw` 目录中，包含引导程序、系统镜像、`uuu.exe` 和 `uuu.auto`。

### 3.4 手动编译

如需自行执行 BitBake 命令（例如在开发过程中），可使用手动编译。以下以 SRG091X 为例；编译 SRG091XW 时，请使用[第 3.1 节](#31-下载源代码)表格中的对应值。

```bash
MACHINE=imx91-srg091x DISTRO=fsl-imx-xwayland \
     source sources/meta-quectel-imx91/scripts/qct-setup-release.sh -b build_srg091x
bitbake qct-image-base
```

如需单独重新编译 SWUpdate 镜像，请执行：

```bash
bitbake swupdate-image
```

如需在新终端中继续编译，请先执行以下命令，再使用 BitBake：

```bash
cd ~/quectel-imx91
source setup-environment build_srg091x
```

手动编译不会生成 `images` 目录、`uuu.exe` 和 `uuu.auto`。输出文件位于 `build_srg091x/tmp/deploy/images/imx91-srg091x`，烧录方法请参阅第 4.4 节的[方法 2](#方法-2指定文件烧录)。

### 3.5 下载失败时的处理

如果编译过程中无法下载所需文件，请联系 Quectel FAE 获取，并将文件放入工作目录下的 `downloads` 目录。

<br>

> 公开源码不包含 Wi-Fi/BT、HaLow 和蜂窝等功能。如需使用这些功能，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

---

## 4. 烧录

### 4.1 将固件复制到 Windows 电脑

- **自动编译：** 复制整个 `images/imx91-srg091x` 或 `images/imx91-srg091xw` 目录。
- **手动编译：** 将输出目录中的 `.bin-flash_singleboot` 和 `.wic.zst` 文件复制到一个新文件夹，并从 NXP GitHub 仓库下载 [uuu.exe 1.5.233](https://github.com/nxp-imx/mfgtools/releases/download/uuu_1.5.233/uuu.exe) 到同一文件夹。

自动编译生成的固件包示例如下。文件名因镜像和模组而异，按第 3 章编译的系统镜像文件名以 `qct-image-base` 开头。

<img width="741" height="189" alt="固件包" src="https://github.com/user-attachments/assets/48e4bd08-eb8b-45a9-946e-b43bd7be2892" />

### 4.2 设置下载模式

1. 关闭开发板电源。
2. 将 BOOT 拨码开关设置为 `1000`，使开发板进入下载模式。

<img width="539" height="610" alt="烧录站位" src="https://github.com/user-attachments/assets/bad5b249-0a7c-493d-97ed-ed4fe0c1f690" />

### 4.3 连接开发板

1. 将开发板的 USB 烧录接口连接到 Windows 电脑。串口用于访问控制台，不用于烧录。
2. 将 5 V 电源连接到电源接口，然后打开开发板电源。

下图中，电源接口位于右上方；左侧靠上的 USB 线连接串口，靠下的 USB 线连接烧录接口。

<img width="448" height="597" alt="接线示意图" src="https://github.com/user-attachments/assets/21c5b656-1b59-49d2-a556-3dca75390dce" />

### 4.4 烧录镜像

在 Windows 电脑的固件文件夹中打开命令提示符，然后选择以下任一方法。

#### 方法 1：使用 uuu.auto 烧录

此方法适用于自动编译生成的固件包：

```bat
.\uuu.exe uuu.auto
```

#### 方法 2：指定文件烧录

此方法适用于自动编译或手动编译生成的文件。烧录 SRG091XW 时，请将文件名中的 `srg091x` 替换为 `srg091xw`。

```bat
.\uuu.exe -b emmc_all imx-boot-imx91-srg091x-sd.bin-flash_singleboot qct-image-base-imx91-srg091x.rootfs.wic.zst
```

一块开发板烧录成功时，工具会显示 `Success 1`、`Failure 0` 和 `Done`。截图中的文件名仅为示例：

<img width="1103" height="184" alt="uuu烧录成功" src="https://github.com/user-attachments/assets/d163ee85-32c6-414f-9e05-5d41eb917f7e" />

### 4.5 启动开发板

1. 关闭开发板电源。
2. 将 BOOT 拨码开关设置为 `0100`，使开发板进入正常启动模式。

   <img width="610" height="539" alt="正常使用站位" src="https://github.com/user-attachments/assets/d0df5e0c-8d38-4614-ae19-5c5917045eaa" />

3. 将开发板的串口连接到 Windows 电脑。
4. 打开开发板电源，然后打开 Windows 设备管理器，找到 `USB-Enhanced-SERIAL-A CH9114`。如果未显示该设备，请安装 CH9114 驱动程序。

   <img width="336" height="89" alt="设备管理器串口示例" src="https://github.com/user-attachments/assets/acd34ab0-8411-481c-8139-00e9210dba39" />

5. 打开串口终端并选择对应的端口。本例中为 `COM26`，实际端口号可能不同。请使用以下参数：

   | 参数 | 值 |
   |---|---|
   | 波特率 | 115200 |
   | 数据位 | 8 |
   | 校验位 | 无 |
   | 停止位 | 1 |
   | 流控 | 无 |

6. 将开发板断电后重新上电，查看完整的启动日志。
7. 在登录提示符处输入 `root`，无需密码。出现 Linux Shell 提示符，表示开发板已可使用。

   <img width="932" height="162" alt="串口进入" src="https://github.com/user-attachments/assets/45e15468-7631-4b8c-ad1e-4098bff5be05" />

> **注意：** 该镜像已启用调试功能，并允许 `root` 用户无密码登录，仅供开发和评估使用，请勿用于量产。

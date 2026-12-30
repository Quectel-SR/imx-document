# Quectel SRG093X 和 SRG093XW Linux 用户指南

本指南适用于基于 NXP i.MX 93 芯片平台的 Quectel SRG093X 和 SRG093XW 模组，介绍如何配置主机环境和 `repo` 工具、下载源代码、使用 Yocto / BitBake 编译 Linux 镜像，以及将镜像烧录到开发板。

本指南中的照片和截图以 SRG093X 开发板为例。SRG093XW 开发板的接口布局和拨码开关位置可能不同。

**正面视图**

<img width="597" height="448" alt="SRG093X 开发板正面" src="https://github.com/user-attachments/assets/5bcd4934-588b-4007-aa96-35184913cb7d" />

**背面视图**

<img width="597" height="448" alt="SRG093X 开发板背面" src="https://github.com/user-attachments/assets/fa48e25d-1fac-4d5b-82ae-df7f77640c04" />

有关购买信息，请参阅 [QuecMall 产品页面 1](https://www.quecmall.com/goods-detail/2c90800ca29d804001a2a292553400af) 和 [QuecMall 产品页面 2](https://www.quecmall.com/goods-detail/2c90800ba29d806c01a2a2901e4a009e)。如果无法通过上述链接购买开发板，请联系 Quectel 销售人员或现场应用工程师（Field Application Engineer，FAE）。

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
mkdir -p ~/quectel-imx93
cd ~/quectel-imx93
repo init -u https://github.com/Quectel-SR/quectel-manifest \
     -b imx-linux-scarthgap -m qct-imx93-6.6.52-2.2.1.xml
repo sync -j4
```

请在该工作目录下执行后续编译命令。SRG093X 和 SRG093XW 使用同一套源代码，但编译参数不同：

| 模组 | `build.sh` 参数 | `MACHINE` | 编译目录 |
|---|---|---|---|
| SRG093X | `srg093x` | `imx93-srg093x` | `build_srg093x` |
| SRG093XW | `srg093xw` | `imx93-srg093xw` | `build_srg093xw` |

### 3.2 接受许可协议

首次编译时，终端会依次显示许可协议，包括 NXP BSP 和 onsemi AP1302 许可；使用 `build.sh` 时还包括 UUU 许可。请逐一阅读，按 `q` 关闭协议文本，再输入 `y` 接受。如果未接受任一许可，编译会停止。

### 3.3 自动编译（推荐）

脚本会配置编译环境、编译镜像，并打包烧录所需的文件。

SRG093X：

```bash
sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
```

SRG093XW：

```bash
sources/meta-quectel-imx93/scripts/build.sh srg093xw -j 8
```

`-j` 用于设置并行任务数。如果主机内存不足，请减小该值。

固件包生成在 `images/imx93-srg093x` 或 `images/imx93-srg093xw` 目录中，包含引导程序、系统镜像、`uuu.exe` 和 `uuu.auto`。

### 3.4 手动编译

如需自行执行 BitBake 命令（例如在开发过程中），可使用手动编译。以下以 SRG093X 为例；编译 SRG093XW 时，请使用[第 3.1 节](#31-下载源代码)表格中的对应值。

```bash
MACHINE=imx93-srg093x DISTRO=fsl-imx-xwayland \
     source sources/meta-quectel-imx93/scripts/qct-setup-release.sh -b build_srg093x
bitbake qct-image-base
```

如果使用 SWUpdate，还需编译 SWUpdate 镜像：

```bash
bitbake swupdate-image
```

如需在新终端中继续编译，请先执行以下命令，再使用 BitBake：

```bash
cd ~/quectel-imx93
source setup-environment build_srg093x
```

手动编译不会生成 `images` 目录、`uuu.exe` 和 `uuu.auto`。输出文件位于 `build_srg093x/tmp/deploy/images/imx93-srg093x`，烧录方法请参阅第 4.4 节的[方法 2](#方法-2指定文件烧录)。

### 3.5 下载失败时的处理

如果编译过程中无法下载所需文件，请联系 Quectel FAE 获取，并将文件放入工作目录下的 `downloads` 目录。

<br>

> 公开源码不包含 Wi-Fi/BT、HaLow 和蜂窝等功能。如需使用这些功能，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

---

## 4. 烧录

### 4.1 将固件复制到 Windows 电脑

- **自动编译：** 复制整个 `images/imx93-srg093x` 或 `images/imx93-srg093xw` 目录。
- **手动编译：** 将输出目录中的 `.bin-flash_singleboot` 和 `.wic.zst` 文件复制到一个新文件夹，并从 NXP GitHub 仓库下载 [uuu.exe 1.5.233](https://github.com/nxp-imx/mfgtools/releases/download/uuu_1.5.233/uuu.exe) 到同一文件夹。

自动编译生成的固件包示例如下。文件名因镜像和模组而异，按第 3 章编译的系统镜像文件名以 `qct-image-base` 开头。

<img width="741" height="189" alt="固件包示例" src="https://github.com/user-attachments/assets/c22ff435-4f54-4e19-9306-c7832ad19a45" />

### 4.2 设置下载模式

1. 关闭开发板电源。
2. 将 TE-A 拨码开关设置为 `1000`，使开发板进入下载模式。

<img width="610" height="539" alt="下载模式拨码设置" src="https://github.com/user-attachments/assets/baaa8cce-f53b-46cd-a556-4724d7a2c9b9" />

### 4.3 连接开发板

1. 将开发板的 USB 烧录接口连接到 Windows 电脑。串口用于访问控制台，不用于烧录。
2. 将 5 V 电源连接到电源接口，然后打开开发板电源。

下图中，电源接口位于右上方；左侧靠上的 USB 线连接串口，靠下的 USB 线连接烧录接口。

<img width="597" height="448" alt="烧录接线示意" src="https://github.com/user-attachments/assets/e8eba7e5-5265-4143-85ae-791db7ad721f" />

### 4.4 烧录镜像

在 Windows 电脑的固件文件夹中打开命令提示符，然后选择以下任一方法。

#### 方法 1：使用 uuu.auto 烧录

此方法适用于自动编译生成的固件包：

```bat
.\uuu.exe uuu.auto
```

#### 方法 2：指定文件烧录

此方法适用于自动编译或手动编译生成的文件。烧录 SRG093XW 时，请将文件名中的 `srg093x` 替换为 `srg093xw`。

```bat
.\uuu.exe -b emmc_all imx-boot-imx93-srg093x-sd.bin-flash_singleboot qct-image-base-imx93-srg093x.rootfs.wic.zst
```

一块开发板烧录成功时，工具会显示 `Success 1`、`Failure 0` 和 `Done`。截图中的文件名仅为示例：

<img width="1098" height="180" alt="烧录成功示例" src="https://github.com/user-attachments/assets/3173627b-e385-44da-9a8d-2b68050f8e50" />

### 4.5 启动开发板

1. 关闭开发板电源。
2. 将 TE-A 拨码开关设置为 `0100`，使开发板进入正常启动模式。

   <img width="610" height="539" alt="正常启动模式拨码设置" src="https://github.com/user-attachments/assets/bab2993e-8ee9-414d-98f2-f92caa4f0ecb" />

3. 将开发板的串口连接到 Windows 电脑。
4. 打开开发板电源，然后打开 Windows 设备管理器，找到 `USB-Enhanced-SERIAL-A CH9114`。如果未显示该设备，请安装 CH9114 驱动程序。

   <img width="336" height="89" alt="设备管理器中的 CH9114 串口" src="https://github.com/user-attachments/assets/b3334da4-ad52-4724-b8aa-c6b483c7920c" />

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

   <img width="1098" height="431" alt="通过串口登录" src="https://github.com/user-attachments/assets/b87f21bf-41af-4101-bdf1-eed9d7977af0" />

> **注意：** 该镜像已启用调试功能，并允许 `root` 用户无密码登录，仅供开发和评估使用，请勿用于量产。

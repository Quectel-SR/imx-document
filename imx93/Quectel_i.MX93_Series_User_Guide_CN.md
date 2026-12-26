# 用户指南

SRG093X 开发板的正面和背面视图如下所示。有关购买信息，请参阅 [QuecMall 产品页面 1](https://www.quecmall.com/goods-detail/2c90800ca29d804001a2a292553400af) 和 [QuecMall 产品页面 2](https://www.quecmall.com/goods-detail/2c90800ba29d806c01a2a2901e4a009e)。

如果无法通过上述链接购买评估板（Evaluation Board，EVB）或开发板，请直接联系 Quectel 销售人员或现场应用工程师（Field Application Engineer，FAE）。

**正面视图**

<img width="597" height="448" alt="开发板正" src="https://github.com/user-attachments/assets/5bcd4934-588b-4007-aa96-35184913cb7d" />


**背面视图**

<img width="597" height="448" alt="开发板反" src="https://github.com/user-attachments/assets/fa48e25d-1fac-4d5b-82ae-df7f77640c04" />


本文介绍使用 Yocto / BitBake 工作流程编译 Quectel i.MX 93（NXP i.MX 93）Linux 镜像前所需的主机环境、依赖项及 `repo` 工具配置，以及源代码获取、镜像编译和烧录的操作流程。

在下文的命令示例中，`#` 是提示符标记，不属于命令内容。在 Linux 终端或 Windows 命令提示符中执行命令时，请勿输入该标记。

---

## 1. 编译环境与依赖项

开始编译前，请确保主机已配置兼容的 Linux 环境。

### 1.1 主机系统要求
- **操作系统：** 需要使用 64 位 Linux 发行版。强烈建议使用 Ubuntu 20.04 或 22.04 的长期支持（Long-Term Support，LTS）版本。
- **磁盘空间：** 建议至少预留 150GB 可用磁盘空间，用于存放源代码、编译产物和缓存。

### 1.2 必需的依赖项
安装 Yocto Project / BitBake 环境所需的基础编译工具、开发库和 Python 依赖项：

```bash
# sudo apt-get update
# sudo apt-get install -y gawk wget git diffstat unzip texinfo gcc build-essential \
     chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils \
     iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev xterm \
     locales curl file zstd
```

### 1.3 环境配置
确保系统区域设置支持编译系统所需的 UTF-8（Unicode Transformation Format – 8-bit，8 位 Unicode 转换格式）编码：

```bash
# sudo locale-gen en_US.UTF-8
```

---

## 2. Repo 工具配置

初始化代码仓库前，请确保主机已正确安装并配置 `repo` 工具。

### 2.1 安装 Repo 工具
通过软件包管理器安装 `repo`，或直接下载脚本：

```bash
方式 A：通过 apt 安装（Ubuntu/Debian）
# sudo apt-get install repo

方式 B：手动安装
# mkdir -p ~/.bin
# curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
# chmod a+x ~/.bin/repo
# export PATH="${HOME}/.bin:${PATH}"
```

### 2.2 版本与 Python 兼容性
- **版本检查：** 保持 `repo` 为最新版本。执行 `# repo --version` 检查安装情况。
- **Python 环境：** 当前的 Yocto 编译环境需要使用 **Python 3**。如果在执行 `repo init` 时遇到 `SyntaxError: invalid syntax`，通常表示 `repo` 脚本正在使用不兼容的 Python 版本（例如 Python 2）。请确保系统默认的 `python` 指向 Python 3，或将 `repo` 脚本首行的解释器声明明确修改为 `#!/usr/bin/env python3`。

### 2.3 Git 配置
`repo` 工具依赖 Git。请配置 Git 用户信息，避免同步过程中出现“Committer identity unknown”错误：

```bash
# git config --global user.name "Your Name"
# git config --global user.email "you@example.com"
```

---

## 3. 编译

完成环境配置并安装所有依赖项后，先下载源代码，再使用自动编译脚本或手动编译命令编译镜像。

**注意：** 如果编译过程中无法下载所需文件，请联系 Quectel 的 FAE，获取 `downloads` 目录所需的文件。

### 3.1 下载源代码

执行以下命令，初始化代码仓库并同步源代码：

```bash
# repo init -u https://github.com/Quectel-SR/quectel-manifest \
     -b imx-linux-scarthgap -m qct-imx93-6.6.52-2.2.1.xml
# repo sync -j4
```

### 3.2 自动编译镜像


```bash
# sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
```

### 3.3 手动编译镜像


```bash
# MACHINE=imx93-srg093x DISTRO=fsl-imx-xwayland \
     source sources/meta-quectel-imx93/scripts/qct-setup-release.sh -b build_srg093x
# bitbake qct-image-base
```


## 4. 烧录

### 4.1 连接开发板

通过下图所示的通用串行总线（Universal Serial Bus，USB）烧录接口，将开发板连接到主机。
串口用于访问控制台，不用于烧录。
将 5 V 电源连接到开发板的电源接口。

<img width="597" height="448" alt="烧录线示意" src="https://github.com/user-attachments/assets/e8eba7e5-5265-4143-85ae-791db7ad721f" />


### 4.2 设置启动模式

将 TE-A 拨码开关设置为 `1000`，使开发板进入下载模式。
<img width="610" height="539" alt="下载模式拨码设置" src="https://github.com/user-attachments/assets/baaa8cce-f53b-46cd-a556-4724d7a2c9b9" />

### 4.3 烧录镜像

烧录前，请检查镜像目录中的固件包。固件包示例如下所示：
<img width="741" height="189" alt="烧录固件包" src="https://github.com/user-attachments/assets/c22ff435-4f54-4e19-9306-c7832ad19a45" />


在镜像目录中打开命令提示符，并执行以下命令：

```bat
# cd images/imx93-srg093x
# uuu.exe uuu.auto
```

也可以使用以下命令烧录开发板。请将引导程序和镜像文件名替换为镜像目录中的实际文件名：

```bat
# uuu.exe -b emmc_all imx-boot-imx93-srg093x-sd.bin-flash_singleboot qct-image-factory-imx93-srg093x.rootfs.wic.zst
```

一块开发板烧录成功时，工具会显示 `Success 1`、`Failure 0` 和 `Done`，如下图所示：
<img width="1098" height="180" alt="uuu烧录成功示例" src="https://github.com/user-attachments/assets/3173627b-e385-44da-9a8d-2b68050f8e50" />


烧录完成后，将 TE-A 拨码开关设置为 `0100`，使开发板进入正常启动模式。
<img width="610" height="539" alt="正常启动模式拨码设置" src="https://github.com/user-attachments/assets/bab2993e-8ee9-414d-98f2-f92caa4f0ecb" />

将开发板串口连接到主机，然后打开 Windows 设备管理器。找到 `USB-Enhanced-SERIAL-A CH9114`，如下图所示：
<img width="336" height="89" alt="设备管理器串口示例" src="https://github.com/user-attachments/assets/b3334da4-ad52-4724-b8aa-c6b483c7920c" />


打开串口终端并选择对应的端口（本例中为 `COM26`）。实际端口号可能因主机而异。按以下参数配置串口终端：

- **波特率：** 115200
- **数据位：** 8
- **停止位：** 1

对开发板断电后重新上电，使开发板从已烧录的镜像启动。
对于下图所示的示例镜像，请在登录提示符处输入 `root`。出现 Linux Shell 提示符，表示开发板已可通过命令行访问。
<img width="1098" height="431" alt="串口进入示例" src="https://github.com/user-attachments/assets/b87f21bf-41af-4101-bdf1-eed9d7977af0" />

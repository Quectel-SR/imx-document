# Quectel SRG093X 和 SRG093XW Secure Boot 指南

本文介绍如何为 SRG093X 和 SRG093XW 编译已签名的镜像，并通过 NXP AHAB（Advanced High Assurance Boot）启用 Secure Boot。

> **警告：** eFuse 烧写和 `ahab_close` 均不可撤销。SRK 哈希值错误、签名密钥丢失或镜像签名错误，都可能导致模组永久无法启动。请先在开发用模组上完整验证整个流程。

## 1. 工作原理

1. 在主机上使用私钥对启动镜像签名。
2. 对应的公钥以 SRK（Super Root Key）表的形式存放在已签名的镜像中。
3. SRK 表的哈希值烧写到处理器的 eFuse 中，作为信任根。
4. 上电时，EdgeLock Secure Enclave 将 SRK 表与 eFuse 中的值进行比对，并校验镜像签名。
5. 设备关闭（closed）后，只有使用匹配密钥签名的镜像才能启动。

PKI（公钥基础设施）包含一个 CA 证书和四个 SRK。SRG093X 系列不支持 SGK（Subordinate Group Key）。

## 2. 编译已签名的镜像

在工作目录中执行以下命令。SRG093XW 请使用 `srg093xw`。

```bash
sources/meta-quectel-imx93/scripts/build.sh srg093x -m secure -j 8
```

首次进行安全编译时，还会下载 NXP 安全 layer。`images/imx93-srg093x` 目录中会生成文件名以 `signed-` 开头的 引导程序、系统镜像、`uuu.exe` 和 `uuu.auto`。

### 签名密钥

编译脚本按以下顺序选择密钥：

| 优先级 | 密钥来源 |
|---|---|
| 1 | `CST_KEYS_DIR` 指定的目录 |
| 2 | 工作目录下 `cst` 目录中的已有密钥 |
| 3 | 自动生成的密钥，位于 `.cst-generated/imx93-srg093x` 或 `.cst-generated/imx93-srg093xw` |

使用自有的完整 PKI：

```bash
export CST_KEYS_DIR=/path/to/pki
sources/meta-quectel-imx93/scripts/build.sh srg093x -m secure -j 8
```

- 签名密钥及其口令应保存在源码目录之外，限制访问权限，并做好安全备份。
- 同一产品的所有设备应使用同一套固定的 PKI。量产时不要由不同的编译主机各自生成密钥。
- 设备烧写 eFuse 后，后续镜像必须使用匹配的 PKI 签名。

### 生成自有 PKI

使用 NXP CST（Code Signing Tool）脚本生成密钥和证书，要求 OpenSSL 3.0.0 或以上版本。执行前，请在 `keys/serial` 中设置证书的初始序列号（不超过 8 位），并在 `keys/key_pass.txt` 中设置自己的口令。口令需同时写入第一行和第二行，请勿使用示例口令。

编译脚本要求使用 ECC P-256、SHA-256，且 SRK 证书为 CA 类型的 PKI，其他类型的密钥不会被接受。以下命令生成符合要求、有效期为 10 年的 PKI。请先将 `sources/meta-quectel-imx93/scripts/assets/cst` 复制到源码目录之外，并在该副本中执行：

```bash
mkdir -p /path/to/pki/crts
cd /path/to/pki/keys
./ahab_pki_tree.sh -existing-ca n -kt ecc -kl p256 -da sha256 -duration 10 -srk-ca y
```

然后生成 SRK 表及其哈希值：

```bash
cd ../crts
../linux64/bin/srktool --ahab_ver 1 --digest sha256 --sign_digest sha256 \
    --table SRK_1_2_3_4_table.bin --efuses SRK_1_2_3_4_fuse.bin \
    --certs SRK1_sha256_secp256r1_v3_ca_crt.pem,SRK2_sha256_secp256r1_v3_ca_crt.pem,SRK3_sha256_secp256r1_v3_ca_crt.pem,SRK4_sha256_secp256r1_v3_ca_crt.pem
```

SRK 表和熔丝文件的名称请勿修改。

## 3. 烧录并测试已签名的镜像

按照 [Linux 用户指南](Quectel_i.MX93_Series_User_Guide_CN.md#4-烧录)烧录已签名的镜像。此时设备仍处于开放（open）状态，即使签名错误也能启动。

## 4. 烧写 SRK 哈希值

1. 在主机上，从签名所用的 PKI 中读取八个熔丝字。以下路径适用于自动生成的密钥：

```bash
od -t x4 .cst-generated/imx93-srg093x/crts/SRK_1_2_3_4_fuse.bin
```

2. 中断启动过程，进入 U-Boot 命令行。
3. 按照显示顺序将各字烧写到熔丝 bank 16。请将 `<word0>` ~ `<word7>` 替换为实际值，并在确认前逐一核对：

```text
fuse prog 16 0 0x<word0>
fuse prog 16 1 0x<word1>
fuse prog 16 2 0x<word2>
fuse prog 16 3 0x<word3>
fuse prog 16 4 0x<word4>
fuse prog 16 5 0x<word5>
fuse prog 16 6 0x<word6>
fuse prog 16 7 0x<word7>
```

> **警告：** 切勿照抄示例中的熔丝值，也不要使用其他 PKI 的熔丝值。

4. 重启模组，再次进入 U-Boot 并检查状态：

```text
ahab_status
```

输出中必须包含 `No Events Found!`。如果报告了任何事件，请勿继续下一步。

## 5. 关闭设备（可选）

仅当 SRK 哈希值已烧写、已签名的镜像能够启动，且 `ahab_status` 未报告任何事件时，才能继续。此步骤将生命周期从 OEM open 切换为 OEM closed，**不可撤销**：

```text
ahab_close
```

重启模组并再次执行 `ahab_status`。生命周期应显示为 `OEM Closed`，且输出中仍应包含 `No Events Found!`。

## 6. 更多资料

- [NXP AHAB 介绍](https://github.com/nxp-imx/uboot-imx/blob/lf-6.6.52-2.2.1/doc/imx/ahab/introduction_ahab.txt)
- [NXP i.MX 8ULP 与 i.MX 9x Secure Boot 指南](https://github.com/nxp-imx/uboot-imx/blob/lf-6.6.52-2.2.1/doc/imx/ahab/guides/mx8ulp_9x_secure_boot.txt)

## 参考资料

本文根据以下 Quectel 文档整理，命令和文件名已按 [Quectel-SR](https://github.com/Quectel-SR) 公开源码调整。

- [Linux Secure Boot 应用指导](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_Secure_Boot_%E5%BA%94%E7%94%A8%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

如需技术支持，请联系您的 Quectel FAE，或发送邮件至 support@quectel.com。

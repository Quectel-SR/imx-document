# Quectel SRG093X and SRG093XW Secure Boot Guide

This document describes how to build a signed image for SRG093X and SRG093XW and enable Secure Boot with NXP AHAB (Advanced High Assurance Boot).

> **Warning:** eFuse programming and `ahab_close` cannot be undone. A wrong SRK hash, lost signing keys, or an incorrectly signed image can make the module permanently unable to boot. Complete the whole procedure on a development module first.

## 1. How It Works

1. The boot images are signed on the host with a private key.
2. The matching public key is stored in the signed image as part of the Super Root Key (SRK) table.
3. The hash of the SRK table is programmed into the eFuses of the processor. This is the root of trust.
4. At power-on, the EdgeLock Secure Enclave compares the SRK table with the eFuse value and checks the signature of the image.
5. After the device is closed, only images signed with the matching key can boot.

The public key infrastructure (PKI) contains one CA certificate and four SRKs. Subordinate Group Keys (SGK) are not supported by the SRG093X series.

## 2. Build a Signed Image

Run the command in the working directory. For SRG093XW, use `srg093xw`.

```bash
sources/meta-quectel-imx93/scripts/build.sh srg093x -m secure -j 8
```

The first secure build also downloads the NXP security layer. The output in `images/imx93-srg093x` contains a bootloader file whose name starts with `signed-`, the system image, `uuu.exe`, and `uuu.auto`.

### Signing Keys

The build script selects the keys in this order:

| Priority | Key source |
|---|---|
| 1 | The directory set in `CST_KEYS_DIR` |
| 2 | Existing keys in the `cst` directory of the working directory |
| 3 | Automatically generated keys in `.cst-generated/imx93-srg093x` or `.cst-generated/imx93-srg093xw` |

To use your own complete PKI:

```bash
export CST_KEYS_DIR=/path/to/pki
sources/meta-quectel-imx93/scripts/build.sh srg093x -m secure -j 8
```

- Keep the signing keys and their password outside the source tree, restrict access to them, and keep a secure backup.
- Use one fixed PKI for all devices of a product. Do not let different build hosts generate their own keys for production.
- After a device has been fused, new images for that device must be signed with the matching PKI.

### Generate Your Own PKI

The NXP Code Signing Tool (CST) scripts generate the keys and certificates. OpenSSL 3.0.0 or later is required. Before running them, set the first certificate serial number in `keys/serial` (up to 8 digits) and your own password in `keys/key_pass.txt`. The password must be on both the first and second lines. Do not use a sample password.

The build script requires an ECC P-256 PKI with SHA-256 and SRK certificates of CA type. Other key types are rejected. The following commands create a matching PKI that is valid for 10 years. Run them in a copy of `sources/meta-quectel-imx93/scripts/assets/cst` outside the source tree:

```bash
mkdir -p /path/to/pki/crts
cd /path/to/pki/keys
./ahab_pki_tree.sh -existing-ca n -kt ecc -kl p256 -da sha256 -duration 10 -srk-ca y
```

Then generate the SRK table and its hash:

```bash
cd ../crts
../linux64/bin/srktool --ahab_ver 1 --digest sha256 --sign_digest sha256 \
    --table SRK_1_2_3_4_table.bin --efuses SRK_1_2_3_4_fuse.bin \
    --certs SRK1_sha256_secp256r1_v3_ca_crt.pem,SRK2_sha256_secp256r1_v3_ca_crt.pem,SRK3_sha256_secp256r1_v3_ca_crt.pem,SRK4_sha256_secp256r1_v3_ca_crt.pem
```

Do not change the names of the SRK table and fuse files.

## 3. Flash and Test the Signed Image

Flash the signed image as described in the [Linux User Guide](Quectel_i.MX93_Series_User_Guide_EN.md#4-flashing). At this stage the device is still open, and it can boot even if the signature is wrong.

## 4. Program the SRK Hash

1. On the host, read the eight fuse words from the PKI that signed the image. The path below is for automatically generated keys:

```bash
od -t x4 .cst-generated/imx93-srg093x/crts/SRK_1_2_3_4_fuse.bin
```

2. Stop the boot process and enter the U-Boot command line.
3. Program the words into fuse bank 16, in the order in which they are displayed. Replace `<word0>` to `<word7>` with your own values, and check each value before you confirm it:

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

> **Warning:** Never copy fuse values from an example or from another PKI.

4. Restart the module, enter U-Boot again, and check the status:

```text
ahab_status
```

The result must include `No Events Found!`. If any event is reported, do not continue with the next step.

## 5. Close the Device (Optional)

Continue only if the SRK hash is programmed, the signed image boots, and `ahab_status` reports no events. This step changes the lifecycle from OEM open to OEM closed and **cannot be undone**:

```text
ahab_close
```

Restart the module and run `ahab_status` again. The lifecycle should be `OEM Closed`, and the result should still include `No Events Found!`.

## 6. More Information

- [NXP AHAB introduction](https://github.com/nxp-imx/uboot-imx/blob/lf-6.6.52-2.2.1/doc/imx/ahab/introduction_ahab.txt)
- [NXP Secure Boot guide for i.MX 8ULP and i.MX 9x](https://github.com/nxp-imx/uboot-imx/blob/lf-6.6.52-2.2.1/doc/imx/ahab/guides/mx8ulp_9x_secure_boot.txt)

## Reference

This document is based on the following Quectel documents. The commands and file names have been adapted to the public [Quectel-SR](https://github.com/Quectel-SR) source code.

- [Linux Secure Boot Application Guide (Chinese)](https://github.com/quectel-developer/SRG093XW-EVK-DOCS/blob/main/files/Quectel_SRG091X%26SRG093X%E7%B3%BB%E5%88%97_Linux_Secure_Boot_%E5%BA%94%E7%94%A8%E6%8C%87%E5%AF%BC.pdf) [PDF]

---

For technical support, contact your Quectel FAE or email support@quectel.com.

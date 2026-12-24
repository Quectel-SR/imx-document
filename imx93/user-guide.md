## Build

```
# repo init -u https://github.com/Quectel-SR/quectel-manifest \
     -b imx-linux-scarthgap -m qct-imx93-6.6.52-2.2.1.xml
# repo sync -j4
# sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
# ./build.sh srg093xw -j 8
```

Manual image build:

```
# MACHINE=imx93-srg093x DISTRO=fsl-imx-xwayland \
    source sources/meta-quectel-imx93/scripts/qct-setup-release.sh -b build_srg093x
# bitbake qct-image-base
```

## Flashing

Connect the board to the host PC via USB. 
Set the TE-A DIP switch to `1000` to enter download mode.

In the image directory, open a command prompt and run:

```bat
# cd images/imx93-srg093x
# uuu.exe uuu.auto
```

After flashing is complete, set the TE-A DIP switch to `0100` to enter normal boot mode.

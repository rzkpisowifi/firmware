# RZK Piso Wifi OpenWrt firmware

Choose the image for your exact device model and hardware revision. GitHub Releases hold the images and checksum files. This repository holds the flashing guides.

## Main supported devices

<!-- devices -->
| Device | OpenWrt target | Stable | Beta |
| --- | --- | --- | --- |
| [Ruijie RG-EW1200G Pro v1.1](devices/main/ruijie_rg-ew1200g-pro-v1.1/) | `ramips/mt7621` | — | [Sysupgrade](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/rzk-ew1200g-pro-1.2.17-beta.bin) · [Initramfs](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/rzk-ew1200g-pro-1.2.17-beta-initramfs-kernel.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/sha256sums) |

1033 more devices are experimental; see [DEVICES.md](DEVICES.md).
<!-- /devices -->

## Channels

- **Stable:** Recommended for normal use.
- **Beta:** For testing. Experimental images are in prereleases. Check the version in the device guide before you download.

## Verify and flash a sysupgrade image

Open the guide in [DEVICES.md](DEVICES.md) before flashing. A sysupgrade image is for compatible devices already running OpenWrt. It is not a factory image.

1. Download the image and its linked `sha256sums` from the same release. Put only that image and the checksum file in a directory. Keep the original filenames.
2. In that directory, run:

   ```sh
   sha256sum -c --ignore-missing sha256sums
   ```

   Continue only if your image reports `OK`.
3. Follow the guide for your model. For a sysupgrade, back up your configuration and stop if the compatibility check rejects the image. Do not force the upgrade. See the [OpenWrt upgrade guide](https://openwrt.org/docs/guide-user/installation/generic.sysupgrade) for LuCI and command-line options.

# RZK Piso WiFi OpenWrt firmware

Choose the folder for the exact device model and hardware revision. Each channel folder contains a firmware image and its SHA-256 checksum.

| Device | Hardware revision | Downloads |
| --- | --- | --- |
| [Ruijie RG-EW1200G Pro](ruijie_rg-ew1200g-pro-v1.1/) | v1.1 | [Stable](ruijie_rg-ew1200g-pro-v1.1/stable/) · [Beta](ruijie_rg-ew1200g-pro-v1.1/beta/) |
| [Orange Pi 2](xunlong_orangepi-2/) | — | [Beta](xunlong_orangepi-2/beta/) (testing) |
| [Orange Pi One](xunlong_orangepi-one/) | — | [Beta](xunlong_orangepi-one/beta/) (testing) |
| [Orange Pi PC](xunlong_orangepi-pc/) | — | [Beta](xunlong_orangepi-pc/beta/) (testing) |
| [Orange Pi PC Plus](xunlong_orangepi-pc-plus/) | — | [Beta](xunlong_orangepi-pc-plus/beta/) (testing) |
| [Orange Pi Plus](xunlong_orangepi-plus/) | — | [Beta](xunlong_orangepi-plus/beta/) (testing) |
| [Orange Pi R1](xunlong_orangepi-r1/) | — | [Beta](xunlong_orangepi-r1/beta/) (testing) |
| [Orange Pi Zero](xunlong_orangepi-zero/) | — | [Beta](xunlong_orangepi-zero/beta/) (testing) |
| [Orange Pi One Plus](xunlong_orangepi-one-plus/) | — | [Beta](xunlong_orangepi-one-plus/beta/) (testing) |
| [Orange Pi PC2](xunlong_orangepi-pc2/) | — | [Beta](xunlong_orangepi-pc2/beta/) (testing) |
| [Orange Pi Zero Plus](xunlong_orangepi-zero-plus/) | — | [Beta](xunlong_orangepi-zero-plus/beta/) (testing) |
| [Orange Pi Zero2](xunlong_orangepi-zero2/) | — | [Beta](xunlong_orangepi-zero2/beta/) (testing) |
| [Orange Pi Zero3](xunlong_orangepi-zero3/) | — | [Beta](xunlong_orangepi-zero3/beta/) (testing) |
| [Orange Pi R1 Plus](xunlong_orangepi-r1-plus/) | — | [Beta](xunlong_orangepi-r1-plus/beta/) (testing) |
| [Orange Pi R1 Plus LTS](xunlong_orangepi-r1-plus-lts/) | — | [Beta](xunlong_orangepi-r1-plus-lts/beta/) (testing) |

## Channels

- **Stable** — built from the Portal `stable` branch; recommended for normal use.
- **Beta** — built from the Portal `beta` branch; for testing upcoming changes.

## Verify and flash a sysupgrade image

These images are for upgrading a router already running compatible OpenWrt. Do not flash them through the stock firmware's upgrade page. Check the model and hardware revision, back up your configuration, and use a wired connection and reliable power.

1. Download the `rzk-ew1200g-pro-*.bin` image and `sha256sums` from the **same** channel folder. Place them together, keep the original filename, and run:

   ```sh
   sha256sum -c sha256sums
   ```

   Continue only if the image reports `OK`.
2. In OpenWrt LuCI, go to **System → Backup / Flash Firmware** and select the verified image under **Flash new firmware image**. If you use SSH instead, copy the verified image to `/tmp` on the router, then run `sysupgrade -T /tmp/<downloaded-filename>` to test it before running `sysupgrade /tmp/<downloaded-filename>`.
3. Stop if the compatibility check fails; do not force the upgrade. Once flashing starts, do not disconnect power. Wait for the router to reboot before reconnecting.

## Install an SD-card image

Orange Pi images (`rzk-orangepi-*.img.gz`) are SD-card images. They are on the Beta channel for testing and have not yet been confirmed on every board.

1. Download the image and `sha256sums` from the same folder and run `sha256sum -c sha256sums`. Continue only if it reports `OK`.
2. For a first install, write the `.img.gz` to a microSD card with balenaEtcher or Raspberry Pi Imager (both accept `.img.gz`), insert it and power on the board.
3. To upgrade a board that already runs this image, flash it in LuCI or with `sysupgrade` as described above.
4. On boards with a single Ethernet port, that port is the internet (WAN) uplink, and a USB Ethernet adapter becomes the PicoNet guest port.

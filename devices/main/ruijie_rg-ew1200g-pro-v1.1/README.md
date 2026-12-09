# Ruijie RG-EW1200G Pro v1.1

- **Hardware revision:** v1.1 only
- **OpenWrt target:** `ramips/mt7621`
- **ImageBuilder profile:** `ruijie_rg-ew1200g-pro-v1.1`
- **OpenWrt version:** 24.10.8
- **Image types:** `rzk-ew1200g-pro-<version>-initramfs-kernel.bin` (RAM-boot first-install image) and `rzk-ew1200g-pro-<version>.bin` (SquashFS sysupgrade image). OpenWrt does not provide a stock web-UI factory image for this router.

## First installation

Use these steps only on the RG-EW1200G Pro **v1.1**. Do not upload either `rzk-ew1200g-pro-*.bin` file through the stock Ruijie web upgrade page.

1. Download both the `initramfs-kernel.bin` image, the `sysupgrade` image (`rzk-ew1200g-pro-<version>.bin`), and `sha256sums` from the same release.
2. In the download directory, run `sha256sum -c --ignore-missing sha256sums`. Continue only if both files report `OK`.
3. Follow OpenWrt's [device support notes](https://github.com/openwrt/openwrt/commit/0f0aadcff4f1a1853e3dfe6bad707383a3acd1c4) for v1.1 to boot the verified `rzk-ew1200g-pro-<version>-initramfs-kernel.bin` image over U-Boot / TFTP into RAM.
4. Once the router boots into the initramfs OpenWrt system, flash the verified SquashFS sysupgrade image (`rzk-ew1200g-pro-<version>.bin`) using the **Upgrade from OpenWrt** steps below to write it permanently to flash.

## Upgrade from OpenWrt

Use the SquashFS sysupgrade image (`rzk-ew1200g-pro-<version>.bin`) on an RG-EW1200G Pro **v1.1** already running compatible OpenWrt (including the initramfs boot above).

1. Back up the router configuration. Connect your computer to a LAN port and keep the router on reliable power.
2. Download the sysupgrade image and `sha256sums` from the same release. In the download directory, run `sha256sum -c --ignore-missing sha256sums`. Continue only if the downloaded image reports `OK`.
3. In LuCI, open **System → Backup / Flash Firmware**. Under **Flash new firmware image**, choose the verified `rzk-ew1200g-pro-<version>.bin` file. Stop if LuCI rejects it. Do not force the upgrade.
4. Confirm the upgrade and wait for the router to reboot. Leave the power connected while it writes the image.

If you use SSH instead of LuCI, copy the verified sysupgrade image to `/tmp` on the router. Run `sysupgrade -T /tmp/<downloaded-filename>`; only if that succeeds, run `sysupgrade /tmp/<downloaded-filename>`.

Upgrade references: [OpenWrt upgrade guide](https://openwrt.org/docs/guide-user/installation/generic.sysupgrade) and [OpenWrt 24.10.8 sysupgrade command](https://github.com/openwrt/openwrt/blob/v24.10.8/package/base-files/files/sbin/sysupgrade).

## Release downloads

<!-- release-downloads -->
| Channel | Portal version | Image | Checksums | SHA-256 |
| --- | --- | --- | --- | --- |
| Beta | `1.2.17-beta` | [Download](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/rzk-ew1200g-pro-1.2.17-beta.bin) | [sha256](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/sha256sums) | `f5130fb24de198b31bf37fd1e5f05d4c4d836f62161d5cd5517b75bd1bcb750b` |
| Beta (initramfs) | `1.2.17-beta` | [Initramfs](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/rzk-ew1200g-pro-1.2.17-beta-initramfs-kernel.bin) | [sha256](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/sha256sums) | `f8ea0f0367190658f1fa562425d1ccbc63d361b6505a3b004b8d6007acb150e4` |
<!-- /release-downloads -->

# Ruijie RG-EW1200G Pro v1.1

- **Hardware revision:** v1.1 only
- **OpenWrt target:** `ramips/mt7621`
- **ImageBuilder profile:** `ruijie_rg-ew1200g-pro-v1.1`
- **OpenWrt version:** 24.10.8
- **Image type:** SquashFS sysupgrade only. No factory image is provided.

## Upgrade from OpenWrt

Use these images only on the RG-EW1200G Pro **v1.1** already running compatible OpenWrt. Do not upload an `rzk-ew1200g-pro-*.bin` image through the stock firmware's upgrade page.

1. Back up the router configuration. Connect your computer to a LAN port and keep the router on reliable power.
2. Download the image and `sha256sums` from the same release. In the download directory, run `sha256sum -c --ignore-missing sha256sums`. Continue only if the downloaded image reports `OK`.
3. In LuCI, open **System → Backup / Flash Firmware**. Under **Flash new firmware image**, choose the verified `rzk-ew1200g-pro-*.bin` file. Stop if LuCI rejects it. Do not force the upgrade.
4. Confirm the upgrade and wait for the router to reboot. Leave the power connected while it writes the image.

If you use SSH instead of LuCI, copy the verified image to `/tmp` on the router. Run `sysupgrade -T /tmp/<downloaded-filename>`; only if that succeeds, run `sysupgrade /tmp/<downloaded-filename>`.

## First installation

RZK Piso Wifi does not provide a factory image for this router. OpenWrt's [device support notes](https://github.com/openwrt/openwrt/commit/0f0aadcff4f1a1853e3dfe6bad707383a3acd1c4) describe a separate first installation for v1.1. The steps above begin after OpenWrt is installed.

Upgrade references: [OpenWrt upgrade guide](https://openwrt.org/docs/guide-user/installation/generic.sysupgrade) and [OpenWrt 24.10.8 sysupgrade command](https://github.com/openwrt/openwrt/blob/v24.10.8/package/base-files/files/sbin/sysupgrade).

## Release downloads

<!-- release-downloads -->
| Channel | Portal version | Image | Checksums | SHA-256 |
| --- | --- | --- | --- | --- |
| Beta | `1.2.17-beta` | [Download](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/rzk-ew1200g-pro-1.2.17-beta.bin) | [sha256](https://github.com/rzkpisowifi/firmware/releases/download/main-beta-1.2.17-beta/sha256sums) | `cacfa06a45727ce5ac55e0786b59802208257c8964834a7cdbcbd2c8c99ec018` |
<!-- /release-downloads -->

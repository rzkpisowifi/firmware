# Orange Pi R1 Plus LTS

- **OpenWrt target:** `rockchip/armv8`
- **ImageBuilder profile:** `xunlong_orangepi-r1-plus-lts`
- **OpenWrt version:** 24.10.8
- **Image type:** SquashFS sysupgrade image (`.img.gz`).
- **Status:** testing. Published on the Beta channel only until it is confirmed on real hardware.

## Upgrade from OpenWrt

Use `rzk-orangepi-r1-plus-lts-*.img.gz` only on the exact model named above. The upstream profile lists a sysupgrade image for this model.

1. Back up the current configuration. Download the image and its checksum file from the same release.
2. Run `sha256sum -c --ignore-missing sha256sums` in the download directory and check that the downloaded image reports `OK`.
3. Follow the [OpenWrt upgrade guide](https://openwrt.org/docs/guide-user/installation/generic.sysupgrade) and select `rzk-orangepi-r1-plus-lts-*.img.gz` in LuCI. Stop if the compatibility check rejects it. Do not force the upgrade.

The [OpenWrt device page](https://openwrt.org/toh/xunlong/orange_pi_r1_plus) has no complete first-install procedure. This guide covers upgrades only. See the [OpenWrt 24.10.8 profile and image list](https://downloads.openwrt.org/releases/24.10.8/targets/rockchip/armv8/profiles.json) for the profile and image type.

## Release downloads

<!-- release-downloads -->
| Channel | Portal version | Image | Checksums | SHA-256 |
| --- | --- | --- | --- | --- |
| Beta | `1.2.17-beta` | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.17-beta-aarch64_generic/rzk-orangepi-r1-plus-lts-1.2.17-beta.img.gz) | [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.17-beta-aarch64_generic/sha256sums) | `0a42b699261adbdc335395a542679412a9e8704215e4958cd5c56865d845f1e1` |
<!-- /release-downloads -->

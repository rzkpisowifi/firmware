# Orange Pi Zero Plus

- **OpenWrt target:** `sunxi/cortexa53`
- **ImageBuilder profile:** `xunlong_orangepi-zero-plus`
- **OpenWrt version:** 24.10.8
- **Image type:** SquashFS microSD card image (`.img.gz`).
- **Status:** testing. Published on the Beta channel only until it is confirmed on real hardware.

## Boot from microSD

Use `rzk-orangepi-zero-plus-*.img.gz` for the exact model named above. Writing the image erases the card. Use a spare card if you want to keep your current installation.

1. Download the image and its checksum file from the same release. Run `sha256sum -c --ignore-missing sha256sums` in the download directory and check that the downloaded image reports `OK`.
2. Decompress the `.img.gz` to an `.img`. Select that image and your microSD card in balenaEtcher. Check the target, then write the image.
3. Eject the card, insert it into the powered-off board, and power on the board.

The [OpenWrt 24.10.8 profile and image list](https://downloads.openwrt.org/releases/24.10.8/targets/sunxi/cortexa53/profiles.json) lists a SquashFS SD-card image for this model. The [OpenWrt Orange Pi One guide](https://openwrt.org/toh/xunlong/orange_pi_one) documents the Sunxi card-writing procedure. Use the image for this model, not the Orange Pi One image. These steps do not cover upgrading in place.

## Release downloads

<!-- release-downloads -->
| Channel | Portal version | Image | Checksums | SHA-256 |
| --- | --- | --- | --- | --- |
| Beta | `1.2.17-beta` | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.17-beta-aarch64_cortex-a53/rzk-orangepi-zero-plus-1.2.17-beta.img.gz) | [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.17-beta-aarch64_cortex-a53/sha256sums) | `9a89e3c5a8a81e4c83b6ad18ff6eccbacbe13336b144d62b141b6fbb46eb2910` |
<!-- /release-downloads -->

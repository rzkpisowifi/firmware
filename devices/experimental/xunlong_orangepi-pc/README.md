# Orange Pi PC

- **OpenWrt target:** `sunxi/cortexa7`
- **ImageBuilder profile:** `xunlong_orangepi-pc`
- **OpenWrt version:** 24.10.8
- **Image type:** SquashFS microSD card image (`.img.gz`).
- **Status:** testing. Published on the Beta channel only until it is confirmed on real hardware.

## Boot from microSD

Use `rzk-orangepi-pc-*.img.gz` for the exact model named above. Writing the image erases the card. Use a spare card if you want to keep your current installation.

1. Download the image and its checksum file from the same release. Run `sha256sum -c --ignore-missing sha256sums` in the download directory and check that the downloaded image reports `OK`.
2. Decompress the `.img.gz` to an `.img`. Select that image and your microSD card in balenaEtcher. Check the target, then write the image.
3. Eject the card, insert it into the powered-off board, and power on the board.

The [OpenWrt 24.10.8 profile and image list](https://downloads.openwrt.org/releases/24.10.8/targets/sunxi/cortexa7/profiles.json) lists a SquashFS SD-card image for this model. The [Orange Pi PC device page](https://openwrt.org/toh/xunlong/orange_pi_pc) documents the card-writing procedure. These steps do not cover upgrading in place.

## Release downloads

<!-- release-downloads -->
| Channel | Portal version | Image | Checksums | SHA-256 |
| --- | --- | --- | --- | --- |
| Beta | `1.2.8-beta+c6ab7d0` | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-orangepi-pc-1.2.8-beta%2Bc6ab7d0.img.gz) | [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) | `5cee2770ecaa9386e2c35b1bbdc8ab8b200c015d318f7a7e830b40c9a5677170` |
<!-- /release-downloads -->

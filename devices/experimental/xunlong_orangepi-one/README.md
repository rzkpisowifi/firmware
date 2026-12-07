# Orange Pi One

- **OpenWrt target:** `sunxi/cortexa7`
- **ImageBuilder profile:** `xunlong_orangepi-one`
- **OpenWrt version:** 24.10.8
- **Image type:** SquashFS microSD card image (`.img.gz`).
- **Status:** testing. Published on the Beta channel only until it is confirmed on real hardware.

## Boot from microSD

Use the `rzk-orangepi-one-*.img.gz` image for Orange Pi One, not the Orange Pi One Plus. Writing the image erases the card. If you are replacing a working installation, use a spare card so you can keep the old one.

1. Download the image and its checksum file from the same release. Run `sha256sum -c --ignore-missing sha256sums` in the download directory and check that the image reports `OK`.
2. Decompress the verified `.img.gz` to an `.img`. In balenaEtcher, select that image and the microSD card, then write it. Check the target before writing so you do not erase another drive.
3. Eject the card, insert it into the powered-off Orange Pi One, and power on the board.

The [OpenWrt Orange Pi One device page](https://openwrt.org/toh/xunlong/orange_pi_one) describes booting from an upstream SD-card image. Use the RZK Piso Wifi SquashFS file named above in place of the upstream image. These steps do not cover upgrading in place.

## Release downloads

<!-- release-downloads -->
| Channel | Portal version | Image | Checksums | SHA-256 |
| --- | --- | --- | --- | --- |
| Beta | `1.2.8-beta+c6ab7d0` | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-orangepi-one-1.2.8-beta%2Bc6ab7d0.img.gz) | [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) | `e980697cd183b6ecb1e4b61a14ef8c621f0940839e7d64fdda47d37a4c904fff` |
<!-- /release-downloads -->

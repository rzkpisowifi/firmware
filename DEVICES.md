# Devices

Every device with an RZK Piso WiFi firmware image. Download the image and the
`sha256sums` file from the same channel and check them before flashing; see the
[flashing instructions](README.md#verify-and-flash-a-sysupgrade-image).

## Main

| Device | OpenWrt target | Stable | Beta |
| --- | --- | --- | --- |
| [Ruijie RG-EW1200G Pro v1.1](ruijie_rg-ew1200g-pro-v1.1/) | `ramips/mt7621` | [Download](ruijie_rg-ew1200g-pro-v1.1/stable/rzk-ew1200g-pro-1.2.3.1796095942-stable+4a55aab.bin) · [sha256](ruijie_rg-ew1200g-pro-v1.1/stable/sha256sums) | [Download](ruijie_rg-ew1200g-pro-v1.1/beta/rzk-ew1200g-pro-1.2.8-beta+c6ab7d0.bin) · [sha256](ruijie_rg-ew1200g-pro-v1.1/beta/sha256sums) |

## Experimental

Built from the same configuration as the main devices but not yet confirmed
on real hardware. Published on Beta for testing; report what works.

| Device | OpenWrt target | Stable | Beta |
| --- | --- | --- | --- |
| [Orange Pi 2](xunlong_orangepi-2/) | `sunxi/cortexa7` | — | [Download](xunlong_orangepi-2/beta/rzk-orangepi-2-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-2/beta/sha256sums) |
| [Orange Pi One](xunlong_orangepi-one/) | `sunxi/cortexa7` | — | [Download](xunlong_orangepi-one/beta/rzk-orangepi-one-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-one/beta/sha256sums) |
| [Orange Pi One Plus](xunlong_orangepi-one-plus/) | `sunxi/cortexa53` | — | [Download](xunlong_orangepi-one-plus/beta/rzk-orangepi-one-plus-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-one-plus/beta/sha256sums) |
| [Orange Pi PC](xunlong_orangepi-pc/) | `sunxi/cortexa7` | — | [Download](xunlong_orangepi-pc/beta/rzk-orangepi-pc-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-pc/beta/sha256sums) |
| [Orange Pi PC Plus](xunlong_orangepi-pc-plus/) | `sunxi/cortexa7` | — | [Download](xunlong_orangepi-pc-plus/beta/rzk-orangepi-pc-plus-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-pc-plus/beta/sha256sums) |
| [Orange Pi PC2](xunlong_orangepi-pc2/) | `sunxi/cortexa53` | — | [Download](xunlong_orangepi-pc2/beta/rzk-orangepi-pc2-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-pc2/beta/sha256sums) |
| [Orange Pi Plus](xunlong_orangepi-plus/) | `sunxi/cortexa7` | — | [Download](xunlong_orangepi-plus/beta/rzk-orangepi-plus-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-plus/beta/sha256sums) |
| [Orange Pi R1](xunlong_orangepi-r1/) | `sunxi/cortexa7` | — | [Download](xunlong_orangepi-r1/beta/rzk-orangepi-r1-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-r1/beta/sha256sums) |
| [Orange Pi R1 Plus](xunlong_orangepi-r1-plus/) | `rockchip/armv8` | — | [Download](xunlong_orangepi-r1-plus/beta/rzk-orangepi-r1-plus-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-r1-plus/beta/sha256sums) |
| [Orange Pi R1 Plus LTS](xunlong_orangepi-r1-plus-lts/) | `rockchip/armv8` | — | [Download](xunlong_orangepi-r1-plus-lts/beta/rzk-orangepi-r1-plus-lts-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-r1-plus-lts/beta/sha256sums) |
| [Orange Pi Zero](xunlong_orangepi-zero/) | `sunxi/cortexa7` | — | [Download](xunlong_orangepi-zero/beta/rzk-orangepi-zero-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-zero/beta/sha256sums) |
| [Orange Pi Zero Plus](xunlong_orangepi-zero-plus/) | `sunxi/cortexa53` | — | [Download](xunlong_orangepi-zero-plus/beta/rzk-orangepi-zero-plus-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-zero-plus/beta/sha256sums) |
| [Orange Pi Zero2](xunlong_orangepi-zero2/) | `sunxi/cortexa53` | — | [Download](xunlong_orangepi-zero2/beta/rzk-orangepi-zero2-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-zero2/beta/sha256sums) |
| [Orange Pi Zero3](xunlong_orangepi-zero3/) | `sunxi/cortexa53` | — | [Download](xunlong_orangepi-zero3/beta/rzk-orangepi-zero3-1.2.7-beta+3fb94df.img.gz) · [sha256](xunlong_orangepi-zero3/beta/sha256sums) |
| Meraki MR26 | `bcm53xx/generic` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-meraki_mr26-1.2.8-beta+c6ab7d0-squashfs.sysupgrade.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Meraki MR32 | `bcm53xx/generic` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-meraki_mr32-1.2.8-beta+c6ab7d0-squashfs.sysupgrade.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Meraki MX65 | `bcm53xx/generic` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-meraki_mx65-1.2.8-beta+c6ab7d0-squashfs.sysupgrade.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| x86_64 PC / mini PC (64-bit) | `x86/64` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-x86-64-1.2.8-beta+c6ab7d0.img.gz) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |

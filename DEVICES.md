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
| CompuLab TrimSlice | `tegra/generic` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-compulab_trimslice-1.2.8-beta+c6ab7d0.img.gz) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Fortinet FortiGate 30E | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-fortinet_fg-30e-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Fortinet FortiGate 50E | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-fortinet_fg-50e-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Fortinet FortiGate 51E | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-fortinet_fg-51e-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Fortinet FortiGate 52E | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-fortinet_fg-52e-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Fortinet FortiWifi 50E-2R | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-fortinet_fwf-50e-2r-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Fortinet FortiWifi 51E | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-fortinet_fwf-51e-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Globalscale Mirabox | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-globalscale_mirabox-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| IIJ SA-W2 | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-iij_sa-w2-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Linksys WRT1200AC v1 (caiman) / v2 (caiman) | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-linksys_wrt1200ac-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Linksys WRT1900AC v1 (mamba) | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-linksys_wrt1900ac-v1-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Linksys WRT1900AC v2 (cobra) | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-linksys_wrt1900ac-v2-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Linksys WRT1900ACS v1 (shelby) / v2 (shelby) | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-linksys_wrt1900acs-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Linksys WRT3200ACM v1 (rango) | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-linksys_wrt3200acm-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Linksys WRT32X v1 (venom) | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-linksys_wrt32x-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Marvell Armada A370 DB | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-marvell_a370-db-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Marvell Armada A385 DB AP | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-marvell_a385-db-ap-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Marvell Marvell Armada XP Evaluation Board DB-78460-BP | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-marvell_axp-db-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Marvell RD-A370-A1 | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-marvell_a370-rd-1.2.8-beta+c6ab7d0.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Meraki MR26 | `bcm53xx/generic` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-meraki_mr26-1.2.8-beta+c6ab7d0-squashfs.sysupgrade.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Meraki MR32 | `bcm53xx/generic` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-meraki_mr32-1.2.8-beta+c6ab7d0-squashfs.sysupgrade.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Meraki MX65 | `bcm53xx/generic` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-meraki_mx65-1.2.8-beta+c6ab7d0-squashfs.sysupgrade.bin) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| SolidRun ClearFog Base | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-solidrun_clearfog-base-a1-1.2.8-beta+c6ab7d0.img.gz) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| SolidRun ClearFog Pro v2.1 | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-solidrun_clearfog-pro-a1-1.2.8-beta+c6ab7d0.img.gz) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| Turris CZ.NIC Omnia CZ11NIC13 / CZ11NIC20 / CZ11NIC23 | `mvebu/cortexa9` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-cznic_turris-omnia-1.2.8-beta+c6ab7d0.img.gz) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |
| x86_64 PC / mini PC (64-bit) | `x86/64` | — | [Download](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/rzk-x86-64-1.2.8-beta+c6ab7d0.img.gz) · [sha256](https://github.com/rzkpisowifi/firmware/releases/download/beta-1.2.8-beta_c6ab7d0/sha256sums) |

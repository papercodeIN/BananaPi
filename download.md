# 📥 Banana Pi — Download Center

One page for every Banana Pi download: OS images, flashing tools, and software. GitHub-hosted files are **direct release assets** — no `git clone`, no LFS, one click to download.

**Status legend**

| Icon | Meaning |
|---|---|
| ✅ | **Working** — tested and booted |
| ❌ | **Not working** — tested, did not boot / did not work |
| ⚪ | **Untested** — not yet tested by us |

> **2 GiB limit:** GitHub caps each release asset at 2 GiB. Images larger than that are not attached to a release — they are linked from the official vendor source instead. Local `.img` files stay in the repo owner's archive.

## Quick links

| Board | Release page |
|---|---|
| BPI-CM5 Pro | [os-cm5-pro](https://github.com/papercodeIN/BananaPi/releases/tag/os-cm5-pro) |
| BPI-M4 Zero | [os-m4-zero](https://github.com/papercodeIN/BananaPi/releases/tag/os-m4-zero) |
| BPI-P2 Pro | [os-p2-pro](https://github.com/papercodeIN/BananaPi/releases/tag/os-p2-pro) |
| BPI-Forge1 | [os-forge1](https://github.com/papercodeIN/BananaPi/releases/tag/os-forge1) |
| Software & flashing tools | [software-tools](https://github.com/papercodeIN/BananaPi/releases/tag/software-tools) |

---

## BPI-CM5 Pro

Tested on the BPI-CM5 Pro in two separate folders — `Working` and `Not-Wroking`.

### ✅ Working (tested)

| Type | Size | Download |
|---|---|---|
| Debian 12 XFCE | 4.43 GiB (packed 1.02 GiB) | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-cm5-pro/armsom-cm5-CM4-NANO-B-debian-12-xfce4-arm64-20250325.rar) |
| Android 14 (eMMC) | 1.75 GiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-cm5-pro/armsom-cm5-emmc-android14-20241211.img) |
| Android 14 (eMMC) | 2.01 GiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://drive.google.com/drive/folders/1x2KOX1F4-DVyyV_9qfdH28PWIORcWH56?usp=drive_link) |

### ❌ Not working (tested)

| Type | Size | Download |
|---|---|---|
| Ubuntu Noble GNOME | 6.26 GiB (packed 1.15 GiB) | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-cm5-pro/Armbian_community_25.8.0-trunk.220_Armsom-cm5-io_noble_vendor_6.1.115_gnome_desktop.img.xz) |
| Debian 12 XFCE | 4.45 GiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://drive.google.com/drive/folders/1x2KOX1F4-DVyyV_9qfdH28PWIORcWH56?usp=drive_link) |
| Debian 12 XFCE | 4.16 GiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://drive.google.com/drive/folders/1x2KOX1F4-DVyyV_9qfdH28PWIORcWH56?usp=drive_link) |
| Debian 12 XFCE | 4.15 GiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://drive.google.com/drive/folders/1x2KOX1F4-DVyyV_9qfdH28PWIORcWH56?usp=drive_link) |

> **Note:** the `20250326` image also has an unpacked copy in the `Not-Wroking` folder — it is the same binary. That test did not boot on the BPI-CM5 Pro carrier; the same image works on the CM4 NANO-B carrier (linked under Working above).

---

## BPI-M4 Zero

| Type | Size | Status | Download |
|---|---|---|---|
| Android 12 | 670 MiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/2024-11-08-bananapi-m4zero-android12.zip) |
| Debian 12 Bookworm minimal | 435 MiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/20241011_Bananapi-Armbian_24.8.2_Bpi-m4zero_debian12_bookworm_legacy_5.4.125_minimal.zip) |
| Debian 12 Bookworm XFCE | 1.94 GiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/20241011_Bananapi-Armbian_24.8.2_Bpi-m4zero_debian12_bookworm_legacy_5.4.125_xfce_desktop.zip) |
| Ubuntu 22.04 Jammy minimal | 399 MiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/20241011_Bananapi-Armbian_24.8.2_Bpi-m4zero_ubuntu22.04_jammy_legacy_5.4.125_minimal.zip) |
| Ubuntu 22.04 Jammy XFCE | 2.00 GiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/20241011_Bananapi-Armbian_24.8.2_Bpi-m4zero_ubuntu22.04_jammy_legacy_5.4.125_xfce_desktop.zip) |

> Every ZIP contains the flashable `.img`.

---

## BPI-P2 Pro

| Type | Size | Status | Download |
|---|---|---|---|
| Debian 11 | 1.48 GiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/BPI-P2.PRO-Debian11-20230913.img) |
| Debian 11 Bullseye base | 500 MiB (2.07 GiB image) | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/armsom-p2pro-debian-bullseye-base-arm64-20240524.rar) |
| Debian 11 Bullseye base (`update.img`) | 336 MiB (1.31 GiB image) | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/armsom-p2pro-debian-bullseye-base-arm64-20241101.7z) |
| Buildroot | 173 MiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/armsom-p2pro-buildroot-20230727.img) |
| iStoreOS | 108 MiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/istoreos-rockchip-armv8-armsom_p2-pro-squashfs-sysupgrade-2024228.img.gz) |
| iStoreOS | 107 MiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/istoreos-rockchip-armv8-armsom_p2-pro-squashfs-sysupgrade.img.gz) |

---

## BPI-Forge1

Armbian community images for the ArmSoM Forge1 (RK3506J). Write the `.img.xz` directly to a microSD card with Armbian Imager or balenaEtcher.

| Type | Size | Status | Download |
|---|---|---|---|
| Ubuntu 26.04 Resolute minimal / CLI | 293 MiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-forge1/Armbian_community_26.11.0-trunk.108_Armsom-forge1_resolute_vendor_6.1.172_minimal.img.xz) |
| Debian 13 Trixie minimal / CLI | 291 MiB | ⚪ Untested | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/os-forge1/Armbian_community_26.11.0-trunk.108_Armsom-forge1_trixie_vendor_6.1.172_minimal.img.xz) |

📖 Flashing guide: [Flash Ubuntu CLI on Forge1](https://github.com/papercodeIN/BananaPi/blob/main/Banana%20Pi%20Forge1/OS/Flash-Ubuntu-CLI-on-Forge1.md)

---

## 🛠 Software & Flashing Tools

Windows tools used to flash Banana Pi / ArmSoM boards.

| Tool | Purpose | Size | Download | SHA-256 |
|---|---|---|---|---|
| DriverAssitant | Rockchip USB driver assistant | 9.4 MiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/DriverAssitant_v5.11.zip) | `d9c020c5…cfd63` |
| RKDevTool | RKDevTool v3.28 — USB / eMMC / NAND flashing | 13.0 MiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/RKDevTool.rar) | `70c0b5e2…a928` |
| Update-EMMC | eMMC update helper package | 2.4 MiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/Update-EMMC-Tools.zip) | `70832915…e6ac` |
| Update-SD | SD-card update helper package | 474 KiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/Update-SD-Tools.zip) | `1a486a25…9878` |
| PhoenixSuit | Allwinner PhoenixSuit flashing tool | 28.3 MiB | [![Download](https://img.shields.io/badge/Download-AVAILABLE-4CAF50?style=flat-square)](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/phoenixsuit_V1.1.0_20150325.rar) | `55a5287a…8d3e` |

---

## All releases

- [BPI-CM5 Pro — OS Images](https://github.com/papercodeIN/BananaPi/releases/tag/os-cm5-pro)
- [BPI-M4 Zero — OS Images](https://github.com/papercodeIN/BananaPi/releases/tag/os-m4-zero)
- [BPI-P2 Pro — OS Images](https://github.com/papercodeIN/BananaPi/releases/tag/os-p2-pro)
- [BPI-Forge1 — OS Images](https://github.com/papercodeIN/BananaPi/releases/tag/os-forge1)
- [Software & Flashing Tools](https://github.com/papercodeIN/BananaPi/releases/tag/software-tools)

---

<sub>OS images larger than 2 GiB cannot be stored as GitHub release assets — external links above point to the official vendor source. To swap in your own mirror, replace the Drive link in this file and commit.</sub>

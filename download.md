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

| Image | Type | Size | Download |
|---|---|---|---|
| `armsom-cm5-debian-12-xfce4-arm64-20250326.img` (CM4 NANO-B package) | Debian 12 XFCE | 4.43 GiB (packed 1.02 GiB) | [⬇ .rar](https://github.com/papercodeIN/BananaPi/releases/download/os-cm5-pro/armsom-cm5-CM4-NANO-B-debian-12-xfce4-arm64-20250325.rar) |
| `armsom-cm5-emmc-android14-20241211.img` | Android 14 (eMMC) | 1.75 GiB | [⬇ .img](https://github.com/papercodeIN/BananaPi/releases/download/os-cm5-pro/armsom-cm5-emmc-android14-20241211.img) |
| `armsom-cm5-io-emmc-android14-rkr6-20250110.img` | Android 14 (eMMC) | 2.01 GiB | [⬇ External — ArmSoM official](https://drive.google.com/drive/folders/1x2KOX1F4-DVyyV_9qfdH28PWIORcWH56?usp=drive_link) |

### ❌ Not working (tested)

| Image | Type | Size | Download |
|---|---|---|---|
| `Armbian_community_25.8.0-trunk.220_Armsom-cm5-io_noble_vendor_6.1.115_gnome_desktop.img` | Ubuntu Noble GNOME | 6.26 GiB (packed 1.15 GiB) | [⬇ .img.xz](https://github.com/papercodeIN/BananaPi/releases/download/os-cm5-pro/Armbian_community_25.8.0-trunk.220_Armsom-cm5-io_noble_vendor_6.1.115_gnome_desktop.img.xz) |
| `armsom-cm5-io-debian-12-xfce4-arm64-20250422.img` | Debian 12 XFCE | 4.45 GiB | [⬇ External — ArmSoM official](https://drive.google.com/drive/folders/1x2KOX1F4-DVyyV_9qfdH28PWIORcWH56?usp=drive_link) |
| `armsom-cm5-debian-12-xfce4-arm64-202401018.img` | Debian 12 XFCE | 4.16 GiB | [⬇ External — ArmSoM official](https://drive.google.com/drive/folders/1x2KOX1F4-DVyyV_9qfdH28PWIORcWH56?usp=drive_link) |
| `armsom-cm5-rpi-cm4-io-debian-12-xfce4-arm64-20241107.img` | Debian 12 XFCE | 4.15 GiB | [⬇ External — ArmSoM official](https://drive.google.com/drive/folders/1x2KOX1F4-DVyyV_9qfdH28PWIORcWH56?usp=drive_link) |

> **Note:** the `20250326` image also has an unpacked copy in the `Not-Wroking` folder — it is the same binary. That test did not boot on the BPI-CM5 Pro carrier; the same image works on the CM4 NANO-B carrier (linked under Working above).

---

## BPI-M4 Zero

| Image | Type | Size | Status | Download |
|---|---|---|---|---|
| `2024-11-08-bananapi-m4zero-android12.zip` | Android 12 | 670 MiB | ⚪ Untested | [⬇ .zip](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/2024-11-08-bananapi-m4zero-android12.zip) |
| `..._debian12_bookworm_legacy_5.4.125_minimal.zip` | Debian 12 Bookworm minimal | 435 MiB | ⚪ Untested | [⬇ .zip](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/20241011_Bananapi-Armbian_24.8.2_Bpi-m4zero_debian12_bookworm_legacy_5.4.125_minimal.zip) |
| `..._debian12_bookworm_legacy_5.4.125_xfce_desktop.zip` | Debian 12 Bookworm XFCE | 1.94 GiB | ⚪ Untested | [⬇ .zip](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/20241011_Bananapi-Armbian_24.8.2_Bpi-m4zero_debian12_bookworm_legacy_5.4.125_xfce_desktop.zip) |
| `..._ubuntu22.04_jammy_legacy_5.4.125_minimal.zip` | Ubuntu 22.04 Jammy minimal | 399 MiB | ⚪ Untested | [⬇ .zip](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/20241011_Bananapi-Armbian_24.8.2_Bpi-m4zero_ubuntu22.04_jammy_legacy_5.4.125_minimal.zip) |
| `..._ubuntu22.04_jammy_legacy_5.4.125_xfce_desktop.zip` | Ubuntu 22.04 Jammy XFCE | 2.00 GiB | ⚪ Untested | [⬇ .zip](https://github.com/papercodeIN/BananaPi/releases/download/os-m4-zero/20241011_Bananapi-Armbian_24.8.2_Bpi-m4zero_ubuntu22.04_jammy_legacy_5.4.125_xfce_desktop.zip) |

> Every ZIP contains the flashable `.img`.

---

## BPI-P2 Pro

| Image | Type | Size | Status | Download |
|---|---|---|---|---|
| `BPI-P2.PRO-Debian11-20230913.img` | Debian 11 | 1.48 GiB | ⚪ Untested | [⬇ .img](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/BPI-P2.PRO-Debian11-20230913.img) |
| `armsom-p2pro-debian-bullseye-base-arm64-20240524.rar` | Debian 11 Bullseye base | 500 MiB (2.07 GiB image) | ⚪ Untested | [⬇ .rar](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/armsom-p2pro-debian-bullseye-base-arm64-20240524.rar) |
| `armsom-p2pro-debian-bullseye-base-arm64-20241101.7z` | Debian 11 Bullseye base (`update.img`) | 336 MiB (1.31 GiB image) | ⚪ Untested | [⬇ .7z](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/armsom-p2pro-debian-bullseye-base-arm64-20241101.7z) |
| `armsom-p2pro-buildroot-20230727.img` | Buildroot | 173 MiB | ⚪ Untested | [⬇ .img](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/armsom-p2pro-buildroot-20230727.img) |
| `istoreos-...-2024228.img.gz` | iStoreOS | 108 MiB | ⚪ Untested | [⬇ .img.gz](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/istoreos-rockchip-armv8-armsom_p2-pro-squashfs-sysupgrade-2024228.img.gz) |
| `istoreos-...-sysupgrade.img.gz` | iStoreOS | 107 MiB | ⚪ Untested | [⬇ .img.gz](https://github.com/papercodeIN/BananaPi/releases/download/os-p2-pro/istoreos-rockchip-armv8-armsom_p2-pro-squashfs-sysupgrade.img.gz) |

> GitHub stores `BPI-P2 PRO-Debian11-20230913.img` as `BPI-P2.PRO-Debian11-20230913.img` (the space becomes a dot).

---

## BPI-Forge1

Armbian community images for the ArmSoM Forge1 (RK3506J). Write the `.img.xz` directly to a microSD card with Armbian Imager or balenaEtcher.

| Image | Type | Size | Status | Download |
|---|---|---|---|---|
| `Armbian_community_26.11.0-trunk.108_Armsom-forge1_resolute_vendor_6.1.172_minimal.img.xz` | Ubuntu 26.04 Resolute minimal / CLI | 293 MiB | ⚪ Untested | [⬇ .img.xz](https://github.com/papercodeIN/BananaPi/releases/download/os-forge1/Armbian_community_26.11.0-trunk.108_Armsom-forge1_resolute_vendor_6.1.172_minimal.img.xz) · [SHA](https://github.com/papercodeIN/BananaPi/releases/download/os-forge1/ubuntu-minimal.img.xz.sha) |
| `Armbian_community_26.11.0-trunk.108_Armsom-forge1_trixie_vendor_6.1.172_minimal.img.xz` | Debian 13 Trixie minimal / CLI | 291 MiB | ⚪ Untested | [⬇ .img.xz](https://github.com/papercodeIN/BananaPi/releases/download/os-forge1/Armbian_community_26.11.0-trunk.108_Armsom-forge1_trixie_vendor_6.1.172_minimal.img.xz) · [SHA](https://github.com/papercodeIN/BananaPi/releases/download/os-forge1/debian-minimal.img.xz.sha) |

📖 Flashing guide: [Flash Ubuntu CLI on Forge1](https://github.com/papercodeIN/BananaPi/blob/main/Banana%20Pi%20Forge1/OS/Flash-Ubuntu-CLI-on-Forge1.md)

---

## 🛠 Software & Flashing Tools

Windows tools used to flash Banana Pi / ArmSoM boards.

| Tool | Purpose | Size | Download | SHA-256 |
|---|---|---|---|---|
| `DriverAssitant_v5.11.zip` | Rockchip USB driver assistant | 9.4 MiB | [⬇ .zip](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/DriverAssitant_v5.11.zip) | `d9c020c5…cfd63` |
| `RKDevTool.rar` | RKDevTool v3.28 — USB / eMMC / NAND flashing | 13.0 MiB | [⬇ .rar](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/RKDevTool.rar) | `70c0b5e2…a928` |
| `Update-EMMC-Tools.zip` | eMMC update helper package | 2.4 MiB | [⬇ .zip](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/Update-EMMC-Tools.zip) | `70832915…e6ac` |
| `Update-SD-Tools.zip` | SD-card update helper package | 474 KiB | [⬇ .zip](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/Update-SD-Tools.zip) | `1a486a25…9878` |
| `phoenixsuit_V1.1.0_20150325.rar` | Allwinner PhoenixSuit flashing tool | 28.3 MiB | [⬇ .rar](https://github.com/papercodeIN/BananaPi/releases/download/software-tools/phoenixsuit_V1.1.0_20150325.rar) | `55a5287a…8d3e` |

Full SHA-256 checksums are listed on the [software-tools release page](https://github.com/papercodeIN/BananaPi/releases/tag/software-tools).

---

## All releases

- [BPI-CM5 Pro — OS Images](https://github.com/papercodeIN/BananaPi/releases/tag/os-cm5-pro)
- [BPI-M4 Zero — OS Images](https://github.com/papercodeIN/BananaPi/releases/tag/os-m4-zero)
- [BPI-P2 Pro — OS Images](https://github.com/papercodeIN/BananaPi/releases/tag/os-p2-pro)
- [BPI-Forge1 — OS Images](https://github.com/papercodeIN/BananaPi/releases/tag/os-forge1)
- [Software & Flashing Tools](https://github.com/papercodeIN/BananaPi/releases/tag/software-tools)

---

## Verify your download

On Windows PowerShell:

```powershell
Get-FileHash .\image.img.xz -Algorithm SHA256
```

On Linux:

```bash
sha256sum image.img.xz
```

Compare the result with the checksum published on the matching release page (or the `.sha` file for Forge1).

---

<sub>OS images larger than 2 GiB cannot be stored as GitHub release assets — external links above point to the official vendor source. To swap in your own mirror, replace the Drive link in this file and commit.</sub>

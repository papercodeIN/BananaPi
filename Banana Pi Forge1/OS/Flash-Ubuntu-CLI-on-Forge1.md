# Flash Ubuntu CLI onto Banana Pi BPI-Forge1 (ArmSom Forge1 · RK3506J)

> Researched 2026-11-02 from armbian.com, docs.armbian.com, docs.armsom.org, docs.banana-pi.org and GitHub.

## TL;DR

Armbian **officially supports the Forge1** (support added in Armbian 25.11, Nov 2025; RK3506J fixes in 26.2).
There is a ready-made **Ubuntu Minimal = CLI** image. You do **not** need the Rockchip SDK or RKDevTool for the normal path — just write the image to a microSD card and boot.

1. Download **Ubuntu 26.04 "resolute" — Minimal (CLI)** from <https://www.armbian.com/armsom-forge1> (~293 MB `.img.xz`, vendor kernel 6.1.172).
2. Write it to a microSD (≥8 GB, Class 10/A1) with **Armbian Imager** (Armbian's documented tool; balenaEtcher also works but run it as administrator).
3. Insert SD, connect Ethernet, apply power (12 V DC or 5 V/2 A Type-C), find the DHCP IP, SSH in (`root` / `1234`, then set up your user).
4. **If it boots the factory Buildroot from NAND instead of your SD card** — a documented trap on this board — erase the internal NAND once via RKDevTool (§5); after that, SD boot works with no button or jumper.

Full evidence deep dive (verbatim quotes, source-by-source): [analysis/flash-procedure.md](../analysis/flash-procedure.md)

## 1. What you need

| Item | Notes |
| --- | --- |
| microSD card ≥ 8 GB, Class 10 | the boot medium |
| SD card reader | for the Windows PC |
| 12 V DC adapter (or 5 V/2 A through Type-C) | both are officially supported power inputs |
| Ethernet cable | board has 2× 100 M ports, gets IP via DHCP |
| USB-TTL serial adapter (optional) | debug console on 40-pin header |
| USB Type-C cable | only needed for the optional Maskrom/NAND route |

The board has **no HDMI** — video output is MIPI DSI only. A CLI/headless workflow over SSH (or serial) is the intended usage.

## 2. Download the image (Armbian, official)

Board page: <https://www.armbian.com/armsom-forge1> — rolling release, build date 2026-10-23.

| Image | Base | Type | Kernel | Size |
| --- | --- | --- | --- | --- |
| **Ubuntu 26.04 resolute — Minimal (CLI)** ← this one | Ubuntu | Minimal | vendor 6.1.172 | 293 MB |
| Debian 13 trixie — Minimal (CLI) | Debian | Minimal | vendor 6.1.172 | 291 MB |
| Ubuntu 26.04 resolute — Xfce | Ubuntu | Desktop | vendor 6.1.172 | 772 MB |

- Use the **Direct download** link; verify with the **SHA** file next to it (`sha256sum` / `Get-FileHash` in PowerShell).
- "Minimal (CLI)" = Armbian Server/Minimal image, no desktop, no GUI — exactly the Ubuntu CLI you asked for.
- Tier note: Forge1 is a **Community (CSC)** board, **vendor-kernel-only**, rolling release — pin a working build and read release notes before major `apt upgrade`s.
- Alternative: build it yourself with the Armbian framework:
  `./compile.sh BOARD=armsom-forge1 RELEASE=noble BUILD_DESKTOP=no BUILD_MINIMAL=yes KERNEL_CONFIGURE=no`
  (the board page shows the trixie variant; same command with `RELEASE=noble` gives Ubuntu).

## 3. Write the image to the microSD (Windows)

Per ArmSoM's official flashing docs (<https://docs.armsom.org/getting-start/flash-img>, section "Burn Armbian … to microSD"):

1. **Recommended: Armbian Imager** — Armbian's docs now recommend it and warn: "Due to reports of image corruption caused by decompression issues, balenaEtcher is not recommended." It picks up a local `.img.xz`, protects system disks, and verifies the write automatically.
2. Alternatives: balenaEtcher or Win32DiskImager (run **as administrator** on Windows), or Rufus in DD mode.
3. Select the downloaded `.img.xz` → target = your microSD (double-check!) → flash → **wait for verification** → safely eject.

Linux alternative: `xzcat Armbian_...img.xz | sudo dd of=/dev/sdX bs=4M status=progress && sync` (adjust device).

## 4. First boot (headless)

1. Insert the microSD, plug in the Ethernet cable.
2. Apply 12 V power. The board boots from SD.
3. Find the board's DHCP IP: router web UI, `arp -a`, or a scanner tool.
4. `ssh root@<ip>` — default password `1234` (standard Armbian first login; it forces you to change it and create a normal user).
5. Then: `sudo armbian-config` for timezone/locale/static-IP, `apt update && apt upgrade`.

Optional serial console (USB-TTL on the 40-pin header, per Banana Pi docs): board **GND = pin 6, TX = pin 8, RX = pin 10**, crossed to the adapter. Two speeds matter: bootloader/vendor output uses the Rockchip-standard **1500000 8N1**; Armbian's Forge1 kernel console is hard-coded `console=ttyS2,115200n8` — if the kernel phase prints garbage after U-Boot, reopen the port at **115200 8N1**.

## 5. Boot-order trap (SD vs. the onboard 512 MB SPI NAND) — confirmed

The board probes the internal SPI NAND **before** the SD card (a real Forge1 boot log shows `Trying to boot from MTD1` → NAND → `Trying to boot from MMC1`). If the unit ships with the factory **Buildroot** firmware in NAND, it will boot that and ignore your SD card.

**One-time fix (vendor-documented, reported working end-to-end):** erase the NAND once —
1. Install Rockchip **DriverAssistant** drivers (a missing driver is the usual "no devices found" cause in RKDevTool) and open **RKDevTool**.
2. Power the board from **Type-C only** (12 V unplugged), USB-C data cable to the PC.
3. RKDevTool → *Upgrade firmware* → **Switch** → board enters Loader mode.
4. *Advanced function* tab → **EraseAll** → done.

After that, SD boot works with **no button or jumper**; the Maskrom key is only for rescue/programming. Healthy-boot sign: **green LED blinking** next to the USB-C port (a user reported a solid blue LED on a bad flash).

## 6. Optional: USB-C Maskrom flashing (Windows)

Only needed for repairing the board or installing into internal NAND:

1. Install Rockchip **DriverAssitant** (drivers) and **RKDevTool** — links in the ArmSoM docs / ArmSoM GitHub SDK repo.
2. Disconnect power, connect USB-C (OTG port) to the PC, open RKDevTool.
3. **Hold the Maskrom key**, apply power, release when RKDevTool shows a "MASKROM" device.
4. Flash loader + image per the ArmSoM guide (<https://docs.armsom.org/getting-start/flash-img> §2.3.2).
5. **Installing Armbian to the internal NAND is not viable**: the 512 MB storage is SPI NAND presented as an MTD device, while Armbian images are multi-partition GPT images well above 512 MB. The NAND can only hold the vendor's tiny Buildroot image (or stay erased). The Ubuntu CLI system lives on the microSD permanently.
6. **Vendor Google-Drive images are Rockchip-format without a partition table** — Etcher/dd cannot flash them (use SDDiskTool "SD Boot" or RKDevTool). Armbian images from armbian.com are normal GPT images and flash fine.

Linux host instead of RKDevTool: Rockchip `upgrade_tool` (`upgrade_tool ld`, `upgrade_tool uf update.img`) ships with the SDK at `tools/linux/Linux_Upgrade_Tool`.

## 7. GitHub resources

| Repo | What it gives you |
| --- | --- |
| <https://github.com/armbian/build> | Armbian build framework; board file `config/boards/armsom-forge1.csc` (vendor-kernel-only, GPT, `forge1-rk3506j_defconfig`) — see PR [#8619](https://github.com/armbian/build/pull/8619) |
| <https://github.com/markbirss/rk3506-ubuntu> | Community **Ubuntu 24.04.3** *builder* for RK3506 boards — Forge1 supported (SD-card, defconfig `rk3506-armsom-forge1_ubuntu_sdmmc`, login `root`/`root`, kernel 6.1.118). **No prebuilt image published** — its 3 releases contain only kernel headers/utilities; you must build it yourself on a Linux/Docker host |
| <https://github.com/ArmSoM/rk3506-rkr4.2-sdk> | Official Rockchip SDK (Buildroot-based, kernel 6.1) — only needed for SDK/Buildroot work |
| <https://github.com/ArmSoM/documentation> | ArmSoM docs source (flashing, hardware) |
| <https://docs.banana-pi.org/en/BPI-Forge1/BananaPi_BPI-Forge1> | Banana Pi BPI-Forge1 page (hardware, UART pinout, official image drives) |

## Sources

- Armbian board page & image list: <https://www.armbian.com/armsom-forge1>
- Armbian release notes 25.11 (support introduced) / 26.2 (RK3506J variant switch, OPTEE, U-Boot pinning, Ethernet overlays): <https://docs.armbian.com/releases/25.11> · <https://docs.armbian.com/releases/26.2>
- ArmSoM flashing guide: <https://docs.armsom.org/getting-start/flash-img>
- Banana Pi BPI-Forge1 official page: <https://docs.banana-pi.org/en/BPI-Forge1/BananaPi_BPI-Forge1>
- ArmSoM forum "Forge1从SD卡启动的问题" — boot log proving NAND-first priority + vendor erase-NAND procedure: <https://forum.armsom.org/t/forge1-sd/364>
- Banana Pi forum — vendor Drive images have no partition table (SDDiskTool/RKDevTool only): <https://forum.banana-pi.org/t/banana-pi-bpi-forge1-image-issue-no-partition-table/27289>
- ArmSoM Forge1 docs (power "DC IN 12V/1A - Typec 5V/2A"): <https://docs.armsom.org/armsom-forge1>

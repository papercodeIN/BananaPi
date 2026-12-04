# BPI-Forge1 (ArmSoM Forge1) — Flashing procedure for a CLI Ubuntu OS, Windows 11 host

**Target hardware:** Banana Pi BPI-Forge1 / ArmSoM Forge1 — Rockchip RK3506J (3× Cortex-A7), 512 MB DDR3L, **512 MB SPI NAND** (no eMMC), microSD slot, USB-C (power + programming only), USB 2.0 host, 2× 100 Mbit Ethernet, **MIPI DSI only (no HDMI)**, Maskrom key, 12 V DC jack.
**Goal:** CLI (headless) Ubuntu via Armbian. **Host:** Windows 11, PowerShell.
**Written:** 2026-11-02. All URLs were fetched and read on this date; quotes below are verbatim from the pages listed in §7.

Evidence grading used below: **[A]** = primary code/spec/docs, **[B]** = vendor forum/admin statement, **[C]** = inference from observed behavior (labeled as such).

---

## 0. Executive summary

- **Run Ubuntu from microSD (Armbian).** Armbian officially supports this board (board page `armbian.com/boards/armsom-forge1`; added in Armbian 25.11): Ubuntu 26.04 / Debian 13 Minimal (CLI), vendor kernel 6.1.172, 32-bit armhf. Write the image with **Armbian Imager** (Armbian's recommendation) on Windows.
- **One trap before SD boot:** the board's boot ROM/SPL prefers the internal SPI NAND. If the factory firmware is on the NAND, the board boots from NAND and ignores the SD card. The vendor's official fix: once, erase the internal NAND via RKDevTool (Loader mode → **EraseAll**) — then SD boot works forever after. No button or jumper is needed for SD boot itself; the Maskrom key is only for rescue/erase/programming.
- **Do not plan to install Armbian to the internal NAND.** It is SPI NAND appearing as an MTD device, only 512 MB, and Armbian images are GPT block-device images sized well above 512 MB. The 512 MB NAND is only practical for the vendor's tiny Buildroot image. This is [C] inference backed by [A] evidence (kernel config, boot log, image layout) — see §3.4.
- **Headless works out of the box:** no HDMI exists, so the workflow is serial console (optional but recommended, pins 6/8/10) + DHCP + SSH. Armbian first login: `root` / `1234`, then `armbian-config`.
- **Vendor official image caveat:** the Google-Drive Buildroot images for Forge1 are **Rockchip-format images without a partition table** — balenaEtcher/dd cannot flash them; they need SDDiskTool ("SD Boot" mode) or RKDevTool. Confirmed by a user report and by the vendor's procedure. Armbian images from armbian.com are normal `.img.xz` and flash fine with Etcher-class tools.

---

## 1. Route A — microSD + Armbian (recommended for CLI Ubuntu)

### 1.1 What you need
- microSD card ≥ 8 GB, Class 10 / A1 (Armbian docs: "a reliable SD card (at least 'Class 10' and 'A1'-rated is highly recommended)" — [A], docs.armbian.com User-Guide_Getting-Started).
- Card reader. 12 V DC power adapter (see §5.1). Optional USB-TTL serial adapter (§4.1).

### 1.2 Download + verify the image (Windows 11, PowerShell)
1. Go to **https://www.armbian.com/boards/armsom-forge1** — "Forge1 … Community support, 3 images available including Resolute, Trixie". For CLI pick **Ubuntu 26.04 "resolute" Minimal** or **Debian 13 "trixie" Minimal** (both "Minimal (CLI)", vendor kernel 6.1.172, ~291–293 MB `.img.xz`). Direct download + `.sha` (SHA-256) + `.asc` (GPG) files are offered.
   - Note: it is a **Rolling Release** build ("Build date: Oct 23, 2026") and the board is **Community Supported (CSC)** tier with **vendor-kernel only** — treat it as less conservative than an official-tier board [A].
2. Verify integrity (Armbian docs, "How to check the download integrity?"): compare the image SHA-256 against the `.sha` file. PowerShell:
   ```powershell
   Get-FileHash .\Armbian_custom_server_forge1_*.img.xz -Algorithm SHA256
   Get-Content .\Armbian_custom_server_forge1_*.img.xz.sha
   ```
   (Armbian docs publish GPG-authentication instructions with keys `DF00FAF1C577104B50BF1D0093D6889F9F0E78D5` / `8CFA83D13EB2181EEF5843E41EB30FAF236099FE` if you want authenticity checking too [A].)

### 1.3 Write the image to the SD card
**Tool choice (verified against current docs, not habits):**
- **Recommended: Armbian Imager** (official Armbian flashing tool for Windows/macOS/Linux). Armbian docs: "We recommend using **Armbian Imager** … Armbian Imager can: download official Armbian images; flash already downloaded `.img`, `.img.xz`, or custom images; automatically verify written data; protect your system disks from accidental overwrite." Steps in docs: 1) install & open Armbian Imager, 2) select board or local/custom image, 3) select SD card, 4) flash and **wait for verification to finish** [A].
- Armbian docs additionally warn: **"Due to reports of image corruption caused by decompression issues, balenaEtcher is not recommended."** [A]. (Contrast: ArmSoM's own docs still describe balenaEtcher/Win32DiskImager for their images, and the ArmSoM admin says balenaEtcher must be **"run as administrator"** on Windows [B].)
- Rufus is not mentioned in the current Armbian docs; if you prefer it, use "dd mode" — but it has neither Armbian's verification nor safe-target features the docs call out, so Armbian Imager is the documented choice.

**Concrete Windows steps (Armbian Imager):**
1. Install and open Armbian Imager.
2. *Select image*: either "choose a local/custom image" → pick the downloaded `.img.xz`, or select board "Forge1"/ArmSoM to download+flash in one step.
3. *Select target*: your microSD card (Imager protects system disks).
4. Flash → wait for the built-in **verification** to finish. Do not skip it; Armbian's docs mandate card verification with F3/H2testw whenever problems appear, and recommend checking new cards outright [A].
5. **Eject**: use the Windows "Safely Remove Hardware" tray icon / `Write-VolumeCache` before pulling the card:
   ```powershell
   # after flashing, flush and eject cleanly
   Get-Disk | Where-Object BusType -eq 'USB'      # identify the card's disk number N
   Set-Disk -Number <N> -IsOffline $true           # or use the tray "Eject"
   ```

### 1.4 Make the board actually boot from SD (the NAND-priority trap)
- **Boot priority observed on this board [C, strong evidence]:** the vendor SDK's U-Boot SPL log from a real Forge1 SD-boot attempt reads: `SPI Nand ID ef aa 23` → `Trying to boot from MTD1` → (NAND empty) → `Trying to boot from MMC1` (SD). The 512 MB storage is **SPI NAND behind the SFC** (kernel config: `CONFIG_MTD_SPI_NAND=y`, `CONFIG_SPI_ROCKCHIP_SFC=y`), and SPL tries it **before** the SD card. By symmetry the Boot ROM also probes the NAND before the SD card; a vendor doc stating the ROM order was not found (searched; see §6).
- **Vendor's official procedure [B, ArmSoM admin "jackson", forum post #2]:** to boot from SD, first erase the NAND:
  1. Connect the Forge1 USB-C to the PC with a **data** cable; power the board (factory firmware shows up in RKDevTool as "an ADB device").
  2. In **RKDevTool** (v3.30 used by the vendor) → "Upgrade firmware" tab → **Switch/切换** → waits ~1 min → "Switch RockUsb OK" (board is now in **Loader** mode).
  3. "Advanced function" tab → **EraseAll** (erases the internal NAND).
  4. Vendor's exact working sequence: *"使用RKDevTool 进入loader模式…清除 EraseAll后"* then *"使用SD_Firmware_Tool.exe (v1.78)，选择'SD启动'，烧写了'armsom_forge1_sd_defconfig_20250929.img'…启动成功"* — i.e. erase NAND → SD_Firmware_Tool "SD Boot" → **boot success**.
  - If RKDevTool reports "no device found", the root cause found in that thread was the **missing Rockchip USB driver**: "前面问题找到了，因为电脑没有安装Rockchip的驱动" (post #17). Install **DriverAssistant** (`DriverInstall.exe`; the ArmSoM doc says: if unsure, first "Driver Uninstall" then "Driver Installation") [A]+[B].
  - The ArmSoM admin also recommends, for the switch/erase dance: **unplug the 12 V DC and power the board from the Type-C alone** during these operations [B].
- **Is any button needed for SD boot?** No. Neither the Banana Pi doc ("MicroSD Boot: Write OS image to SD card via reader") nor the ArmSoM doc mentions any button/jumper for SD boot; the **Maskrom key** exists to enter Maskrom flashing mode (for USB programming/rescue) [A]. What gates SD boot is only whether the NAND holds a bootable firmware — see above. If your unit's NAND was never flashed (Maskrom on power-up), the ROM falls straight through to the SD card.
- Then: insert the SD card, apply 12 V power. Healthy boot sign [B]: **green LED blinking** next to the USB-C port (a user reported "only a solid blue LED" on a bad flash, "green LED blinking" after reflashing successfully).

### 1.5 First boot, DHCP, SSH (see §4)

---

## 2. Route B — USB-C Maskrom / Loader route (Windows + Linux tools)

### 2.1 When is it needed?
- NAND is empty/corrupted → board shows **Maskrom** device; you must program it over USB (or just SD-boot after an erase).
- You want to (re)write the internal NAND with the **vendor Buildroot image** (the only realistic NAND content — see §3.4).
- You want to **erase** the NAND so the board will SD-boot (§1.4).
- Armbian docs make Maskrom the documented Rockchip route to internal storage: "When a Rockchip device is placed into **Maskrom mode**, you can use `rkdeveloptool` to flash an image directly to its internal storage (**eMMC, UFS, or SPI**) over USB." [A]

### 2.2 Entering Maskrom vs Loader
- **Maskrom (chip-level, always available):** ArmSoM doc, verbatim: "1. Prepare a Type-C cable for image burning. 2. Disconnect all cables that may supply power… 3. Connect one end of a Type-C cable to the product's OTG interface and the other end to the computer's USB port (**avoid connecting through a computer adapter hub**), then open the RKDevTool software. 4. **Press and hold the MASKROM or Recovery button, then power the product** using a DC power supply. 5. Wait for the software to indicate that a MASKROM/LOADER device has been detected…, then release the button. 6. If unsuccessful, repeat steps 2–5." [A] On the Forge1 the button is the dedicated **Maskrom key** (BPI spec: "1x Maskrom Key (enters maskrom flashing mode)").
- **Loader (needs an already-running bootloader):** with factory firmware running, RKDevTool sees an ADB device → "Upgrade firmware" → "Switch" → Loader (RockUsb) mode [B]. From a Linux shell on the board, `reboot loader` also works (vendor suggestion in the same thread [B]).
- Maskrom vs Loader (ArmSoM doc): "Maskrom: When the Flash firmware is not burned, the chip will boot into the Maskrom mode, and the initial firmware can be burned… Loader: the pin is detected to be pressed during uboot startup." [A]

### 2.3 Windows tools
- **DriverAssistant (DriverAssitant)** — Rockchip USB driver, mandatory. Unzip → `DriverInstall.exe` → (optional "Driver Uninstall") → "Driver Installation" [A].
- **RKDevTool** (v3.30 verified in the vendor thread) — unzip, no install, run `RKDevTool.exe` [A].
- **SDDiskTool** (`SD_Firmware_Tool.exe`) — for making **SD** cards of the Rockchip-format vendor images: "select the correct SD card …, then select the function mode to **SD Boot**, then select the image to be burned, and finally click to start creating" [A]. Needed only for the Google-Drive vendor images (they have no partition table; see §5.3). Run as administrator; retry/format-on-error per doc tips.
- **Loader files needed for RK3506:** for RKDevTool's "Download image" mode, the doc says: "Click on a blank cell to select the **MiniLoaderAll** and Image files to be used. The corresponding MiniLoaderAll and Image are stored in **google drive** [the product's image package]; Select the target medium **EMMC** in the Storage option, select *Force writing by address*, and click **Execute**." [A] For the Forge1 use the MiniLoaderAll from its own Google-Drive package (the board's storage is SPI NAND — pick the storage/medium matching your target in the tool). Armbian-side, the loader components are known: Armbian builds U-Boot (kwiboo `rk3506` branch → now `forge1-rk3506j_defconfig`) with `DDR_BLOB="rk35/rk3506b_ddr_750MHz_v1.06.bin"` and `TEE_BLOB="rk35/rk3506_tee_v2.10.bin"` from rkbin [A, PR armbian/build#8619]. For `rkdeveloptool db`, use a RK3506 loader (MiniLoaderAll from the Forge1 package, or the Armbian/rkbin-packaged loader).

### 2.4 Linux host tools (documented)
- **upgrade_tool** (Rockchip binary): `upgrade_tool ld` must list the device, e.g. `DevNo=1 Vid=0x2207,Pid=0x350e,… Mode=Maskrom`; then `upgrade_tool uf update.img` writes a full firmware (ArmSoM doc; run with sudo) [A].
- **rkdeveloptool** (Armbian's documented sequence): build from `github.com/rockchip-linux/rkdeveloptool`, then:
  1. boot the board into Maskrom (button),
  2. `rkdeveloptool ld`,
  3. `unxz Armbian-YourBoard.img.xz`,
  4. `rkdeveloptool db RK3506_loader.bin` ("download boot"),
  5. `rkdeveloptool ef` (erase flash),
  6. `rkdeveloptool wl 0 Armbian-YourBoard.img`,
  7. `rkdeveloptool rd` (reset) [A].
  ⚠ For the Forge1, step 6 is only sensible if the target image fits 512 MB (§3.4) — for Armbian it does not; use this route for the vendor Buildroot image or for erasing.

---

## 3. Internal NAND: what is (and is not) possible

1. **The 512 MB storage is SPI NAND on the SFC, exposed as MTD, not as an eMMC block device** [A]: forum boot log `SPI Nand ID ef aa 23` / `Trying to boot from MTD1`; Armbian vendor-kernel config `CONFIG_MTD_SPI_NAND=y`, `CONFIG_MTD_UBI=y` (PR armbian/build#8619). (ArmSoM's own page loosely says "onboard eMMC" in one place — a doc inconsistency; the hardware log is authoritative.)
2. **`nand-sata-install` / `armbian-install` is not a practical option here** [C, high confidence]: Armbian's Getting-Started docs still describe `armbian-install` with scenarios like "boot from eMMC / NAND, system on eMMC/NAND", but the installer targets block devices (eMMC/NVMe/SATA/USB); the Forge1's storage presents as MTD; and `armbian-install` no longer exists in the current `packages/bsp/common/usr/sbin/` BSP tree (only `armbian-add-overlay` and `ddbr` remain — observed 2026-11-02). No Forge1-specific statement from Armbian about installing to the SPI NAND was found — treat "not possible" as strongly supported inference, not vendor-confirmed.
3. **Size alone rules it out** [C]: the NAND is 512 MB; the Armbian Forge1 Minimal image ships as ~293 MB **compressed** and decompresses to a multi-partition GPT image sized for SD cards (≥1 GB class). Even a perfect fit would be tight and leave no space.
4. **Therefore:** internal NAND = vendor Buildroot (via RKDevTool, §2) or erased (via EraseAll, §1.4). **Ubuntu CLI lives on the microSD.** This matches the vendor's own "System Installation (Choose either): Boot from onboard eMMC [sic — NAND]: USB Type-C … / Boot from MicroSD/TF card" split, where the USB-C route is meant for the official image [A].

---

## 4. First boot & CLI access

### 4.1 Serial debug console (optional, strongly recommended)
- **Pins [A]** (Banana Pi doc, debug serial table): `GND (pin 6) ←-→ GND`, `TX (pin 8) ←-→ RX`, `RX (pin 10) ←-→ TX` on the 40-pin header; pin 8 = `UART0_TX_M0`, pin 10 = `UART0_RX_M0`. Use any 3.3 V USB-TTL adapter.
- **Baud:** the one item **not** stated in either vendor doc. Verified facts: Rockchip BSP firmware (DDR/SPL/U-Boot/OP-TEE/kernel) on RK3506 SDKs uses the Rockchip standard **1500000 8N1** — the forum's captured boot logs (DDR init → SPL → OP-TEE) were captured over this UART [B logs; baud value = Rockchip BSP convention [C]]. Armbian's Forge1 boot script hard-codes the **kernel** console as `console=ttyS2,115200n8` (`config/bootscripts/boot-rk3506.cmd`, PR armbian/build#8619 [A]). Practical guidance: set your terminal to **1500000 8N1** for bootloader output / vendor images; if the Armbian kernel phase shows garbage after U-Boot, re-open the port at **115200 8N1** (or set `verbosity=7` and adjust `extraargs` in `/boot/armbianEnv.txt`). Flagged as the one unresolved parameter — see §6.

### 4.2 Default logins
- **Armbian** [A]: "For SSH, you need to login as **root** and use the password **1234**." First login forces a root password change and creation of a sudo user (docs show the full interactive transcript). Vendor ArmSoM images use **armsom/armsom** ("The default account/password of the official image is armsom/armsom" [A]).
- Headless is the **only** display mode: video out is "1 x MIPI DSI (2Lane 1.5Gbps)" — there is no HDMI on this board [A]. Armbian's first-boot auto-login applies to HDMI/serial; headless users go straight to SSH.

### 4.3 DHCP → find IP → SSH
- Armbian docs: "the first boot (with DHCP) can take up to two minutes with a class 10 SD card" [A].
- Both Ethernet ports DHCP out of the box, no overlay required [A]: the Banana Pi doc shows the vendor system bringing up `eth0`/`eth1` with `ip a` and getting `192.168.1.150/24` on eth1 via DHCP; the Armbian vendor kernel has `CONFIG_STMMAC_ETH` + `CONFIG_MOTORCOMM_PHY` built in.
- Find the IP from Windows: router's DHCP lease list, or PowerShell ARP scan:
  ```powershell
  ping 192.168.1.255        # broadcast ping on your subnet
  arp -a | findstr <subnet> # look for the new entry
  ```
  (A Forge1 user lost time with Angry-IP scanning before the vendor told them to read the IP from the serial console — the serial route is the reliable fallback [B].)
- SSH: `ssh root@<ip>` → password `1234` → do the first-login wizard (new root password, sudo user, locale/timezone).

### 4.4 armbian-config basics
Armbian docs: "the typical tool for all tasks is **armbian-config**" — typical tasks: "Set the default language and keyboard layout; Disable or enable root logins and/or SSH; Handle and configure system and firmware upgrades; Configure the network", plus one-click software (Netconfig, DevTools, Containers, …) [A]. Useful here:
- `armbian-config` → System → choose/verify serial console settings; Network → set static IP if you don't want DHCP.
- Updates: `apt update && apt upgrade` (two-part system: APT for userland, firmware packages via apt as well) [A].
- `armbian-install` (internal-storage installer): **not applicable on Forge1** (§3.2) — do not expect it to offer the 512 MB SPI NAND.

---

## 5. Gotchas (all verified)

1. **Power** [A]: Banana Pi spec: **12 V/2A** DC; ArmSoM spec: "DC IN 12V/1A - Typec 5V/2A". Any 12 V ≥1 A DC adapter works (12 V/2 A gives margin); **Type-C 5 V/2 A is an officially supported power input** (use a 5 V/2 A+ source when powering/erasing over USB-C). During Loader-switch/EraseAll operations the vendor recommends powering from Type-C only, 12 V unplugged [B].
2. **USB-C is power + programming only** [A] ("1 × Type C (power & Programming only)") — it is not a general device/host port. The only USB host port is the type-A USB 2.0. Serial needs the 40-pin header + USB-TTL dongle.
3. **Vendor Google-Drive images have no partition table** [B]: a BPI-Forge1 owner: "the IMG has no partition table… I've attempted to use balenaEtcher (which warns me the IMG has no partition table)" — those are Rockchip-format images: flash with **SDDiskTool "SD Boot"** mode (SD) or **RKDevTool** (NAND), never with Etcher/dd. **Armbian images from armbian.com are normal GPT images** and flash fine with Armbian Imager/Etcher-class tools.
4. **balenaEtcher on Windows: run as administrator** for the Armbian image per the vendor admin [B]; Armbian itself now recommends Armbian Imager and warns balenaEtcher caused corruption [A].
5. **GPT CRC messages at boot are cosmetic** [C]: U-Boot logs `GUID Partition Table Entry Array CRC is wrong … Repair the backup gpt table OK!` and continues (observed in the forum boot log). If boot continues, ignore it.
6. **Missing Rockchip driver = "no device found"** in RKDevTool [B] — install DriverAssistant first (§2.3); this exact failure was diagnosed in the vendor thread.
7. **armhf / 32-bit** [A]: Armbian's `rockchip` family builds with `ARCH=armhf`; the image list shows vendor-kernel-only (`KERNEL_TARGET="vendor"`), CSC tier. Use `ports.ubuntu.com`/Debian armhf repos (handled by the image), but expect some third-party binaries/repos to lack armhf builds; with 512 MB RAM add zram (the image ships `docker_optimizations=on` in its boot script) and avoid heavyweight software.
8. **Ethernet needs no overlays** [A]: both 100M ports (RMII + internal PHY) are enabled in the vendor kernel/DTS; DHCP on boot shown in vendor docs. Overlays (`/boot/dtb/rockchip/overlay`, prefix `rockchip`) are only for extra peripherals.
9. **Boot-order trap** — repeat of §1.4 because it bites everyone: if the board boots the old firmware instead of your new SD card, erase the NAND (Loader → EraseAll) first [B].
10. **Armbian images are rolling/CSC** [A] — pin a working build, and read the release notes before `apt upgrade` across major versions.

---

## 6. Unresolved / to-verify

- **RK3506 Boot ROM device priority** (the ROM's own order): no public TRM quote located (searched "RK3506 bootrom boot order", Rockchip TRM not directly accessible). The board-level behavior (SPL: MTD1 → MMC1; vendor procedure erases NAND before SD boot) makes the practical answer certain for this board, but the formal ROM order remains [C].
- **Exact serial console baud for the Armbian Forge1 image as shipped**: kernel console is coded `ttyS2,115200n8` [A], bootloader phases conventionally 1500000 [C]; no forum report pins the working combination on Armbian. Verify empirically on first boot (§4.1).
- **`armbian-install` presence on armhf/RK3506**: current BSP sbin listing has no `armbian-install` file (observed); the docs page still mentions it. Whether a functional `armbian-install` ships in the Forge1 image was not testable without booting an image.

## 7. Sources (all fetched 2026-11-02)

- https://docs.armsom.org/getting-start/flash-img — SDDiskTool SD-Boot flow, RKDevTool Maskrom/Loader steps (verbatim 6-step Maskrom procedure), MiniLoaderAll note, DriverAssistant install, upgrade_tool usage, default login armsom/armsom, Maskrom-vs-Loader explanation.
- https://docs.banana-pi.org/en/BPI-Forge1/BananaPi_BPI-Forge1 — specs (512 MB NAND, MIPI DSI only, 12V/2A, Maskrom key, Type-C PD & programming), UART pin table (GND 6 / TX 8 / RX 10), DHCP/eth0-eth1 `ip a` transcript, "MicroSD Boot: Write OS image to SD card via reader", flashing-methods summary.
- https://docs.armsom.org/armsom-forge1 — ArmSoM spec page: power "DC IN 12V/1A - Typec 5V/2A", "Type C (power & Programming only)", UART pin table (GND 6 / TX 8 / RX 10), Maskrom key, Buildroot official OS.
- https://docs.armbian.com/User-Guide_Getting-Started/ — Armbian Imager recommendation + balenaEtcher corruption warning, `.sha`/`.asc` verification with keys, "root"/"1234" first login, first-boot up to 2 min, armbian-config, `armbian-install` scenarios, Maskrom + rkdeveloptool internal-storage sequence (db/ef/wl/rd).
- https://www.armbian.com/boards/armsom-forge1 (same content as /forge1) — image list: Ubuntu 26.04 Minimal/Xfce, Debian 13 Minimal, vendor 6.1.172, rolling, build date Oct 23 2026, `./compile.sh BOARD=armsom-forge1 …`.
- https://docs.armbian.com/releases/25.11 — "Add rk3506 support and introduce new board armsom forge1" (armbian/build#8619), rk3506 DTS/DTB PRs, "add rk3506 ddr and tee blobs" (armbian/rkbin#39).
- https://github.com/armbian/build/pull/8619 (diff) — `config/boards/armsom-forge1.csc`, `config/bootscripts/boot-rk3506.cmd` (`console=ttyS2,115200n8`), `config/sources/families/rockchip.conf` rk3506 block (`ARCH=armhf`, `SERIALCON=ttyS2`, `OFFSET=16`, DDR/TEE blobs, kwiboo u-boot rk3506 branch).
- https://github.com/armbian/build/blob/main/config/boards/armsom-forge1.csc — current state: `BOOTCONFIG="forge1-rk3506j_defconfig"`, `BOOT_FDT_FILE="rk3506j-armsom-forge1.dtb"`, `BOOT_SOC="rk3506b"`, `KERNEL_TARGET="vendor"`, `IMAGE_PARTITION_TABLE="gpt"`.
- https://forum.armsom.org/t/forge1-sd/364 ("Forge1从SD卡启动的问题", 21 posts, Mar–Aug 2026) — post 1 boot log (`SPI Nand ID ef aa 23`, `Trying to boot from MTD1` → `MMC1`, GPT CRC repair, Invalid dtb); post 2 vendor procedure (RKDevTool Loader → EraseAll → SD_Firmware_Tool "SD Boot" → success; balenaEtcher as admin for Armbian); posts 8–17 RKDevTool v3.30 details + missing-driver root cause; post 12 unplug 12 V / power via Type-C; posts 18–21 green-LED/serial-IP debugging.
- https://forum.banana-pi.org/t/banana-pi-bpi-forge1-image-issue-no-partition-table/27289 — "the IMG has no partition table… balenaEtcher (which warns me the IMG has no partition table)".
- https://github.com/markbirss/rk3506-ubuntu/releases — community Ubuntu 24.04 armhf images for RK3506 boards incl. ArmSoM Forge1 (alternative, adb-based tooling).
- https://github.com/armbian/build/tree/main/packages/bsp/common/usr/sbin — current listing (no `armbian-install`).

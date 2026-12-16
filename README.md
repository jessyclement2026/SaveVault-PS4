# SaveVault PS4

<p align="center">
  <img src="icon0.png" alt="SaveVault PS4" width="180">
</p>

**SaveVault PS4** (`TITLE_ID: SAVV00001`) is a **100% free**, self-contained local, USB, and cloud save backup manager for jailbroken PlayStation 4 consoles. Bundle multiple game saves into ZIP archives and store them on your internal PS4 drive, an external FAT32/exFAT USB stick, or your hardware-bound cloud slot—without needing a PC.

## Screenshots

<p align="center">
  <img src="1.png" alt="Screenshot 1" width="48%">
  <img src="2.png" alt="Screenshot 2" width="48%">
</p>
<p align="center">
  <img src="3.png" alt="Screenshot 3" width="48%">
  <img src="4.png" alt="Screenshot 4" width="48%">
</p>
<p align="center">
  <img src="5.png" alt="Screenshot 5" width="48%">
  <img src="6.png" alt="Screenshot 6" width="48%">
</p>
<p align="center">
  <img src="7.png" alt="Screenshot 7" width="48%">
  <img src="8.png" alt="Screenshot 8" width="48%">
</p>
<p align="center">
  <img src="9.png" alt="Screenshot 9" width="48%">
  <img src="10.png" alt="Screenshot 10" width="48%">
</p>

## What's New in v1.16
* **Community Support & Sponsor Space:** Added built-in support options to help keep the Cloud backup server 100% free for everyone, along with dedicated advertisement spots for creators, developers, and businesses to promote their websites, social media, and services.

## What's New in v1.15
* **USB Drive Save Backup & Restore:** Export single or multi-game save ZIP archives directly to `/mnt/usbX/SaveVault/` and browse/restore any `.zip` archive from your USB drive with an in-app D-Pad file picker.
* **3-Way Storage Mode Cycling (`[L1]`):** Press `[L1]` in the Saves or Restore menus to switch seamlessly between **Cloud Slot**, **Local HDD**, and **USB Drive** modes, with live USB mount detection and free-space monitoring on the Status screen.

## What's New in v1.14
* **Now 100% Free:** SaveVault PS4 is now completely free for everyone—every console gets **unlimited** Local HDD backups and a **5 MB** daily Cloud slot out of the box.
* **Automatic In-App GitHub Updater:** Checks GitHub Releases on launch, prompts with **`[X]` Install / `[O]` Skip**, downloads the latest `.pkg` over modern TLS (`libcurl` + MbedTLS), and runs a detached BinLoader helper to update cleanly without USB drives.
* **Refreshed Titanium Vault UI & About Screen:** Clean 1080p interface with live version header badge, streamlined storage status display, and a dedicated **`[RIGHT] About`** screen.
* **NIC MAC Hardware Fingerprint (`sceNetGetMacAddress`):** Generates a unique SHA-256 console ID from your PS4's network MAC address so every console gets a strictly isolated cloud slot.

## Core Features
* **Multi-Save ZIP Archives:** Select multiple game saves (`[X]` to toggle or `[SQUARE]` to Select All) and compress them into a single ZIP archive—**unlimited** size in Local HDD and USB modes, or up to **5 MB** in Cloud mode.
* **USB ZIP Export & In-App Browser:** Automatically detects mounted USB drives (`/mnt/usb0`–`/mnt/usb7`), exports timestamped ZIP archives to `/mnt/usbX/SaveVault/`, and lets you scroll through `.zip` files on USB to restore them anytime.
* **Instant Storage Switching:** Press `[L1]` anytime to cycle between **Cloud Slot**, **Local HDD** (`/data/SaveVault/backups/`), and **USB Drive** (`/mnt/usbX/SaveVault/`).
* **Automatic Title Detection & Storage Monitor:** Reads real game names from `param.sfo`, displays live PS4 internal and USB free disk space (`KB` / `MB` / `GB`), and tracks cloud slot status.
* **Native Synth Audio & SFX:** Built-in synthesized background music (`[OPTIONS]` to mute) and tactile controller sound effects.

## Storage Modes
* **Local HDD Storage:** Unlimited multi-game ZIP backups and restores at `/data/SaveVault/backups/`, constrained only by free PS4 internal space, with zero cooldowns.
* **USB Drive Storage:** Unlimited multi-game ZIP exports and restores at `/mnt/usbX/SaveVault/` (supports FAT32 and exFAT drives; use exFAT for single archives larger than 4 GB).
* **Cloud Slot:** 1 multi-game archive slot, **5 MB** max ZIP size, 1 backup and 1 restore every 24 hours, 14-day retention.

## Keeping the Cloud Free & Advertising
To keep the SaveVault Cloud server running 100% free of charge for all users, v1.16 introduces built-in support options and ad placements. If you would like to help cover server hosting costs or promote your website, social media channels, or services directly to the PS4 homebrew community, check the sponsor section inside the app or reach out to `savevault@atomicmail.io` to claim an ad slot.

## Controls
* **`[LEFT]`** — Open **Status** (local backup, USB drive, cloud slot, and free PS4 storage)
* **`[UP]`** — Open **Saves** menu (or move up in game / USB ZIP list)
* **`[DOWN]`** — Open **Restore** menu (or move down in game / USB ZIP list)
* **`[RIGHT]`** — Open **About** screen (from Home/Status)
* **`[L1]`** — Cycle between **Cloud Slot**, **Local HDD**, and **USB Drive** modes
* **`[X]`** — Toggle save selection or install an available update
* **`[SQUARE]`** — Select or deselect all saves (auto-capped to the active storage limit)
* **`[TRIANGLE]`** — Pack and save/export/upload the selected backup archive
* **`[R1]`** — Restore saves from the active storage mode (or selected USB `.zip`)
* **`[CIRCLE]`** — Return to Home Status or skip an update prompt
* **`[OPTIONS]`** — Mute or unmute background audio

## Installation
1. Download **`IV0000-SAVV00001_00-SAVEVAULT0000000.pkg`** from the [Releases](../../releases) page.
2. Install it via **GoldHEN -> Package Installer** *(keep **BinLoader Server** enabled in GoldHEN Settings so future in-app updates work automatically)*.
3. Launch **SaveVault** from the PS4 home screen.

> **PS4 Save Encryption Note:** Saves in `/user/home/<userId>/savedata/` are bound to the local `account_id` that created them. Restoring on the same profile works immediately; when transferring across profiles or consoles, match the offline `account_id` first (e.g., via Apollo Save Tool).

## Bug Reports & Feature Requests
Have an idea for a new feature or ran into an issue on your PS4? Feedback and suggestions are always welcome!
* **Open an Issue:** Submit bug reports, compatibility notes, or feature requests anytime on the [GitHub Issues](../../issues) tab.
* **Helpful Details to Include:** When reporting a bug, please mention your **PS4 firmware version**, **GoldHEN version**, and the affected game's **`TITLE_ID`** (e.g., `CUSA00000`).

## Credits & Acknowledgments
* Built with the [OpenOrbis PS4 Toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain) — thanks to the OpenOrbis Team for open PS4 homebrew tools.
* Sandbox escape powered by [ps4-libjbc](https://github.com/sleirsgoevy/ps4-libjbc) by sleirsgoevy.
* **Developer:** [@cutiefly](https://jessyclement2026.github.io/cutiefly/)
* **Support & Advertising:** savevault@atomicmail.io


## Support / Donations

If **SaveVault** helped you back up and protect your game saves and you'd like to keep the cloud server free or support further PS4 homebrew development:

- **Bitcoin (BTC):** `bc1qt9wxjtq6th3nxmkwg5pa8jhskrn29z6zd7nvum`

Starring the repository (⭐) or sharing test results on other PS4 firmwares also helps a lot!

## License — All Rights Reserved
Copyright &copy; 2026 **@cutiefly**. All Rights Reserved.

This software, its binaries, assets, and source code are proprietary. Permission is granted solely to download and run the official `.pkg` release on your personal PlayStation 4 console. **Copying, modifying, decompiling, reverse-engineering, or redistributing any part of this software without explicit written permission from the author is prohibited.**

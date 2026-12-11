# SaveVault PS4

<p align="center">
  <img src="icon0.png" alt="SaveVault PS4" width="180">
</p>

**SaveVault PS4** (`TITLE_ID: SAVV00001`) is a standalone save manager for jailbroken PlayStation 4 consoles. Archive game saves to your isolated cloud slot or local console storage and restore them anytime without a PC or USB drive.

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
<p align="center">
  <img src="11.png" alt="Screenshot 11" width="48%">
  <img src="12.png" alt="Screenshot 12" width="48%">
</p>

## What's New in v1.13
* **Automatic In-App GitHub Updater:** Checks GitHub Releases on startup, prompts with **`[X]` Install / `[O]` Skip**, downloads the newest `.pkg` via `libcurl` + MbedTLS, and launches a detached BinLoader helper to replace the app cleanly without USB transfers.
* **Titanium Vault UI & Live Version Header:** Refreshed 1080p visuals with gunmetal steel plates, machined bevels, champagne-gold trim, cyan accents, and a live `v1.13` header badge.
* **NIC MAC Hardware Fingerprint (`sceNetGetMacAddress`):** Generates a unique SHA-256 console ID from your PS4's network MAC address so every console gets a strictly isolated cloud slot.
* **Synced Pro Cooldowns & Quotas:** Aligns daily upload (`1 / 24h`) and restore (`3 / 24h`) timers with the backend so newly activated 30-day Pro accounts unlock right away.

## Core Features
* **Multi-Save ZIP Archives:** Pick multiple save folders (`[X]` to toggle or `[SQUARE]` to Select All) and compress them into a single ZIP up to **10 MB** (Free) or **25 MB** (Pro).
* **Offline Local HDD Mode:** Press `[L1]` in the Saves or Restore menu to manage unlimited local archives inside `/data/SaveVault/backups/` with zero cooldowns.
* **Automatic Title Detection & Storage Monitor:** Reads real game names from `param.sfo`, displays free PS4 disk space (`KB` / `MB` / `GB`), and tracks active cooldown timers.
* **Native Audio & QR Pro Activation:** Includes synthesized chiptune music (`[OPTIONS]` to mute), controller sound effects, and an on-screen QR code for mobile Bitcoin activation.

## Plan Comparison
* **Free Tier:** 1 multi-game cloud slot, **10 MB** max ZIP size, 1 backup / 1 restore per 7 days, 14-day cloud retention.
* **Pro Tier (30 Days):** 1 multi-game cloud slot, **25 MB** max ZIP size, 1 backup / 3 restores every 24 hours, 30-day cloud retention.
* **Local HDD Storage:** Unlimited backups and restores constrained only by free PS4 internal space.

## Controls
* **`[LEFT]`** — Open **Status** (plan tier, slot usage, and free console storage)
* **`[UP]`** — Open **Saves** menu (or move up in list)
* **`[DOWN]`** — Open **Restore** menu (or move down in list)
* **`[RIGHT]`** — Open **Pro Upgrade** (QR code & `tx_hash` entry)
* **`[X]`** — Toggle save selection, submit `tx_hash`, or install an available update
* **`[SQUARE]`** — Select or deselect all saves (auto-capped to your cloud size limit)
* **`[TRIANGLE]`** — Pack and upload/save the selected backup archive
* **`[L1]`** — Switch between **Cloud Slot** and **Local HDD** mode
* **`[R1]`** — Restore saves from the active storage mode
* **`[CIRCLE]`** — Return to Home Status or skip an update prompt
* **`[OPTIONS]`** — Mute or unmute background audio

## Installation
1. Download **`IV0000-SAVV00001_00-SAVEVAULT0000000.pkg`** from the [Releases](../../releases) page.
2. Install it via **GoldHEN -> Package Installer** *(keep **BinLoader Server** enabled in GoldHEN Settings so future in-app updates work automatically)*.
3. Launch **SaveVault** from the PS4 home screen while online.

> **PS4 Save Encryption Note:** Saves in `/user/home/<userId>/savedata/` are bound to the local `account_id` that created them. Restoring on the same profile works immediately; when transferring across profiles or consoles, match the offline `account_id` first (e.g., via Apollo Save Tool).

## Bug Reports & Feature Requests
Have an idea for a new feature or ran into an issue on your PS4? Feedback and suggestions are always welcome!
* **Open an Issue:** Submit bug reports, compatibility notes, or feature requests anytime on the [GitHub Issues](../../issues) tab.
* **Helpful Details to Include:** When reporting a bug, please mention your **PS4 firmware version**, **GoldHEN version**, and the affected game's **`TITLE_ID`** (e.g., `CUSA00000`).

## Credits & Acknowledgments
* Built with the [OpenOrbis PS4 Toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain) — thanks to the OpenOrbis Team for open PS4 homebrew tools.
* Sandbox escape powered by [ps4-libjbc](https://github.com/sleirsgoevy/ps4-libjbc) by sleirsgoevy.
* **Developer:** [@cutiefly](https://jessyclement2026.github.io/cutiefly/)
* **Support:** savevault@atomicmail.io

## License — All Rights Reserved
Copyright &copy; 2026 **@cutiefly**. All Rights Reserved.

This software, its binaries, assets, and source code are proprietary. Permission is granted solely to download and run the official `.pkg` release on your personal PlayStation 4 console. **Copying, modifying, decompiling, reverse-engineering, or redistributing any part of this software without explicit written permission from the author is prohibited.**

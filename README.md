# SaveVault PS4

<p align="center">
  <img src="icon0.png" alt="SaveVault PS4" width="180">
</p>

**SaveVault PS4** is a self-contained cloud save backup and restore utility for jailbroken PlayStation 4 consoles. Back up your game saves directly from your console to a dedicated cloud slot and restore them anytime—without needing a USB drive or PC.

## Features
* **Direct Cloud Backup & Restore:** Scans your local PS4 savedata (`/user/home/<userId>/savedata/`), resolves real game titles from `param.sfo`, compresses the selected save into a ZIP archive, and uploads it directly over HTTPS.
* **Hardware-Bound Console Slot:** Automatically binds your cloud slot to your console's unique hardware identifier—no username, email, or password required.
* **Zero External Dependencies:** Built natively in C/C++ with custom 2D UI rendering, real-time synthesized background music & controller sound effects, and an integrated QR code activation flow.
* **Mobile-Friendly Pro Upgrade:** Scan the on-screen QR code with your phone to copy the deposit address and submit your Bitcoin transaction ID effortlessly.

## Tiers & Limits

| Feature | Free Tier | Pro Tier (30 Days) |
| :--- | :--- | :--- |
| **Cloud Save Slot** | 1 Game Save Slot | 1 Game Save Slot |
| **Max Archive Size** | **10 MB** | **25 MB** |
| **Backup Cooldown** | 1 backup every 7 days | 1 backup every 24 hours |
| **Restore Limit** | 1 restore every 7 days | 3 restores every 24 hours |
| **Cloud Retention** | 14 days | 30 days |

## Controller Controls
* **`[UP / DOWN]`** — Browse and select a local PS4 game save
* **`[TRIANGLE]`** — Compress and upload the selected game save to your cloud slot
* **`[SQUARE]`** — Download and restore your cloud backup to your PS4
* **`[X]`** — Refresh account status and tier details
* **`[CIRCLE]`** — Display QR code to upgrade to Pro (or press `[CIRCLE]` again to enter `tx_hash` manually)
* **`[OPTIONS]`** — Mute or unmute background music

## Installation
1. Download **`SaveVault_PS4_v1.00.pkg`** (`SAVV00001`) from the [Releases](../../releases) page.
2. Copy the `.pkg` to a USB drive (or send it via Remote Package Installer) and install it via **GoldHEN -> Package Installer**.
3. Launch **SaveVault** from your PS4 home screen while connected to the internet.

> **Note on PS4 Save Encryption:** PS4 saves inside `/user/home/<userId>/savedata/` are tied to the local Account ID (`account_id`) of the profile that created them. Restoring saves onto the same user profile works immediately; if moving to a fresh profile or console, ensure your offline `account_id` matches (e.g., via Apollo Save Tool).

## Credits & Acknowledgments
* Built with the **[OpenOrbis PS4 Toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain)** — special thanks to the **OpenOrbis Team** (Specter, CrazyVoid, maxton, Kiwidog, IDC, flatz, and all contributors) for making open PS4 homebrew development possible without official SDK tools.
* **Developer:** [@cutiefly](https://jessyclement2026.github.io/cutiefly/)
* **Support:** savevault@atomicmail.io

## License — All Rights Reserved
Copyright &copy; 2026 **@cutiefly**. All Rights Reserved.

This software and its associated binaries, assets, and underlying source code are proprietary. You are granted permission solely to download and run the official `.pkg` release on your personal PlayStation 4 console. **You may not copy, modify, decompile, reverse-engineer, redistribute, or use any part of this code or software in your own projects without explicit written permission from the author.**

# SaveVault PS4

<p align="center">
  <img src="icon0.png" alt="SaveVault PS4" width="180">
</p>

**SaveVault PS4** is a self-contained cloud and local save backup and restore utility for jailbroken PlayStation 4 consoles. Back up your game saves directly from your console to a dedicated cloud slot or local PS4 storage and restore them anytime—without needing a USB drive or PC.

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

## NEW!
* **Multi-Save Archive Bundling:** Select multiple game save folders at once (`[X]` to toggle individually or `[SQUARE]` to Select All) and pack them together into a single ZIP archive up to your tier's storage limit (**10 MB** Free / **25 MB** Pro).
* **Local HDD Backup & Restore:** Switch anytime between Cloud Slot and Local HDD mode (`[L1]`) to create and restore unlimited offline save archives directly on `/data/SaveVault/backups/` with zero cooldowns.
* **Smart Cooldown & PS4 Storage Tracking:** Displays live PS4 internal free storage (`KB` / `MB` / `GB`), tracks active cloud backup cooldown timers, and disables selection/uploads while on cooldown.
* **Redesigned 4-Way D-Pad Navigation:** Dedicated D-Pad menus (`Status`, `Saves`, `Restore`, `Pro`) with `[X]` selection and `[CIRCLE]` back-to-home navigation.

## Features
* **Direct Cloud & Local Backup & Restore:** Scans your local PS4 savedata (`/user/home/<userId>/savedata/`), resolves real game titles from `param.sfo`, compresses selected saves into a ZIP archive, and uploads over HTTPS or saves locally to `/data/SaveVault/backups/`.
* **Hardware-Bound Console Slot:** Automatically binds your cloud slot to your console's unique hardware identifier—no username, email, or password required.
* **Zero External Dependencies:** Built natively in C/C++ with custom 2D UI rendering, real-time synthesized background music & controller sound effects, and an integrated QR code activation flow.
* **Mobile-Friendly Pro Upgrade:** Scan the on-screen QR code with your phone to copy the deposit address and submit your Bitcoin transaction ID effortlessly.

## Tiers & Limits

| Feature | Free Tier | Pro Tier (30 Days) |
| :--- | :--- | :--- |
| **Cloud Save Slot** | 1 Multi-Game Archive Slot | 1 Multi-Game Archive Slot |
| **Max Archive Size** | **10 MB** | **25 MB** |
| **Backup Cooldown** | 1 backup every 7 days | 1 backup every 24 hours |
| **Restore Limit** | 1 restore every 7 days | 3 restores every 24 hours |
| **Cloud Retention** | 14 days | 30 days |
| **Local HDD Backup** | Unlimited (Free PS4 space) | Unlimited (Free PS4 space) |

## Controller Controls
* **`[LEFT]`** — Open **Status** (account plan, cloud slot info, and PS4 free storage)
* **`[UP]`** — Open **Saves** menu (or scroll up inside the save list)
* **`[DOWN]`** — Open **Restore** menu (or scroll down inside the save list)
* **`[RIGHT]`** — Open **Upgrade Pro** (QR code & Bitcoin `tx_hash` activation)
* **`[X]`** — Select / check game saves in the Saves list (or enter `tx_hash` on the Pro screen)
* **`[SQUARE]`** — Select All / Deselect All save folders in the Saves list (auto-fits within Cloud tier limit)
* **`[TRIANGLE]`** — Compress and create backup archive (Cloud or Local HDD)
* **`[L1]`** — Toggle between **Cloud Slot** and **Local HDD** mode (inside Saves & Restore menus)
* **`[R1]`** — Restore saves from the active mode (inside Restore menu)
* **`[CIRCLE]`** — Back / Return to Home Status screen from any menu
* **`[OPTIONS]`** — Mute or unmute background music

## Installation
1. Download **`SaveVault_PS4_v1.00.pkg`** (`SAVV00001`) from the [Releases](../../releases) page.
2. Copy the `.pkg` to a USB drive (or send it via Remote Package Installer) and install it via **GoldHEN -> Package Installer**.
3. Launch **SaveVault** from your PS4 home screen while connected to the internet.

> **Note on PS4 Save Encryption:** PS4 saves inside `/user/home/<userId>/savedata/` are tied to the local Account ID (`account_id`) of the profile that created them. Restoring saves onto the same user profile works immediately; if moving to a fresh profile or console, ensure your offline `account_id` matches (e.g., via Apollo Save Tool).

## Credits & Acknowledgments
* Built with the **[OpenOrbis PS4 Toolchain]([https://github.com](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain))** — special thanks to the **OpenOrbis Team** (Specter, CrazyVoid, maxton, Kiwidog, IDC, flatz, and all contributors) for making open PS4 homebrew development possible without official SDK tools.
* Sandbox escape powered by **[ps4-libjbc](https://github.com/sleirsgoevy/ps4-libjbc)** by **[sleirsgoevy](https://github.com/sleirsgoevy/ps4-libjbc)**.
* **Developer:** [@cutiefly]([https://github.io](https://jessyclement2026.github.io/cutiefly/))
* **Support:** savevault@atomicmail.io

## License — All Rights Reserved
Copyright &copy; 2026 **@cutiefly**. All Rights Reserved.

This software and its associated binaries, assets, and underlying source code are proprietary. You are granted permission solely to download and run the official `.pkg` release on your personal PlayStation 4 console. **You may not copy, modify, decompile, reverse-engineer, redistribute, or use any part of this code or software in your own projects without explicit written permission from the author.**

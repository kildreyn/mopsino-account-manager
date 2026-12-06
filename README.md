<div align="center">

<img src="docs/banner.gif" alt="Mopsino Account Manager" width="100%">

# 🐶 Mopsino Account Manager

**Roblox multi-account manager, tracker and automation toolkit for Windows and Linux.**

[![Release](https://img.shields.io/github/v/release/kildreyn/mopsino-account-manager?style=flat-square&label=release&color=ef4444)](https://github.com/kildreyn/mopsino-account-manager/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/kildreyn/mopsino-account-manager/total?style=flat-square&label=downloads&color=22c55e)](https://github.com/kildreyn/mopsino-account-manager/releases)
[![Windows](https://img.shields.io/badge/OS-Windows-0078D4?style=flat-square&logo=windows11&logoColor=white)](https://github.com/kildreyn/mopsino-account-manager/releases/latest)
[![Linux](https://img.shields.io/badge/OS-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](#linux)
[![Auto Update](https://img.shields.io/badge/updates-automatic-8b5cf6?style=flat-square)](https://github.com/kildreyn/mopsino-account-manager/releases)

<p align="center">
  <a href="https://github.com/kildreyn/mopsino-account-manager/releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD%20LATEST%20SETUP-Windows-2ea44f?style=for-the-badge&logo=windows11&logoColor=white" alt="Download latest Mopsino Account Manager Setup">
  </a>
  &nbsp;
  <a href="https://discord.gg/WzkhS8VPCN">
    <img src="https://img.shields.io/badge/JOIN%20MOPSINO%20DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Mopsino Discord">
  </a>
</p>

<p align="center"><b>Direct installer download — no scrolling through release notes.</b></p>

</div>

---

> [!IMPORTANT]
> **Official Mopsino downloads are published only in this repository.**
>
> Download the installer from **Releases**. Do not download repacked builds from random mirrors or third-party links.

## Mopsino Account Manager

Mopsino Account Manager is a desktop application for Windows and Linux that runs many Roblox accounts from one place.

It combines multi-account launching, a 24/7 farm that brings accounts back into the game by itself, a tracker fed by script webhooks or by Roblox's own log, resource control, Discord control from your phone and in-app updates.

### Accounts

- **All accounts in one window** — cards, compact rows or groups; search by name or ID; online / in game / needs login / banned.
- **Import** — Roblox cookies or a `username:password` list; Mopsino signs in one by one with the fields filled in.
- **Account checker** — session, Robux, Premium, account age and friends, with sorting and a Robux total.
- **Copy look** — put one account's outfit, body colours and scales on the selected accounts.
- **Program password** — asked on start and after "Lock now".

### Launching

- **Multi-launch** — many accounts into a game, a VIP server or the emptiest server; multi-instance is built in.
- **Groups with their own game** — a group remembers its game and launch profile; "Launch group" starts it in one click.
- **Launch profiles** — delay, FPS, RAM limit, CPU priority and CPU cores per client.
- **Windows and anti-AFK** — windows stacked in columns, account name in the title, anti-AFK so nobody is kicked after 20 minutes.

### Performance

- **FPS 5–360 and graphics level** — the cap is held until every new client has read it, so even 10 FPS works.
- **Memory Lab** — presets (Max alts, Balanced), a CPU limit for background clients, automatic RAM cleanup and a RAM chart.
- **Cleanup** — frozen windows, ghost processes and leftover crash handlers are closed automatically.
- **Roblox version manager** — current, upcoming and previous builds (RDD built in).

### 24/7 farm (PRO)

- **Auto-Reconnect** — after a disconnect, error 256/277, a frozen window or an endless loading screen, back to the same server.
- **Watcher rules and custom errors** — choose what happens on a disconnect, a leave, a freeze or an error text from the log; accounts that rejoin too often are quarantined.
- **Farm watchdog** — restart when a script goes silent or RAM stays high; rotate accounts when one reaches the farm goal.
- **Schedules** — start and stop at set times, then sleep or shut down the PC.

### Tracker (PRO)

- **Script tracker** — local webhook for farm scripts (Tekkit and others): gems, gold, levels, drops and ban status per account.
- **Tracker without a script** — every game your accounts play gets a folder built from the Roblox log: time in game, sessions, disconnects, who is in game now.
- **Log events** — pick a line the game writes to the log, name it, count it per account and get notified.
- **Discord** — rare drop cards, pings by rarity, a daily summary, and `/farm` / `/tracker` to start groups, restart accounts and screenshot any window from your phone.

### Also

- **Linux** — Roblox through Sober, several accounts at once, installed with pacman or as an AppImage.
- **16 themes** — plain and animated, custom background and colours, the Mopsik pug theme and a floating menu.
- **Discord status** — "Mopsino · In game: N accounts" on your profile.
- **Automatic updates** — new versions download and install from GitHub Releases.

## Installation

1. Open the **Latest Release**.
2. Download `MopsinoAccountManager-Setup-x.x.x.exe`.
3. Run the installer.
4. Launch **Mopsino Account Manager** from the desktop or Start Menu.

## Linux

On Linux, Mopsino starts Roblox through [Sober](https://sober.vinegarhq.org) (Flatpak). Every account gets its own profile and its own network sandbox, so several accounts run at once. Wine does not work: Roblox's anti-cheat blocks the Windows client under Wine.

**Arch Linux, Manjaro, EndeavourOS, CachyOS** — add the Mopsino repository once:

```bash
printf '\n[mopsino]\nSigLevel = Optional TrustAll\nServer = https://github.com/kildreyn/mopsino-account-manager/releases/latest/download\n' | sudo tee -a /etc/pacman.conf
```

Then install, and update later with `sudo pacman -Syu`:

```bash
sudo pacman -Sy mopsino
```

Mopsino appears in the applications menu. Then: **Settings → Roblox → Linux runtime → Install Sober**, open Sober once so it downloads Roblox, and launch your accounts from Mopsino.

**Other distributions** — download `Mopsino-x.x.x-x86_64.AppImage` from the latest release, `chmod +x` it and run it. Install `flatpak` and `passt` (for `pasta`) from your package manager. The AppImage updates itself.

### Updates

Mopsino has a built-in updater. When a newer version is available, the application can show release notes, download the update and install it after restart.

You normally do **not** need to download every new version manually.

## Tracker webhook

No script? The tracker also builds a folder for every game from the Roblox log by itself. For scripts that support a custom webhook URL, use the local Mopsino receiver:

```text
http://localhost:3217/mopsino
```

Mopsino can parse account stats, safety/ban status, rewards and drops, then optionally forward the original webhook to Discord.

## Safety

**[Privacy & Security](PRIVACY.md)** — what Mopsino stores, where it connects, what it never collects, and how to verify your download (SHA-256, VirusTotal, GitHub build attestation).

Mopsino stores sensitive account/session data locally. Never share your Roblox session cookies, authentication tickets, license secrets or private configuration files with other people.

> [!NOTE]
> Mopsino Account Manager is an independent project and is not affiliated with Roblox Corporation.

## Links

- **Download setup:** https://github.com/kildreyn/mopsino-account-manager/releases/latest
- **Latest release:** https://github.com/kildreyn/mopsino-account-manager/releases/latest
- **All releases:** https://github.com/kildreyn/mopsino-account-manager/releases
- **Discord:** https://discord.gg/WzkhS8VPCN

---

<div align="center">

**Mopsino Account Manager**

Built for a cleaner multi-account Roblox workflow.

</div>

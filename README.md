# Oulim Player

**Your videos, on any device.**

Clips on your phone, movies on your NAS, series collected on your PC — one app plays them all on phone, tablet, TV and desktop.

This repository hosts the **Windows and macOS installers** and the **NAS compose file** of Oulim Player. It contains no source code.

🌐 [Homepage](https://oulim.app/en/) &nbsp;·&nbsp; [한국어](README.ko.md)

## Download

| Platform | File or store | |
|---|---|---|
| Windows 10 / 11 (64-bit) | `OulimPlayer-windows-x64.msi` | [Download the latest](https://github.com/Raonworks2026/OulimPlayer/releases/latest/download/OulimPlayer-windows-x64.msi) |
| macOS | `OulimPlayer-macos.dmg` | [Download the latest](https://github.com/Raonworks2026/OulimPlayer/releases/latest/download/OulimPlayer-macos.dmg) |
| NAS (Docker · x64 · ARM64) | `nas/compose.yaml` | [Download](nas/compose.yaml) |
| Android phone · tablet | Google Play | [Get it on Google Play](https://oulim.app/dl/android) |
| iPhone · iPad · Apple TV | App Store | [Get it on the App Store](https://oulim.app/dl/ios/us) |
| Android TV | Google Play | Coming soon |

All versions and release notes: [Releases](https://github.com/Raonworks2026/OulimPlayer/releases)

## What it does

- **Plays almost anything** — opens with your device's decoder first; if that fails, it switches to FFmpeg and keeps playing from the same spot.
- **One library** — folders from this PC, your NAS and other PCs, sorted into movies, series and music, with posters and Continue watching.
- **Straight from your NAS** — SMB, SFTP, WebDAV and DLNA, played directly. No downloading, no transcoding.
- **Your PC as a NAS** — leave Oulim Player running and your phone and TV can watch this PC's videos, even away from home, with no relay server.
- **Runs on your NAS** — install Oulim Player NAS on a NAS that runs Docker, and it organizes your videos and streams them to your phone and TV with no PC left on.
- **Your history stays yours** — watch history, resume points and NAS passwords stay on this device. No account, no cloud, no analytics.

## Install

### Windows

1. Download `OulimPlayer-windows-x64.msi` and run it.
2. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**.
   The installer is not code-signed yet, so SmartScreen does not recognise it.
3. On first launch, pick the folders you want in your library. To let your phone or TV watch this PC, turn on the media server and allow Oulim Player on **Private networks** when the Windows Firewall asks.

### macOS

1. Download `OulimPlayer-macos.dmg` and open it.
2. Drag **Oulim Player** into **Applications** and open it from there. The app is notarized by Apple.
3. On first launch, pick the folders you want in your library. To let your phone or TV watch this Mac, turn on the media server and allow it when macOS asks about incoming connections or the local network.

### NAS (Docker)

Download `nas/compose.yaml`, change the two marked lines (your NAS user id and your video storage), and run it with Container Manager, Container Station or `docker compose`.
We keep extending support to more NAS models — if something doesn't work on yours, tell us with **Report a problem** in the admin page.
Step-by-step instructions are in the guide [Install Oulim on a NAS](https://oulim.app/en/guides/nas/). If the container can't read your folders, see [Fixing NAS Docker permission problems](https://oulim.app/en/guides/nas-permissions/).

To watch, install Oulim Player on your phone, tablet or TV — [Google Play](https://oulim.app/dl/android) · [App Store](https://oulim.app/dl/ios/us) — and register it with the NAS from the app.
More: [Homepage](https://oulim.app/en/) · [All guides](https://oulim.app/en/guides/)

### Updates

Oulim Player for desktop checks once a day whether a newer version is out — it asks only for the latest version number and sends no device information. If there is one, it shows a card in **Notifications**. When you choose **Update**, it downloads the installer from the release here, checks its signature, installs it and restarts — your settings, devices and library stay. It never updates unless you choose to, and you can turn the check off with **Settings › Privacy & lock › Check for updates automatically**.

Oulim Player NAS doesn't update itself either. When a new version is out, its admin page tells you and shows how to update on your NAS.

## Guides

Step-by-step guides with pictures are on the homepage — [All guides](https://oulim.app/en/guides/).

- [Getting started](https://oulim.app/en/guides/start/)
- [Use your PC as a NAS](https://oulim.app/en/guides/pc-nas/)
- [NAS and network connections](https://oulim.app/en/guides/network/)
- [Install Oulim on a NAS](https://oulim.app/en/guides/nas/)
- [Move files and settings between devices](https://oulim.app/en/guides/transfer/)
- [Playback controls](https://oulim.app/en/guides/playback/)

## Free and Pro

Oulim Player is free to use. Pro adds more — see the homepage for what is included.
Pro is bought separately on each platform. A Pro phone, tablet or TV that you have registered with your PC can also unlock Pro on that PC.

## Questions and problems

- **Something went wrong?** In the app, open **Settings › About & Pro › Help › Report a problem**. On a NAS, use **Report a problem** at the bottom left of the admin page. Nothing is sent until you press Send, and personal details such as addresses and paths are masked.
- **Questions and ideas?** Open an issue here: [New issue](https://github.com/Raonworks2026/OulimPlayer/issues/new/choose) (bug report or feature request). For app errors, **Report a problem** in the app is faster because logs are included.

## Open source

Oulim Player uses [FFmpeg](https://ffmpeg.org) under the LGPL v2.1. Each release includes `ffmpeg-<version>-source.tar.xz` — the FFmpeg source and build settings we used. The full list of open-source licenses is in the app under **Settings › About & Pro › Open-source licenses**.

---

© 2026 Raonworks

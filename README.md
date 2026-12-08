# Plykko Player

A minimal audio and video player for Windows. No ads, no accounts, no tracking.

This repository only holds the **installers and release notes**. Download the latest version from the [Releases page](https://github.com/VexxTools/plykko-player-releases/releases/latest).

## Install

1. On the [latest release](https://github.com/VexxTools/plykko-player-releases/releases/latest), download `PlykkoPlayer-Setup-<version>.exe` (under **Assets**).
2. Run it. Windows may show **"Windows protected your PC"** because the installer isn't code-signed yet. Click **More info**, then **Run anyway**.
3. Follow the installer. No admin rights or internet connection are needed to install.

Requires 64-bit Windows 10 or 11.

To make Plykko Player open your music and videos by default: **Settings → Apps → Default apps → Plykko Player**.

## Updates

Plykko Player checks this page once when it starts and offers new versions in the app. The download is checked against its SHA-256 before it runs. You can turn the check off in **Settings → About**; it's the only thing the app ever sends over the internet, and it sends nothing about you or your files.

**On VexxPlayer 1.4.x, or Plykko Player 1.5.0 or 1.5.1?** Install the latest version once by hand. Those versions can't install updates themselves: 1.4.x doesn't check this page, and in 1.5.0 and 1.5.1 the Install button closes the app without updating. The installer replaces the old version and keeps your library, playlists and settings. From 1.5.2 on, updates install from inside the app.

## Check a download (optional)

Each release lists the installer's SHA-256. In PowerShell:

```powershell
Get-FileHash .\PlykkoPlayer-Setup-1.5.2.exe
```

The hash should match the one on the release.

## Licences

Plykko Player includes open-source components, including libmpv and FFmpeg under the LGPL-3.0. The full notices are in the app under **Settings → About → Open-source licences**.

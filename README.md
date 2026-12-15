<p align="center">
  <img src="assets/branding/cover.png" alt="MoonTV cover" width="100%" />
</p>

<h1 align="center">MoonTV</h1>

<p align="center">
  <strong>Movies, TV and anime in one clean app for Windows and Android.</strong><br/>
  No PC server. No MoonTV account. Your watchlist, trackers and downloads stay with you.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-2.3.15-D9A441?style=for-the-badge" />
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Android-4A6FA5?style=for-the-badge" />
  <img alt="Server" src="https://img.shields.io/badge/server-none-2E7D5B?style=for-the-badge" />
  <img alt="Themes" src="https://img.shields.io/badge/themes-27-B57EDC?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://ko-fi.com/moontvapp"><strong>☕ Support MoonTV on Ko-fi</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Achmed-prime/MoonTV/releases"><strong>Releases</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/user-guide.md">User guide</a>
  &nbsp;·&nbsp;
  <a href="docs/faq.md">FAQ</a>
  &nbsp;·&nbsp;
  <a href="docs/privacy.md">Privacy</a>
</p>

> **This repository is the public showcase and documentation for MoonTV.** It contains screenshots, branding and user guides only — the application source code is not published here.

---

## Screenshots

### Home
![MoonTV home screen](assets/screenshots/home.png)

### Title details & episodes
![MoonTV title details with episodes and download controls](assets/screenshots/details.png)

### Search
![MoonTV search page with posters and filters](assets/screenshots/search.png)

### Profile
![MoonTV profile with cover, avatar, friends strip and watch stats](assets/screenshots/profile.png)

### Themes
![MoonTV theme picker with dark palettes](assets/screenshots/themes.png)

### Support & System
![MoonTV System & About with Ko-fi support QR](assets/screenshots/support.png)

### Phone layout
<img src="assets/screenshots/phone-profile.png" alt="MoonTV profile on Android" width="320" />

---

## Features

- **Movies, TV and anime** in one library with hero banners, rows, search, filters and genre browsing.
- **27 hand-crafted themes** — dark and light palettes named after their colors (Amber Black, Amber Navy, Teal Black, Purple Black, Blue Steel, Green Moss, Cream Brown, Cool Blue, Sea Green, Neon Pink, Leaf Green, Burnt Orange, Neon Cyan, Snow Blue, Desert Orange, Spring Green, Autumn Orange, Wine Red, Lime Green, Crimson Red, Olive Green, Navy Red, Charcoal Red, Gold Navy, Sky Blue, Violet Purple, Coral Red), with manual, auto (sunrise/sunset) and random modes.
- **Rich title pages** with artwork, cast, episode lists, batch save and official title logos.
- **Offline downloads** — save episodes or movies, manage them from Profile → Downloads, and delete any title with one tap.
- **Tracker accounts** — connect **AniList**, **MyAnimeList** and **Trakt.tv** directly from Settings for watchlists, stats and progress sync.
- **Friends & Watch Party** — see tracker friends as a circle strip, message AniList friends, and create watch-party room codes with Copy invite.
- **Personal profile** — cover from title artwork search, recent titles or device photos; profile photo from device storage or emoji avatar; watch stats and per-profile storage.
- **Wi-Fi Sync** — merge Continue Watching, My List, history and settings between PC and phone over local Wi-Fi. No cloud login required.
- **Couch Remote** — control playback from your phone over local Wi-Fi.
- **Ko-fi support built in** — scan the QR code on Windows or open `ko-fi.com/moontvapp` from the app.
- **Server-free by design** — no MoonTV social server, no online account, no server beta channel.
- **Official MoonTV Discord** — from **MoonTV Community** or the separate **Settings → Support** page, see live member/online counts, join the server, open the bug-report channel or suggest an improvement. Opens in your browser; no Discord login inside MoonTV.
- **Offline-aware UI** — cached tabs still open without internet, and missing feeds or failed searches show a clear offline card with Retry and Open Downloads instead of a blank screen.

---

## Built with & real memory use

MoonTV is built with **Tauri 2** and a **Rust** backend, with a plain HTML/CSS/ES-module frontend. It uses the operating system's WebView instead of bundling its own browser engine:

- **Windows 10/11:** Tauri 2 + Rust + Microsoft Edge WebView2 (x64)
- **Android 7.0+:** Tauri 2 + Rust + Android System WebView (arm64)

That keeps the downloads compact: the 2.3.15 Windows build is a single **16.0 MB** EXE and the Android build is a **14.3 MB** APK.

Memory use measured for 2.3.15 (actual Task Manager / `dumpsys meminfo` readings, not estimates — real use varies by page, images, theme and open downloads):

| Platform | What was measured | Result |
|---|---|---|
| Windows 10/11 | `MoonTV.exe` process only, loaded page | ~31–42 MB working set |
| Windows 10/11 | `MoonTV.exe` + its WebView2 processes, home feed loaded | ~479 MB working set total (~266 MB private memory) |
| Android (Samsung SM-A236B) | Whole app via `adb shell dumpsys meminfo`, active use | ~120 MB total PSS |

MoonTV's own Rust process is small; most of the total on Windows comes from the system WebView2 renderer processes that draw the interface. Because MoonTV relies on the WebView already installed with Windows and Android rather than shipping a separate runtime, the installers stay small.

---

## Download

| Platform | File |
|---|---|
| Windows (x64) | [MoonTV-2.3.15-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.15/MoonTV-2.3.15-windows-x64.exe) |
| Android (arm64) | [MoonTV-2.3.15-android-arm64.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.15/MoonTV-2.3.15-android-arm64.apk) |

See all versions on the [Releases page](https://github.com/Achmed-prime/MoonTV/releases) or read the [release notes](docs/releases.md).

Requirements:
- **Windows 10/11** with WebView2 (included in current Windows).
- **Android 7.0+ (arm64)** with “Install unknown apps” allowed for your browser/file manager.

The app checks a signed update manifest and verifies the package checksum before installing an update.

---

## Install

### Windows
1. Download `MoonTV.exe`.
2. Put it in any folder you like (portable data mode is available in Settings).
3. Run it. Windows SmartScreen may warn because the EXE is not Authenticode-signed; choose **More info → Run anyway** if you downloaded it from the official link above.

### Android
1. Download `MoonTV-android.apk`.
2. Open it and allow installation from this source when prompted.
3. The APK is signed with the MoonTV production key, so future updates install over the existing app without removing your data.

---

## Documentation

- [User Guide](docs/user-guide.md) — every screen and feature
- [Releases](docs/releases.md) — downloads, checksums and release notes
- [FAQ](docs/faq.md) — common questions and troubleshooting
- [Privacy](docs/privacy.md) — what stays local and what is public
- [Security](docs/security.md) — update signing, backups, LAN features
- [Release Notes](docs/changelog.md) — recent versions
- [Assets & Press Kit](assets/README.md) — logos, covers and screenshots

---

## Support

MoonTV is built and maintained independently. If it is useful to you:

- ☕ **Ko-fi:** [ko-fi.com/moontvapp](https://ko-fi.com/moontvapp)
- Or scan the Ko-fi QR inside **Settings → Support** on Windows.

---

## Copyright

MoonTV and its branding, screenshots and documentation are © 2026 MoonTV. All rights reserved. Source code is not included in this repository. See [COPYRIGHT.md](COPYRIGHT.md).

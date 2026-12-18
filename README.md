<p align="center">
  <img src="assets/branding/icon.svg?v=2.4.0" alt="MoonTV icon" width="112" />
</p>

<h1 align="center">MoonTV</h1>

<p align="center">
  <strong>Movies, TV and anime — one clean app for Windows and Android.</strong><br/>
  No PC server. No MoonTV account. Your watchlist, trackers and downloads stay with you.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-2.4.0-D9A441?style=for-the-badge" />
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Android-4A6FA5?style=for-the-badge" />
  <img alt="Server" src="https://img.shields.io/badge/server-none-2E7D5B?style=for-the-badge" />
  <img alt="Themes" src="https://img.shields.io/badge/themes-27-B57EDC?style=for-the-badge" />
  <img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white" />
</p>

<p align="center">
  <a href="https://github.com/Achmed-prime/MoonTV/releases/latest"><strong>⬇️ Download latest</strong></a>
  &nbsp;·&nbsp;
  <a href="https://discord.gg/V95V5hQuVZ"><strong>💬 Discord</strong></a>
  &nbsp;·&nbsp;
  <a href="https://ko-fi.com/moontvapp"><strong>☕ Ko-fi</strong></a>
  &nbsp;·&nbsp;
  <a href="https://achmed-prime.github.io/MoonTV/">Website</a>
  &nbsp;·&nbsp;
  <a href="docs/user-guide.md">User guide</a>
  &nbsp;·&nbsp;
  <a href="docs/faq.md">FAQ</a>
</p>

> **Public showcase & documentation only** — this repository contains screenshots, branding and guides. The application source code is not published here.

---

## Download

**Latest:** [MoonTV 2.4.0](https://github.com/Achmed-prime/MoonTV/releases/tag/v2.4.0)

| Platform | File | Size |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-2.4.0-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v2.4.0/MoonTV-2.4.0-windows-x64.exe) | 15.72 MB |
| Android — arm64-v8a (64-bit) | [MoonTV-2.4.0-android-arm64-v8a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.4.0/MoonTV-2.4.0-android-arm64-v8a.apk) | 14.14 MB |
| Android — armeabi-v7a (32-bit) | [MoonTV-2.4.0-android-armeabi-v7a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.4.0/MoonTV-2.4.0-android-armeabi-v7a.apk) | 10.34 MB |
| Android — Universal (both ABIs) | [MoonTV-2.4.0-android-universal.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.4.0/MoonTV-2.4.0-android-universal.apk) | 22.17 MB |

Also attached: `SHA256SUMS-2.4.0.txt`. All three Android APKs are signed with the same MoonTV production key, so updates install in place and keep your data.

**Already on 2.3.16?** MoonTV's built-in updater delivers 2.4.0 through the signed manifest — open **Settings → System & About → Check for updates**. Downloads are checksum-verified before installation.

**Install**
- **Windows:** run the EXE. SmartScreen may warn because it is not Authenticode-signed — choose **More info → Run anyway** from the official link. The 2.4.0 EXE is a single-file MSVC build with no separate `WebView2Loader.dll` needed.
- **Android:** open the APK and allow installation from your browser/file manager. Choose arm64-v8a for modern phones, armeabi-v7a for older 32-bit phones, or Universal if unsure.
- **Requirements:** Windows 10/11 with WebView2 · Android 7.0+.

---

## Screenshots

Screenshots show the refreshed **2.4.0 UI** with a clean demo profile named **MoonTV**.

<p align="center">
  <img src="assets/screenshots/home.png" alt="MoonTV 2.4.0 home screen with rounded spotlight hero, refreshed nav icons and Continue Watching" width="100%" />
</p>

<p align="center">
  <img src="assets/screenshots/details.png" alt="MoonTV title details with horizontal action pills and stable title logo slot" width="49%" />
  <img src="assets/screenshots/details-episodes.png" alt="Full-width episodes and cast below the overview" width="49%" />
  <img src="assets/screenshots/downloads-progress.png" alt="Live download percentage shown on the episode details page" width="49%" />
  <img src="assets/screenshots/downloads.png" alt="Profile Offline Downloads page reached directly from the Offline shortcut" width="49%" />
</p>

<p align="center">
  <img src="assets/screenshots/gesture-guide.png" alt="MoonTV 2.4.0 player gesture guide with refreshed SVG icons and screen map" width="49%" />
  <img src="assets/screenshots/mini-player.png" alt="MoonTV 2.4.0 PC mini-player with live preview, draggable seek bar and Rewind 10s / Play / Forward 10s controls" width="49%" />
</p>

<p align="center">
  <img src="assets/screenshots/idle-slideshow.png" alt="MoonTV ambient idle slideshow with hero artwork and title logo" width="100%" />
</p>

<p align="center">
  <img src="assets/screenshots/search.png" alt="MoonTV search" width="49%" />
  <img src="assets/screenshots/profile.png" alt="MoonTV profile with Watch Party shortcuts" width="49%" />
  <img src="assets/screenshots/themes.png" alt="MoonTV themes" width="49%" />
  <img src="assets/screenshots/support.png" alt="MoonTV support" width="49%" />
</p>

<p align="center">
  <img src="assets/screenshots/phone-home.png" alt="MoonTV 2.4.0 home spotlight on Android" width="250" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/phone-details.png" alt="MoonTV 2.4.0 title details on Android" width="250" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/phone-profile.png" alt="MoonTV 2.4.0 profile on Android" width="250" />
</p>

---

## Features

- **New in 2.4.0** — phone Home Play fix and title-logo sizing; stable Details title logo slot; live download % on episode and movie details pages plus an **Offline** shortcut straight to Profile → Downloads; TV/Android remote and keyboard onboarding; seamless next-episode preload; fast Back that immediately stops audio; refreshed gesture guide, player and nav SVG icons; edge-to-edge swipe-to-seek; Android floating PiP with native Play/Pause; redesigned PC mini-player with 16:9 preview and seek bar; Watch Party live relay sync and Episode sheet; easier Wi-Fi Sync & Couch Remote pairing with local discovery and auto-connect.
- **Movies, TV and anime in one library** — hero banners, curated rows, search, filters, genre browsing and rich title pages with cast, seasons and episodes.
- **27 color-named themes** — dark and light palettes including Amber Black, Neon Pink, Coral Red, Sky Blue and more, with Manual, Auto (sunrise/sunset) and Random modes.
- **Offline downloads & offline-aware UI** — save movies/episodes from title pages with live progress on the title and Downloads pages; cached tabs still open without internet, and unavailable feeds show an Offline card with Retry and Open Downloads.
- **Player & PiP** — HLS/direct buffering, custom subtitles and translation, skip intro/outro, gesture map, next-episode preload, Android floating PiP, and a PC mini-player with preview, draggable seek bar and 10s skip controls.
- **Trackers** — connect **AniList**, **MyAnimeList** and **Trakt.tv** directly from Settings for watchlists, stats and progress sync.
- **Friends & Watch Party** — tracker friends circle strip, AniList messages, Watch Party live relay sync, Profile shortcuts and direct **Go to Episode**.
- **Personal profile** — cover from title artwork, recent titles or device photos; profile photo from storage or emoji avatar; watch stats and multiple local profiles.
- **Wi-Fi Sync & Couch Remote** — merge progress/My List between PC and phone over local Wi-Fi, or use your phone as a remote; both discover local hosts automatically, remember the last host and auto-connect with a 6-digit PIN.
- **Official MoonTV Discord** — in **MoonTV Community** and the separate **Settings → Support** page: live member/online count, Join Discord, Report a bug and Suggest an idea. Opens in your browser; no Discord login inside the app.
- **Server-free by design** — no PC-hosted social server, no online account, no server beta channel.
- **Ko-fi support built in** — open `ko-fi.com/moontvapp` from Settings → Support or scan the QR code on Windows.

---

## Built with & real memory use

MoonTV is built with **Tauri 2 + Rust** and a plain HTML/CSS/ES-module frontend. It renders with the operating system's WebView instead of bundling its own browser engine:

- **Windows:** Tauri 2 + Rust + Microsoft Edge WebView2 (x64)
- **Android:** Tauri 2 + Rust + Android System WebView (arm64-v8a / armeabi-v7a)

**2.4.0 downloads:** 15.72 MB Windows EXE; Android arm64-v8a 14.14 MB, armeabi-v7a 10.34 MB, Universal 22.17 MB.

Memory use measured for 2.3.15/2.3.16 (real Task Manager / `dumpsys meminfo` readings — actual use varies by page, images, theme and open downloads):

| Platform | What was measured | Result |
|---|---|---|
| Windows 10/11 | `MoonTV.exe` process only, loaded page | ~31–42 MB working set |
| Windows 10/11 | `MoonTV.exe` + its WebView2 processes, home feed loaded | ~479 MB working set total (~266 MB private memory) |
| Android (Samsung SM-A236B) | Whole app via `adb shell dumpsys meminfo`, active use | ~120–123 MB total PSS |

MoonTV's own Rust process is small; most of the Windows total comes from the system WebView2 renderer processes that draw the interface.

---

## Documentation

- [User Guide](docs/user-guide.md) — every screen and feature
- [Releases](docs/releases.md) — downloads, checksums and release notes
- [FAQ](docs/faq.md) — common questions and troubleshooting
- [Privacy](docs/privacy.md) — what stays local and what is public
- [Security](docs/security.md) — update signing, backups and LAN features
- [Changelog](docs/changelog.md) — recent versions
- [Assets & Press Kit](assets/README.md) — icons, covers and screenshots

---

## Support

MoonTV is independently built and maintained. If it helps you:

- ☕ **Ko-fi:** [ko-fi.com/moontvapp](https://ko-fi.com/moontvapp) — or scan the QR in **Settings → Support** on Windows.
- 💬 **Discord:** [discord.gg/V95V5hQuVZ](https://discord.gg/V95V5hQuVZ) — releases, bug reports and ideas.
- 🐞 **Report a bug:** [discord.gg/mynpM4vYTC](https://discord.gg/mynpM4vYTC)
- 💡 **Suggest an idea:** [discord.gg/cNDvaG2Krv](https://discord.gg/cNDvaG2Krv)
- 📦 **Releases channel:** [discord.gg/CNvv6KwWet](https://discord.gg/CNvv6KwWet)

---

## Credits

MoonTV's UI and layout were modeled on [TvMoTo](https://codeberg.org/TvMoTo/TvMoTo) (GitHub: https://github.com/TvMoTo/TvMoTo).

---

## Copyright

MoonTV and its branding, screenshots and documentation are © 2026 MoonTV. All rights reserved. Source code is not included in this repository. See [COPYRIGHT.md](COPYRIGHT.md).

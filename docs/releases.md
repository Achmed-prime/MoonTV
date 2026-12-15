# MoonTV Releases

All official releases are published on the GitHub **Releases** page:

**https://github.com/Achmed-prime/MoonTV/releases**

Each release includes the Windows EXE, Android APK, SHA-256 checksums and release notes.

---

## v2.3.14 — Latest

**Official MoonTV Discord + live community stats.**

| Platform | File | SHA-256 |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-2.3.14-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.14/MoonTV-2.3.14-windows-x64.exe) | `FC0FD3CBD76EB46BCB370095C34920B9932813C2F9DA759001E41C2E6CA21D24` |
| Android 7.0+ (arm64) | [MoonTV-2.3.14-android-arm64.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.14/MoonTV-2.3.14-android-arm64.apk) | `9BC9B796AF20D98BDE87A7A5B7FCC77DE93D8FB4B22240F97D07080EB1EC8195` |

### What's new
- **Official MoonTV Discord** in **MoonTV Community** and **Settings → Support MoonTV**.
- Live **members / online** counts from Discord's public invite API with a safe offline fallback.
- **Join Discord**, **🐞 Report a bug** (`#bug-reports`) and **💡 Suggest an idea** (`#suggestions`) buttons open in your browser.
- No Discord login, in-app Discord chat or account linking; MoonTV stays server-free.
- Direct links: [Join MoonTV Discord](https://discord.gg/V95V5hQuVZ) · [Report a bug](https://discord.gg/mynpM4vYTC) · [Suggest an idea](https://discord.gg/cNDvaG2Krv)

### Built with & memory use
- Tauri 2 + Rust backend + plain HTML/CSS/ES-module frontend; system WebView on Windows (WebView2) and Android (Android System WebView).
- Download sizes: 16.05 MB Windows EXE, 14.3 MB Android APK.
- Measured 2.3.14 Windows memory: `MoonTV.exe` ~31–42 MB working set depending on the loaded page; all MoonTV + WebView2 processes ~479 MB working set / ~266 MB private memory with the home feed loaded. Android whole app ~120 MB total PSS in `dumpsys meminfo` during active use.

### Notes
- Windows EXE: `FC0FD3CB…CA21D24`
- Android APK: `9BC9B796…E1EC8195`
- Everything from 2.3.13 stays, including offline-aware UI, 27 themes, trackers, Wi-Fi Sync, Couch Remote and signed updates.

---

## v2.3.13

**One app. Every screen. Endless nights.**

| Platform | File | SHA-256 |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-2.3.13-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.13/MoonTV-2.3.13-windows-x64.exe) | `98377B05C3AE03B92121531BFDD0F285694EAE0BDC70D5FFEB3ED1571261B0E6` |
| Android 7.0+ (arm64) | [MoonTV-2.3.13-android-arm64.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.13/MoonTV-2.3.13-android-arm64.apk) | `1FAFFC4A314D816622778DD8A61CB14A1176D61CBBFBA882B89902F59A4C1935` |

### What's new
- Personal profile with cover artwork search and photos chosen from device storage.
- Profile photo from device storage, tracker photo or avatar icon.
- 27 themes with Manual, Auto and Random modes.
- Offline downloads with per-title trash, movie delete and batch-queue cleanup.
- AniList, MyAnimeList and Trakt.tv tracker connections.
- Friends & Watch Party with circle friends strip, quick party badges and tap-to-copy room codes.
- MoonTV Community button beside Offline Downloads.
- Wi-Fi Sync and Couch Remote with 6-digit PINs and lockout.
- Ko-fi QR code on Windows.
- Long-press/right-click to copy titles.

### Fixes
- Downloads page updates progress in place instead of blinking on every percentage tick.
- Cover search dialog scrolls properly and results replace the recent list while searching.
- Green online dot is no longer clipped by the avatar circle.
- Edit profile stays left; Switch Profile and Settings sit on the right with a clearer profiles icon.
- Friends Refresh is an icon-only button at the top-right.
- Dead poster URLs show a title tile instead of a blank card.
- Toast notifications appear at the top center, deduplicated and capped at three.
- Offline: tabs with no cached data show an Offline card with Retry and Open Downloads instead of a blank screen; failed offline searches show "Search unavailable offline" instead of "No titles found"; catalog requests time out cleanly.
- Offline behavior verified on Android with Wi-Fi and mobile data disabled: cached Movies loads, uncached tabs show the Offline card, Try again and Open Downloads work, and offline search shows its offline message with Retry.
- Security: signed update manifests, SHA-256 verified installs, HTTPS-only updates, redacted backups, 6-digit LAN PINs with lockout.

### Built with & memory use
- Tauri 2 + Rust backend + plain HTML/CSS/ES-module frontend; system WebView on Windows (WebView2) and Android (Android System WebView).
- Download sizes: 16.0 MB Windows EXE, 14.3 MB Android APK.
- Measured 2.3.13 memory: Windows `MoonTV.exe` ~41 MB working set (about 479 MB working set / ~267 MB private across all MoonTV + WebView2 processes with the home feed loaded); Android whole app ~120 MB total PSS in `dumpsys meminfo` during active use.

### Install
- **Windows:** run the EXE. SmartScreen may warn because it is not Authenticode-signed — choose **More info → Run anyway** from the official release link.
- **Android:** open the APK and allow installation from your browser/file manager. Updates install over the existing app and keep your data.

### Notes
- Windows EXE: `98377B05…61261B0E6`
- Android APK: `1FAFFC4A…F59A4C1935`
- The in-app updater uses signed manifests and verifies the package checksum before installing.

---

## Older versions

Earlier release notes are kept in the [changelog](changelog.md) and on the [GitHub Releases page](https://github.com/Achmed-prime/MoonTV/releases).

# MoonTV Releases

All official releases are published on the GitHub **Releases** page:

**https://github.com/Achmed-prime/MoonTV/releases**

Each release includes the Windows EXE, Android APK, SHA-256 checksums and release notes.

---

## v2.3.13 — Latest

**One app. Every screen. Endless nights.**

| Platform | File | SHA-256 |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-2.3.13-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.13/MoonTV-2.3.13-windows-x64.exe) | `70D3267F0E32E3E814A188877D7204CEA98088C620000894B886E2887291C49A` |
| Android 7.0+ (arm64) | [MoonTV-2.3.13-android-arm64.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.13/MoonTV-2.3.13-android-arm64.apk) | `03F5E6ADB1519B7CCC726DEBF4EF266A8319872F87BCF708624A173DF61DC070` |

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
- Security: signed update manifests, SHA-256 verified installs, HTTPS-only updates, redacted backups, 6-digit LAN PINs with lockout.

### Install
- **Windows:** run the EXE. SmartScreen may warn because it is not Authenticode-signed — choose **More info → Run anyway** from the official release link.
- **Android:** open the APK and allow installation from your browser/file manager. Updates install over the existing app and keep your data.

### Notes
- Windows EXE: `70D3267F…887291C49A`
- Android APK: `03F5E6AD…3DF61DC070`
- The in-app updater uses signed manifests and verifies the package checksum before installing.

---

## Older versions

Earlier release notes are kept in the [changelog](changelog.md) and on the [GitHub Releases page](https://github.com/Achmed-prime/MoonTV/releases).

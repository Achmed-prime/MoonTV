# MoonTV Releases

All official releases are published on the GitHub **Releases** page:

**https://github.com/Achmed-prime/MoonTV/releases**

Each release includes the Windows EXE, Android APKs (arm64-v8a, armeabi-v7a and universal), SHA-256 checksums and release notes.

---

## v2.4.0 - Latest

**Refreshed player, seamless next episode, floating PiP, live download progress and Offline shortcut.**

| Platform | File | SHA-256 |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-2.4.0-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v2.4.0/MoonTV-2.4.0-windows-x64.exe) | `D23A8F7BDF92807C71B90F60862C7C49FDF940EBCF4D5690BF979D5CCB7F90C3` |
| Android - arm64-v8a | [MoonTV-2.4.0-android-arm64-v8a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.4.0/MoonTV-2.4.0-android-arm64-v8a.apk) | `F619692FC5347194EFC8352C5777DBF37D1A86AC680392C582B2EEEDF7724CEA` |
| Android - armeabi-v7a | [MoonTV-2.4.0-android-armeabi-v7a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.4.0/MoonTV-2.4.0-android-armeabi-v7a.apk) | `8DEB08FA21FDACFF8112CDC9FDF379CA63272C0CABB24269B934901C34E44729` |
| Android - Universal | [MoonTV-2.4.0-android-universal.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.4.0/MoonTV-2.4.0-android-universal.apk) | `CD9802C25D3C9E79826144B5181C35DAEB5AB19ECFF005C1C88F193E6654AC88` |

Windows EXE: 15.72 MB single-file MSVC build (no separate `WebView2Loader.dll` needed). Android APK sizes: arm64-v8a 14.14 MB · armeabi-v7a 10.34 MB · Universal 22.17 MB (contains both ABIs). All APKs are signed with the same MoonTV production key (cert SHA-256 `330fa860...daf25`). Also attached: `SHA256SUMS-2.4.0.txt`.

### What's new
- **Home spotlight fixes:** phone Play button stays above the animated hero and responds immediately; Home no longer jumps when artwork rotates; phone title logos are capped to 56px high / 240px wide.
- **Details & Offline downloads:** title logos load in a fixed slot so metadata and actions no longer shift; live download % refreshes on episode and movie details pages (not only Downloads); pressing **Offline** from an open details/trailer view closes it and lands directly on **Profile → Downloads**.
- **TV / Android remote & keyboard onboarding:** D-pad, OK/Enter/Select, Space and Back keyCode-only events (`key="Unidentified"`) navigate and activate controls; Left/Right changes selects, OK opens pickers and focuses the name field for the on-screen keyboard.
- **Seamless next-episode playback:** the next episode preloads in an off-screen video (HLS/direct) and swaps in ready to play with no loading screen; fast Back/close stops audio/video immediately and cancels in-flight stream resolutions.
- **Refreshed player & nav icons:** new SVG gesture trigger, gesture guide and HUD icons, SVG player controls (hold-speed pill, Up Next Play, mini-player, skip cancel), and consistent main nav icons for Search, Movies, TV, Profile and Settings with the original Anime torii kept.
- **Gesture guide & swipe-to-seek:** first-run guide includes a screen map (edge brightness/volume, seek anywhere, double-tap sides, centre play/pause, pinch zoom); horizontal swipes seek edge to edge and edge strips only take over for vertical swipes.
- **Android floating PiP:** PiP renders live 16:9 video without player chrome, enters automatically on Home/leave, adds a native Play/Pause action with icon state, and Mini Player opens PiP directly (in-app Now Playing fallback).
- **PC mini-player:** compact SVG bar, expanded live 16:9 preview, timestamped draggable seek bar and aligned Rewind 10s / Play-Pause / Forward 10s controls.
- **Watch Party & episode sheet:** near-instant live relay sync, Profile Watch Party shortcuts/modal, direct **Go to Episode**, live modal refresh, hidden bottom Episodes sheet with image cards, season tabs and swipe controls; Skip Intro/Outro follows the controller bar height.
- **Easier Wi-Fi Sync & Couch Remote:** local UDP discovery, auto-filled and remembered host, auto-connect/sync at the 6-digit PIN, 6-cell PIN field and copy host/PIN buttons.
- **Cleaner app:** removed in-app episode comments, star ratings, reactions, likes and Episode Discussions/reviews; Community Profiles, Tracker Friends, Discord, Watch Party, 27 themes, trackers and signed updates remain.
- **Landing/docs:** refreshed 2.4.0 screenshots including new player gesture guide, PC mini-player, live download progress, Offline Downloads and Android profile images; all three Android APK variants listed on GitHub, the site and the R2 bundle.

### Built with & memory use
- Tauri 2 + Rust backend + plain HTML/CSS/ES-module frontend; system WebView on Windows (WebView2) and Android (Android System WebView).
- Download sizes: 15.72 MB Windows EXE; Android arm64-v8a 14.14 MB, armeabi-v7a 10.34 MB, Universal 22.17 MB.
- Memory readings from 2.3.15/2.3.16: Windows `MoonTV.exe` ~31–42 MB working set; all MoonTV + WebView2 processes ~479 MB working set / ~266 MB private with home feed loaded; Android (Samsung SM-A236B) ~120–123 MB total PSS in `dumpsys meminfo`.

### Notes
- Windows EXE: `D23A8F7B...CCB7F90C3`
- Android arm64-v8a APK: `F619692F...EDF7724CEA`
- Android armeabi-v7a APK: `8DEB08FA...1C34E44729`
- Android Universal APK: `CD9802C2...E6654AC88`
- In-app updates from 2.3.16 were tested end-to-end on Windows and Android (Samsung A23); installed data was preserved and the Android APK matches the official arm64-v8a asset.
- Everything from 2.3.15/2.3.16 stays, including Support page, 27 color-named themes, Discord integration, offline-aware UI, trackers, Wi-Fi Sync, Couch Remote and signed updates.

---

## v2.3.16

**Refreshed Home & Details, ambient idle slideshow, cleaner Settings/Player.**

| Platform | File | SHA-256 |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-2.3.16-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.16/MoonTV-2.3.16-windows-x64.exe) | `AD35B5827EC19D357AB296AE49E7D377E0589EB744BF3F37075DAB4A57DD8B55` |
| Android — arm64-v8a | [MoonTV-2.3.16-android-arm64-v8a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.16/MoonTV-2.3.16-android-arm64-v8a.apk) | `E9C04CDA3D1168362E5F9A3896D71D1B244521450B95F50808F8031415A5CE98` |
| Android — armeabi-v7a | [MoonTV-2.3.16-android-armeabi-v7a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.16/MoonTV-2.3.16-android-armeabi-v7a.apk) | `95C6C3E2653C62B884627C3B38DD6BA915640A7189FB2DF3D9A28EE1ECDC29E8` |
| Android — Universal | [MoonTV-2.3.16-android-universal.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.16/MoonTV-2.3.16-android-universal.apk) | `8E95DEF7E05F222638C6460EDF8EAC8EE60C6DED5BB75E2C754562169B26ADC8` |

Android APK sizes: arm64-v8a 14.31 MB · armeabi-v7a 10.46 MB · Universal 22.48 MB (contains both ABIs). All signed with the same MoonTV production key. Also attached: `SHA256SUMS-2.3.16.txt`.

### What's new
- **Home:** rounded spotlight hero card, quick genre filters and the original horizontal scrolling poster rows restored. Phone spotlight uses 1:1 square artwork with side spacing, left logo/metadata/Play, full-width bottom progress line, centered `1 / 10`, right-grouped arrows, fully visible Your Next Episode Countdowns card and Continue Watching below the bottom nav. Windows uses the same bottom control layout, slightly smaller/moved up so the Black Clover countdown card is fully visible.
- **Icons:** Movies clapperboard, TV screen with play + stand, Anime torii gate in desktop/rail and mobile nav.
- **TV/remote onboarding:** focused Continue button now shows a visible focus ring and Enter/Select/Accept/OK/DPAD_CENTER remote keys activate the focused control (gamepad A works).
- **Title details:** actions moved to a horizontal pill row under the title/meta; episodes are full-width below the overview and cast. Phone details content sits lower so backdrop artwork shows above it, keeping the bottom Play / SUB / + List bar.
- **Ambient idle slideshow (PC & TV only):** disabled on phones; after 5 minutes of inactivity (default, configurable 15s–10m) a 10-second countdown opens a full-screen slideshow of Anime/TV/Movies hero artwork with official title logos. Any input exits; toggle, delay and Test live in Settings → Appearance.
- **Settings:** PC/TV Settings now fits the window with an independently scrollable sidebar and content pane so System & About and Support are always reachable; sidebar scroll position is preserved when switching tabs.
- **Player:** desktop title bar is hidden while the full player is open; a single loading card is used during startup (duplicate spinner removed).
- **Onboarding remote fix:** D-pad/remote focus now targets the onboarding Continue button correctly.
- **Landing/docs:** classic layout kept with the in-app titlebar icon as site/favicon mark, refreshed 2.3.16 screenshots and dedicated Android APK links including Universal.

### Built with & memory use
- Tauri 2 + Rust backend + plain HTML/CSS/ES-module frontend; system WebView on Windows (WebView2) and Android (Android System WebView).
- Download sizes: 16.08 MB Windows EXE; Android arm64-v8a 14.31 MB, armeabi-v7a 10.46 MB, Universal 22.48 MB.
- Measured memory: Windows `MoonTV.exe` ~31–42 MB working set depending on page; all MoonTV + WebView2 processes ~479 MB working set / ~266 MB private memory with home feed loaded. Android ~120–123 MB total PSS in `dumpsys meminfo` during active use on 2.3.14/2.3.15.

### Notes
- Windows EXE: `AD35B582…57DD8B55`
- Android arm64-v8a APK: `E9C04CDA…1415A5CE98`
- Android armeabi-v7a APK: `95C6C3E2…1ECDC29E8`
- Android Universal APK: `8E95DEF7…169B26ADC8`
- Everything from 2.3.15 stays, including the separate Support page, color-named themes, official Discord integration, offline-aware UI, trackers, Wi-Fi Sync, Couch Remote and signed updates.

---

## v2.3.15

**Separate Support settings + color-named themes.**

| Platform | File | SHA-256 |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-2.3.15-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.15/MoonTV-2.3.15-windows-x64.exe) | `961F9FE7E0F6D7D562B53259E2ACCF19B4BD7FAF996C892CB5891A13BB93AC51` |
| Android — arm64-v8a | [MoonTV-2.3.15-android-arm64-v8a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.15/MoonTV-2.3.15-android-arm64-v8a.apk) | `B5F7A04151F0684DA7E7263D6F15256E38614EAE86B03A173490ABBE892DF872` |
| Android — armeabi-v7a | [MoonTV-2.3.15-android-armeabi-v7a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.15/MoonTV-2.3.15-android-armeabi-v7a.apk) | `420EC22669DF7BDED50B1B87A6AB1DE0E8958AD90E632D8F19FCAB3D7390355F` |
| Android — Universal | [MoonTV-2.3.15-android-universal.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v2.3.15/MoonTV-2.3.15-android-universal.apk) | `E48F262CADF1137863BFB27426B0A1899F3AD696EAC39A5B7E2CFB88D2A23870` |

Android APK sizes: arm64-v8a 14.3 MB · armeabi-v7a 10.45 MB · Universal 22.47 MB (contains both ABIs). All signed with the same MoonTV production key.

### What's new
- **Support** is now its own Settings page with **MoonTV Discord** (Join Discord, Report a bug, Suggest an idea, live member/online count) and **Support MoonTV on Ko-fi** with QR on Windows. **System & About** is app/system settings only.
- All **27 themes renamed to color names** (Amber Black, Amber Navy, Teal Black, Purple Black, Blue Steel, Green Moss, Cream Brown, Cool Blue, Sea Green, Neon Pink, Leaf Green, Burnt Orange, Neon Cyan, Snow Blue, Desert Orange, Spring Green, Autumn Orange, Wine Red, Lime Green, Crimson Red, Olive Green, Navy Red, Charcoal Red, Gold Navy, Sky Blue, Violet Purple, Coral Red). Saved theme ids stay compatible.
- Removed old game/movie/anime badges from theme cards.
- **Active resolvers** now says **Built-in** instead of a misleading “Online” when offline.
- Added a read-only **`#releases`** channel on the MoonTV Discord server: https://discord.gg/CNvv6KwWet
- Verified on Android (Samsung SM-A236B) with Wi-Fi and mobile data disabled: Support page, color theme names, cached Movies, Offline error cards and Search offline state all work with data preserved.

### Built with & memory use
- Tauri 2 + Rust backend + plain HTML/CSS/ES-module frontend; system WebView on Windows (WebView2) and Android (Android System WebView).
- Download sizes: 16.05 MB Windows EXE; Android arm64-v8a 14.3 MB, armeabi-v7a 10.45 MB, Universal 22.47 MB.
- Measured memory: Windows `MoonTV.exe` ~31–42 MB working set depending on page; all MoonTV + WebView2 processes ~479 MB working set / ~266 MB private memory with home feed loaded. Android ~123 MB total PSS in `dumpsys meminfo` during active use on 2.3.14/2.3.15.

### Notes
- Windows EXE: `961F9FE7…BB93AC51`
- Android arm64-v8a APK: `B5F7A041…92DF872`
- Android armeabi-v7a APK: `420EC226…D7390355F`
- Android Universal APK: `E48F262C…8D2A23870`
- Everything from 2.3.14 stays, including the official Discord integration, offline-aware UI, 27 themes, trackers, Wi-Fi Sync, Couch Remote and signed updates.

---

## v2.3.14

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
- Download sizes: 16.05 MB Windows EXE; Android arm64-v8a 14.3 MB, armeabi-v7a 10.45 MB, Universal 22.47 MB.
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

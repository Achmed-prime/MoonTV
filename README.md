<div align="center">
  <a href="https://achmed-prime.github.io/MoonTV/">
    <img src="assets/branding/social-preview.jpg" alt="MoonTV — Every kind of story. One quiet place." width="860" />
  </a>

  <h1>MoonTV</h1>

  <p><strong>Every kind of story. One quiet place.</strong><br/>
  Movies, TV and anime for Windows, Android, Android TV, Linux, macOS and iPhone/iPad.</p>

  <p>
    <img alt="Version 3.2.4" src="https://img.shields.io/badge/version-3.2.4-f2c66d?style=flat-square&labelColor=111829" />
    <img alt="Platforms" src="https://img.shields.io/badge/platforms-Windows%20%C2%B7%20Android%20%C2%B7%20Android%20TV%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20iOS-f2c66d?style=flat-square&labelColor=111829" />
    <img alt="No account required" src="https://img.shields.io/badge/account-not%20required-f2c66d?style=flat-square&labelColor=111829" />
    <img alt="Free" src="https://img.shields.io/badge/price-free-f2c66d?style=flat-square&labelColor=111829" />
  </p>

  <p>
    <a href="https://github.com/Achmed-prime/MoonTV/releases/latest"><img alt="Download MoonTV 3.2.4" src="https://img.shields.io/badge/Download-3.2.4-f2c66d?style=for-the-badge&labelColor=0b0805" /></a>
    &nbsp;
    <a href="https://achmed-prime.github.io/MoonTV/"><img alt="Website" src="https://img.shields.io/badge/Website-MoonTV-111829?style=for-the-badge&labelColor=0b0805" /></a>
    &nbsp;
    <a href="https://discord.gg/V95V5hQuVZ"><img alt="Discord" src="https://img.shields.io/badge/Discord-Join-111829?style=for-the-badge&labelColor=0b0805" /></a>
    &nbsp;
    <a href="https://p.redotpay.com/m/kcXxuorVTp"><img alt="RedotPay" src="https://img.shields.io/badge/RedotPay-Support-111829?style=for-the-badge&labelColor=0b0805" /></a>
  </p>
</div>

> **Public showcase & documentation.** This repository contains the website, screenshots, branding and guides. Application source code is not published here.

**New in 3.2.4:** Wi-Fi Sync now uses one role per device (paired client with Switch to Host, or active host with Stop Sync Host), Android plays in the background with a poster lock-screen/notification card and controls, and Windows labels its audio sessions in the Volume mixer. Search gains instant catalog-only suggestions, Enter/IME finishes and dismisses the keyboard, and Popular Movies/TV/Anime match their category pages. My List, Downloads, Continue Watching and Saved Moments split into Movies/TV/Anime sections, PC shortcuts get a grouped `?` / `F1` cheat sheet and keep working after mouse clicks or slider drags, page transitions and list updates are smoother (Reduce Motion respected), subtitle language boxes are fully clickable, the volume popup dismisses outside/taps/Esc, and the PC icon mark is larger. Adds Linux `.deb`/`.rpm`/`.AppImage`, macOS 12+ universal `.dmg`/`.app` and an experimental unsigned iOS `.ipa`. Includes all 3.2.3 fixes.

**New in 3.2.3:** Maintenance update with all 3.2.2 fixes below - Subtitle, Skip, Quality and PC polish - subtitles now sync to the provider's exact stream timeline (fixing VixSrc's ~15s pre-roll offset that made every language look 14-16s out of sync; the provider's official caption track is listed first as `<Language> · VixSrc Stream`); TV & Movies now list several release-labelled subtitle versions per language, auto-pick the one synced to the episode (IntroDB recap/title/credits anchor scoring plus FPS correction), remember the chosen version and keep timing sync per title; the player's **Quality & Video** drawer adds a persistent **Preferred quality** section (Auto / 4K / 1080p / 720p / 480p / 360p) that also starts playback on a matching source; the **PC Skip button** no longer pauses playback after skipping; the **PC app icon** mark is slightly larger and the **PC window now opens centered**; episodes marked `AIRS DEC 27` unlock at local midnight on Dec 27 and home/TV gain a new-on-streaming **RECENTLY RELEASED** row without a TMDB key. Includes all 3.2.1 fixes.

**Also in 3.2.1:** Fire TV / Fire Stick video fix - TV devices now default to the **Compatible** video layer (fixes black screens and audio-only playback), audio-only streams automatically retry an H.264 HLS level or switch to the next direct server, and Export Diagnostics now includes display, codec and decoded-frame details. Includes all 3.2.0 fixes.

**Also in 3.2.0:** Next Episode autoplay fix - pressing **Next Episode**, choosing another episode from the in-player episode list, or switching anime SUB/DUB while a video is playing now starts the new stream automatically instead of staying on the loading screen until you press Play. Watch Party guests also autoplay when the host changes episode while playing; real pauses still keep the next source paused. Includes all 3.1.9 fixes.

**Also in 3.1.9:** Settings audit update - **Reduce motion / Instant UI** now also pauses hero auto-rotation, makes row arrows jump instantly and skips the profile-switch delay; feed changes (rows, ordering, title logos, Continue Watching, My List) apply immediately instead of after a restart; the **Profile -> Library layout** crash is fixed. Desktop-only Settings rows (Navigation bar, Side rail animation, Desktop launch window, PC Remote Receiver, Search layout, keyboard legend) are hidden on phones, and Android-only rows are hidden on Windows. **Back up now / Export Diagnostics** save real files (`Downloads/MoonTV` on Android, `Downloads` on Windows) instead of silently failing WebView downloads. **Reset Settings** has two-tap confirmation and restores hidden nav sections. MyAnimeList no longer shows "Connected" after a failed import; DoH is clearly labelled diagnostic-only; **Anime title language -> Native**, **AnimeTV.mx on/off** and **favorite-source head-start** now work. The **PC icon now matches the phone icon**, and old local build artifacts/fonts were cleaned up. Includes all 3.1.8 fixes.

**Also in 3.1.8:** New US premieres unlock on their US air date - even without a TMDB key - so the new **Harry Potter** series shows its two December 25 episodes (`The Boy Who Lived`, `The Sorting Hat`) as available and playable (through VixSrc Direct HLS) while later episodes stay locked as `AIRS ...`. With a valid TMDB API key saved in Settings -> Sources, TV details also read TMDB season episodes and air dates (names, overviews, stills, runtime). TV and Movies also gain real TMDB **RECENTLY RELEASED** and **TRENDING TODAY** rows, so brand-new premieres appear at the top on release day instead of waiting for Cinemeta's popular list. A new **Clear Watch History** button (Settings -> System & About) removes Continue Watching, watched history, episode marks and the watch-day streak on that device while keeping My List, bookmarks, downloads, profile and settings; recent searches can be removed one by one (`x`) or with `Clear all` on Search. Android external links (Discord, RedotPay, trackers) now open through a native Android intent bridge instead of a shell command that failed in the app sandbox. Includes all 3.1.7 fixes.

**Also in 3.1.7:** Egyptian and Turkish titles resolve to a validated direct MyCima MP4 ahead of western backup servers (a `Range: bytes=0-0` check plus one retry). English-titled Arabic/Turkish cards are recognised from Cinemeta's language/country metadata and their Arabic title is looked up on Wikidata (`Special Case` -> `حالة خاصة`, `Golden Boy` -> `الطائر الرفراف`), so they resolve even without a TMDB API key; a saved TMDB key adds Arabic alternative titles too. If no direct source exists, a clear notice appears instead of a 404 backup. The Subtitles settings dropdown owns remote/keyboard navigation, keeps focus, throttles held D-pad repeats and stops the phone Settings page from scrolling by itself.

**Also in 3.1.6:** Movies / TV / Anime tabs keep their rendered feed alive, so switching tabs no longer reloads poster images and each tab restores its scroll position. Added **MyCima Arabic Direct**, a direct MP4 source for Arabic/Egyptian and Turkish drama (e.g. حالة خاصة). Includes 3.1.5's search artwork cleanup + TMDB poster fallback, **TMDB API key** rows (Upcoming dates, Egyptian/Turkish series), search-field contrast fix, and 3.1.4's RedotPay support ([p.redotpay.com/m/kcXxuorVTp](https://p.redotpay.com/m/kcXxuorVTp)), Discord buttons, posterless details, strict Arabic subtitles, TV fixes and no silent dead-server fallback.

## Preview

<img src="assets/screenshots/home.png" alt="MoonTV 3.2.4 desktop home screen with the Moonrise theme, artwork hero and curated catalog rows" width="100%" />

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/details.png" alt="MoonTV title details with synopsis, seasons, episodes and cast" /><br/>
      <sub><b>Title details</b> · synopsis, seasons, episodes and cast</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/search.png" alt="MoonTV search across movies, TV and anime" /><br/>
      <sub><b>Search</b> · movies, TV and anime in one place</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/themes.png" alt="MoonTV themes settings with 28 dark and light palettes" /><br/>
      <sub><b>28 themes</b> · Moonrise plus handcrafted dark and light palettes</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/profile.png" alt="MoonTV profile with watch stats, trackers, Wi-Fi Sync and Couch Remote" /><br/>
      <sub><b>Profile</b> · watch stats, trackers, Wi-Fi Sync and Couch Remote</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" align="center">
      <img src="assets/screenshots/phone-home.png" alt="MoonTV on Android — home screen" width="230" /><br/>
      <sub><b>Phone home</b> · five tabs, artwork hero</sub>
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/phone-details.png" alt="MoonTV on Android — title details" width="230" /><br/>
      <sub><b>Phone details</b> · sticky Play bar</sub>
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/phone-profile.png" alt="MoonTV on Android — profile" width="230" /><br/>
      <sub><b>Phone profile</b> · stats, watch party and downloads</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/phone-mylist.png" alt="MoonTV on Android - My List grouped into TV, Movies and Anime sections with counts" width="260" /><br/>
      <sub><b>My List by type</b> - TV, Movies and Anime sections with counts</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/phone-mylist-anime.png" alt="MoonTV on Android - Anime section in My List with a new-episode card" width="260" /><br/>
      <sub><b>Anime section</b> - each type keeps its own heading and count</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>Profile -> My List and Continue Watching, plus Downloads and Saved Moments, now split into Movies, TV and Anime sections when present.</sub></p>

## Why MoonTV

- **Focused on what you watch** — Movies, TV and Anime only. A clean catalog, a calm artwork-led hero, curated rows and zero filler. No ads, no sponsored placements, no algorithmic shelves.
- **Made for the couch** — native TV remote support with clear focus rings, a focusable seek bar, Left/Right scrubbing, auto-focus on **Skip Intro / Skip Outro / Play Next Episode**, five-card TV rows and native Android voice search.
- **Upcoming episodes, clearly marked** — future series episodes show **AIRS MON DD** and stay locked until release day.
- **Everything stays yours** - profiles, My List, watch history, offline downloads and settings live on your device. Optional AniList, MyAnimeList and Trakt sync; Wi-Fi Sync and Couch Remote work directly on your home network.
- **Your library, by type** - My List, Continue Watching, Downloads and Saved Moments split into Movies, TV and Anime sections with counts when present, so long watchlists stay easy to scan.
- **28 handcrafted themes** — Moonrise default plus dark and light palettes. Pick manually, follow sunrise and sunset, or let MoonTV choose.
- **Small, fast, quiet** — built with Tauri 2 and Rust on your system WebView. HLS playback loads on demand.
- **No account, no cloud, no server** — no login, no subscription, no MoonTV ads or trackers.

## Download - Version 3.2.4

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-3.2.4-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-windows-x64.exe) | Single-file app - uses WebView2 |
| Android - universal (recommended) | [MoonTV-3.2.4-android-universal.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-android-universal.apk) | arm64-v8a + armeabi-v7a - phones, tablets and TV |
| Android - arm64-v8a | [MoonTV-3.2.4-android-arm64-v8a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-android-arm64-v8a.apk) | Modern 64-bit phones |
| Android - armeabi-v7a | [MoonTV-3.2.4-android-armeabi-v7a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-android-armeabi-v7a.apk) | Older 32-bit devices |
| Linux (x64) | `MoonTV-3.2.4-linux-x64.deb` / `.rpm` / `.AppImage` | WebKitGTK 4.1 + GStreamer plugins required (GitHub release) |
| macOS 12+ (universal) | `MoonTV-3.2.4-macos-universal.dmg` / `.app` | Intel + Apple Silicon; ad-hoc signed (not notarized), allow in Privacy & Security (GitHub release) |
| iPhone / iPad (experimental) | `MoonTV-3.2.4-ios-unsigned.ipa` | Unsigned; install with Sideloadly or AltStore and a free Apple ID (7-day expiry) (GitHub release) |
| Checksums | [SHA256SUMS-3.2.4.txt](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/SHA256SUMS-3.2.4.txt) | SHA-256 for every file |

- **Windows:** run the EXE. SmartScreen may warn because the EXE is not Authenticode-signed - choose **More info -> Run anyway** for official downloads. Requires Windows 10/11 with WebView2.
- **Android:** open the APK and allow install from your browser or file manager. Requires Android 7.0+. All APKs share MoonTV's production signing key (v2 + v3, versionCode `3002004`), so updates install in place and keep profiles, My List, downloads and settings.
- **Linux:** install the `.deb` or `.rpm`, or make the `.AppImage` executable. Your distribution needs WebKitGTK 4.1 and the usual GStreamer plugins.
- **macOS:** open the `.dmg` and drag MoonTV to Applications. The build is ad-hoc signed (not notarized), so on first launch use Finder -> right-click Open, or allow it in System Settings -> Privacy & Security. Requires macOS 12 or newer.
- **iPhone / iPad (experimental):** the unsigned `.ipa` is for Sideloadly/AltStore with a free Apple ID (7-day expiry). Local network access, HTTP streams and background audio are enabled; native HLS playback is used where WebKit cannot run hls.js.
- **Verify or mirror:** the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json) lists the current version and checksums; full notes are in [Releases](docs/releases.md).
## Documentation

| Guide | What it covers |
|---|---|
| [User guide](docs/user-guide.md) | Getting started, playback, downloads, TV setup and shortcuts |
| [FAQ](docs/faq.md) | Accounts, privacy, updates, platforms and content sources |
| [Releases](docs/releases.md) | Current release, downloads and install notes |
| [Changelog](docs/changelog.md) | Version history |
| [Privacy](docs/privacy.md) | What stays on your device and what leaves it |
| [Security](docs/security.md) | Signing, update verification and reporting |

## Support

- **RedotPay:** [p.redotpay.com/m/kcXxuorVTp](https://p.redotpay.com/m/kcXxuorVTp) — also available as a QR code in Settings → Support.
- **Discord:** [discord.gg/V95V5hQuVZ](https://discord.gg/V95V5hQuVZ)
- **Support:** [discord.gg/mynpM4vYTC](https://discord.gg/mynpM4vYTC)
- **Feedback:** [discord.gg/Dp8w946pxg](https://discord.gg/Dp8w946pxg)
- **Suggest an idea:** [discord.gg/cNDvaG2Krv](https://discord.gg/cNDvaG2Krv)

## Disclaimer

MoonTV does not host, upload or store media. Catalog, tracker and subtitle features use public APIs; playback comes from independent third-party sources and may be unavailable or region-restricted. Use MoonTV only with sources you are legally allowed to access.

© 2026 MoonTV.

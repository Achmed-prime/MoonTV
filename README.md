<p align="center">
  <img src="screens/banner.jpg" alt="MoonTV: Every kind of story. One quiet place.">
</p>

<p align="center">
  <a href="https://github.com/Achmed-prime/MoonTV/releases/latest">
    <img src="https://img.shields.io/badge/Download-MoonTV%20for%20Windows%20%7C%20Android%20%7C%20Linux%20%7C%20macOS%20%7C%20iOS-f2c66d?style=for-the-badge&logo=windows&logoColor=white&labelColor=0b0805" alt="Download MoonTV for Windows, Android, Linux, macOS and iOS">
  </a>
</p>

<p align="center">
  <a href="https://github.com/Achmed-prime/MoonTV/releases/latest"><img src="https://img.shields.io/github/v/release/Achmed-prime/MoonTV?label=latest&color=f2c66d" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Android-7.0%2B-3ddc84" alt="Android 7.0 and up">
  <img src="https://img.shields.io/badge/Linux%20%C2%B7%20macOS%20%C2%B7%20iOS-3.2.7-f2c66d" alt="Linux, macOS and iOS">
  <img src="https://img.shields.io/badge/account-not%20required-f2c66d" alt="No account required">
  <img src="https://img.shields.io/badge/price-free-f2c66d" alt="Free">
</p>

<p align="center">
  <b>Every kind of story. One quiet place.</b><br>
  Movies, TV and anime in one calm app: a full-featured player, offline downloads, 28 themes,
  trackers and Watch Party - with no account, no server and no ads.
</p>

![MoonTV home](screens/home.jpg)

<p align="center"><sub>The spotlight hero now fills the window with high-resolution artwork, with Continue Watching, Trending and Top Rated right below.</sub></p>

## Movies, TV and anime in one home

Three feeds - **Movies**, **TV** and **Anime** - share one spotlight hero and clean, predictable rows: Continue Watching, Trending Today, Top Rated, Recently Released and Airing Schedule. Genre chips start compact with **Pick For Me**; search covers all three with instant suggestions, filters and **People & Studios** pages.

Every title gets its own page: logo, rating, genres, cast, trailer, More Like This and OP / ED themes. TV pages list seasons with episode stills, air dates and overviews - on phones a scrollable season row sits right above the episodes.

![MoonTV title details](screens/details.jpg)

<p align="center"><sub>A title page for Game of Thrones: sharp artwork, logo, seasons, Play, Trailer, Saved, cast and episodes.</sub></p>

## Subtitles from one trusted source

OpenSubtitles v3 tracks are shared across every direct source alongside each source's own provider subtitles - stream/HLS captions and provider VTT tracks - with duplicates removed. Every language row in the Subtitles drawer is a real full-height button - press anywhere on it, on touch or with a remote - with expandable release versions, timing offset, auto-translate and caption styling.

The player handles HLS and MP4 up to 4K: adaptive quality, SUB / DUB and embedded audio tracks, Night Mode loudness levelling, volume boost, auto-skip for intro / recap / outro, Up Next countdown, sleep timer, speed, 2x hold-to-seek, A-B loop, frame step, Picture-in-Picture, DLNA cast, Ambilight and background playback on Android. Press `?` for the keyboard shortcut sheet.

![MoonTV player](screens/player.jpg)

<p align="center"><sub>The Subtitles drawer while Black Clover plays: full-box language rows, OpenSubtitles versions and translation.</sub></p>

## Made for your phone and TV

The Android build covers phones, tablets, Android TV, Google TV and Fire TV. Phones get bottom-tab navigation, gesture controls, a sticky Play bar and a season selector above the episodes that scrolls sideways and is focusable by touch and D-pad. On TV, five-card rows, a multi-row vertical episode grid and the native remote bridge keep D-pad navigation predictable.

<table>
  <tr>
    <td width="33%"><img src="screens/phone-home.jpg" alt="MoonTV on Android - home"></td>
    <td width="33%"><img src="screens/phone-details.jpg" alt="MoonTV on Android - title details"></td>
    <td width="33%"><img src="screens/phone-season.jpg" alt="MoonTV on Android - episodes with the season selector"></td>
  </tr>
  <tr>
    <td align="center"><b>Home</b><br><sub>Spotlight hero and Continue Watching</sub></td>
    <td align="center"><b>Title pages</b><br><sub>Sticky Play bar, cast, trailer and seasons</sub></td>
    <td align="center"><b>Season selector</b><br><sub>Scrollable pills above the episodes</sub></td>
  </tr>
</table>

## A first-run that feels like MoonTV

MoonTV opens with the real MoonTV logo - the gold crescent, play mark and wordmark with their native glow on a dark cinema backdrop - skippable with a tap or any key, and reduced-motion aware. On first run, **Welcome setup** opens reliably right after the splash: name, age group, country and language, then interests and genres, then theme and layout. Everything can be changed later, and Welcome setup can be replayed from **Settings → System & About**.

<table>
  <tr>
    <td width="50%"><img src="screens/splash.jpg" alt="MoonTV launch splash"></td>
    <td width="50%"><img src="screens/welcome.jpg" alt="MoonTV Welcome setup"></td>
  </tr>
  <tr>
    <td align="center"><b>Launch splash</b><br><sub>The real MoonTV lockup with its golden glow - about 1.5 seconds, tap or press any key to skip</sub></td>
    <td align="center"><b>Welcome setup</b><br><sub>Name, age group, country and language on first run</sub></td>
  </tr>
</table>

## Make it yours

28 themes - **Moonrise** by default - with dark and light palettes, Manual / Auto / Random switching, top bar or Left Spine Rail, Auto / TV / Desktop / Phone layout modes, interface fonts, zoom, text size, official title logos, an ambient idle slideshow and Reduce Motion. Home rows can be toggled and reordered, sections hidden, and episode cards restyled with stills, fade, status chips or filler badges.

## Everything MoonTV does

**Player**
- HLS and MP4 through a localhost Rust stream proxy, preferred quality from Auto to 4K / 360p, native-only built-in resolvers (VixSrc, VidSync, HDHub, VidApi, KissKH, MyCima, plus direct anime sources), source health checks and automatic retry.
- Refresh the current page by pulling down on phone, with the top-bar Refresh button (also D-pad focusable on TV) or with F5; pages warm their artwork on entry so posters and hero art are ready immediately.
- Audio tracks, SUB / DUB for anime, Night Mode, volume boost, and an audio panel that always reflects what is actually playing.
- Skip Intro / Recap / Outro with auto-skip delay, Up Next countdown, Auto-Play Next Episode and pre-resolved next episodes.
- Sleep timer, A-B loop, frame step, playback speed, hold-seek at 2x, resume behaviour, saved moments, frame screenshots, Stats for Nerds HUD and three player control styles.
- Subtitles: OpenSubtitles v3 + provider captions/VTT tracks + Cinejoy's subtitle database, best-synced release per language, automatic offset and frame-rate drift correction, timing offset, translation, caption styling and offline subtitles with downloads.
- Gestures on phones, keyboard shortcuts on desktop, D-pad / remote navigation on TV, and background playback with a lock-screen card on Android.

**Library**
- Local profiles with an optional PIN, avatars and covers; watch stats for time, episodes, finished titles, rewatches, streaks and most rewatched.
- My List with All, Watching, Plan to Watch, Completed and Favorites buckets, split into Movies, TV and Anime sections.
- Continue Watching, Saved Moments, History and Your Stats, plus hidden titles.
- Backup & Restore with tokens redacted, Clear Watch History and Reset Settings.

**Downloads**
- Save movies and episodes for offline playback, or Batch Save a whole season or the next 3 / 5 unwatched episodes.
- Downloads stay grouped per title with posters and episode stills; download quality, full video downloads and storage live in Rust & Memory.

**Trackers**
- AniList (username + optional token, two-way progress and list sync, friends), MyAnimeList import, Trakt.tv device-code login with scrobbling and watchlist sync, and optional Simkl.
- Direct connections only - tracker tokens stay in local storage.

**Together**
- **Watch Party:** create or join with a 10-character room code; play, pause, seek and episode changes stay in sync (public ntfy.sh relay, no MoonTV server).
- **Wi-Fi Sync:** pair two devices with a 6-digit PIN and sync Continue Watching, progress, My List and collections both ways over home Wi-Fi.
- **Couch Remote:** control the PC player from your phone - play / pause, steps, volume, fullscreen, search and exit.
- **MoonTV Community:** Discord links, your community profile card, friends and public profile sharing (off by default).

**Look and feel**
- 28 themes with Moonrise default, dark and light palettes, Auto day / night switching and Random per launch.
- Top bar or Left Spine Rail, Auto / TV / Desktop / Phone layout modes, interface font, zoom, text size, title language and official logos.
- Reduce Motion / Instant UI, navigation sounds, row ordering, episode tile style, upcoming-episode handling and hidden sections.

**Updates and data**
- Signed in-app update checks on Windows and Android; Portable Data Mode on Windows keeps data beside the EXE.
- No MoonTV account, no cloud sync, no ads and no analytics - profiles, lists, downloads and settings stay on your device.

## Download and install

| Platform | Version | File | Notes |
|---|---|---|---|
| Windows 10/11 (x64) | 3.2.7 | [MoonTV-3.2.7-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-windows-x64.exe) | Single file - needs WebView2 (built into Windows 11 and most Windows 10) |
| Android 7.0+ | 3.2.7 | [universal](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-android-universal.apk) - [arm64-v8a](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-android-arm64-v8a.apk) - [armeabi-v7a](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-android-armeabi-v7a.apk) | Phones, tablets, Android TV, Google TV and Fire TV - signed with the same release key as 3.2.6 |
| Linux x64 | 3.2.7 | [AppImage](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-linux-x64.AppImage) - [.deb](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-linux-x64.deb) - [.rpm](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-linux-x64.rpm) | WebKitGTK 4.1 + GStreamer plugins |
| macOS 12+ | 3.2.7 | [.dmg](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-macos-universal.dmg) - [.app.zip](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-macos-universal-app.zip) | Universal (Intel + Apple Silicon), ad-hoc signed - not notarized |
| iPhone / iPad | 3.2.7 | [unsigned .ipa](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-ios-unsigned.ipa) | Experimental - sign with Sideloadly or AltStore and a free Apple ID |
| Checksums | 3.2.7 | [SHA256SUMS-3.2.7.txt](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/SHA256SUMS-3.2.7.txt) | SHA-256 for every 3.2.7 file |

1. **Windows:** download the EXE and run it. Windows may show SmartScreen (the EXE is not Authenticode-signed) - choose **More info → Run anyway**.
2. **Android:** download an APK, open it and allow installs from your browser or file manager. Updates install over the existing app and keep your data.
3. **Linux / macOS:** install the `.deb` / `.rpm` or run the `.AppImage`; open the `.dmg` and drag MoonTV to Applications (first launch: right-click → Open; it is ad-hoc signed). **iPhone / iPad:** see [Platform notes](docs/user-guide.md#platform-notes) for signing the unsigned `.ipa`.
4. **Updates:** MoonTV checks for a new version when it starts. You can also use **Settings → System & About → Check for updates**.

## Safety

- Every update is signed (Ed25519) and checksummed (SHA-256). MoonTV refuses any update whose signature does not match the key built into the app.
- Updates download only over HTTPS.
- No MoonTV account, no telemetry, no ads and no cloud sync. Profiles, lists, downloads and settings stay on your device; Portable Data Mode keeps them beside the EXE.
- MoonTV contacts public catalog, tracker and subtitle services (TMDB, AniList, MyAnimeList, Trakt, Simkl, OpenSubtitles). Playback comes from independent third-party sources that are not hosted by MoonTV.
- Tracker and API tokens stay on your device and are redacted from exported backups.
- MoonTV does not host or store media. Use it only with sources you are legally allowed to access.

## Problems or ideas

Open an [issue](https://github.com/Achmed-prime/MoonTV/issues) or join the [MoonTV Discord](https://discord.gg/V95V5hQuVZ). In the app, **Settings → Support** has links for Discord, Support, Feedback, Suggest an idea and RedotPay.

[User guide](docs/user-guide.md) - [FAQ](docs/faq.md) - [Changelog](docs/changelog.md) - [Release notes](docs/releases.md) - [Privacy](docs/privacy.md) - [Security](docs/security.md) - [Support MoonTV](https://p.redotpay.com/m/kcXxuorVTp)

<p align="center">
  <img src="screens/logo.svg" width="56" alt="MoonTV logo"><br>
  <sub>2026 MoonTV</sub>
</p>

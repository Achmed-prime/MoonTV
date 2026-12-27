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

MoonTV is a free, quiet home for **movies, TV series and anime**. Browse a curated catalog, read rich title pages, play with the built-in player, build your own library, download for offline watching and connect optional trackers — with **no MoonTV account, no server, no ads and no trackers**.

> **Public showcase & documentation.** This repository contains the website, screenshots, branding and guides. The application source code is not published here.

---

## Download — Version 3.2.4

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV-3.2.4-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-windows-x64.exe) | Single-file app, uses Microsoft Edge WebView2 |
| Android — universal (recommended) | [MoonTV-3.2.4-android-universal.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-android-universal.apk) | arm64-v8a + armeabi-v7a; phones, tablets, Android TV, Google TV, Fire TV |
| Android — arm64-v8a | [MoonTV-3.2.4-android-arm64-v8a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-android-arm64-v8a.apk) | Smaller download for modern 64-bit phones |
| Android — armeabi-v7a | [MoonTV-3.2.4-android-armeabi-v7a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-android-armeabi-v7a.apk) | For older 32-bit devices |
| Linux (x64) | [`.deb`](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-linux-x64.deb) · [`.rpm`](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-linux-x64.rpm) · [`.AppImage`](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-linux-x64.AppImage) | Needs WebKitGTK 4.1 and the usual GStreamer plugins |
| macOS 12+ (universal) | [`.dmg`](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-macos-universal.dmg) · [`.app.zip`](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-macos-universal-app.zip) | Intel + Apple Silicon; ad-hoc signed (not notarized) |
| iPhone / iPad (experimental) | [MoonTV-3.2.4-ios-unsigned.ipa](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/MoonTV-3.2.4-ios-unsigned.ipa) | Unsigned; install with Sideloadly or AltStore and a free Apple ID (7-day expiry) |
| Checksums | [SHA256SUMS-3.2.4.txt](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.4/SHA256SUMS-3.2.4.txt) | SHA-256 for every file in the release |

All builds are also on the [GitHub release page](https://github.com/Achmed-prime/MoonTV/releases/tag/v3.2.4). The Windows EXE and Android APKs are also served from the [MoonTV mirror](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/README.txt).

- **Windows:** run the EXE. SmartScreen may warn because the EXE is not Authenticode-signed — choose **More info → Run anyway** for official downloads. Requires Windows 10/11 with WebView2.
- **Android:** open the APK and allow installs from your browser or file manager. Requires Android 7.0+. All APKs share MoonTV's production signing key (v2 + v3, versionCode `3002004`), so updates install in place and keep profiles, My List, downloads and settings.
- **Linux:** install the `.deb` or `.rpm`, or make the `.AppImage` executable. Your distribution needs WebKitGTK 4.1 and the usual GStreamer plugins.
- **macOS:** open the `.dmg` and drag MoonTV to Applications (or unzip the `.app.zip`). The build is ad-hoc signed (not notarized), so on first launch use Finder → right-click Open, or allow it in System Settings → Privacy & Security. Requires macOS 12 or newer.
- **iPhone / iPad (experimental):** the unsigned `.ipa` is signed on your own computer with a free Apple ID using Sideloadly or AltStore (7-day expiry). Requires iOS 14 or newer and a Windows PC or Mac with Apple's device drivers. Local network access, HTTP streams and background audio are enabled; native HLS playback is used where WebKit cannot run hls.js. The iOS build has not been tested on physical iPhone hardware yet.
- **Verify:** checksums are in `SHA256SUMS-3.2.4.txt` and the signed [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json). Android and Windows in-app updates verify the signed manifest and SHA-256 hashes before installing.

---

## Features

### Browse & discover
- **Movies, TV and Anime** feeds, each with its own spotlight hero: title logo or title, rating, year, runtime, genres, synopsis, **Play**, **+ My List**, carousel arrows and a progress line.
- **Curated rows:** Continue Watching, Recently Aired / Recently Released, Trending, Top Rated, Upcoming, My List, new-on-streaming premieres, an Anime **Airing Schedule** and next-episode countdowns.
- **Genre bar:** **Pick For Me**, All, popular genres and a **More** toggle that expands the full list in place.
- **Upcoming episodes** show `AIRS MON DD` and stay locked until their local release day; unaired episodes can be hidden from cards.
- **Optional TMDB API key** (Settings → Sources, stored only on your device) adds real season and episode names, air dates, overviews, stills, **Upcoming** rows with release dates, **Trending Today** and **Egyptian / Turkish series** rows.
- **Official title logos**, episode badges, hidden titles, anime title language (English / Romaji / Native) and your own **Row ordering**.
- **No algorithmic shelves** — no "For You" or "Because you watched…" rows. You choose which rows appear.

### Search
- One search across **Movies, TV and Anime**.
- With an empty search box, the **Movies / TV / Anime / All** pills show the same titles, order and cache as those category pages; **All** mixes the three lists.
- **Instant suggestions** built only from recents, your local library/cache and already-returned live results (no extra provider calls), with match highlighting, type tag and year.
- **Recent searches** with per-chip remove and **Clear all**; zero-result searches offer local **"Try one of these"** chips.
- **Filters:** type, genre, sort (Best Match, Top Rated, Newest, A-Z) and **Grouped** results by Movies / TV / Anime.
- **People & Studios** band: cast and director filmography plus studios.
- Clear empty, offline and error states with **Clear filters** / **Retry**; an on-screen TV keyboard option; Android TV voice search; the phone keyboard closes when a result opens.

### Title pages
- Backdrop artwork, title logo or title, status, rating, year, genres, runtime and synopsis.
- Actions: **Play**, **Trailer** (when available), **My List**, season selector, audio and subtitle preferences, and **SUB / DUB** for anime.
- **Episodes** with stills, titles, air dates, overviews, watched progress and per-episode download buttons; **Batch Save** a whole season or **Download Next 3 / 5 Unwatched Episodes**.
- **Cast & Voice Actors**, **More Like This** and official **OP / ED themes** (anime).
- On phones, a sticky bottom bar keeps **Play / SUB / + List** in reach.

### Player
- **Playback:** HLS and MP4 through MoonTV's localhost proxy. Direct sources play in MoonTV's native player; embedded third-party players are used only as a fallback.
- **Sources:** choose from available resolvers and server streams, with source priority, health probes, failover timeouts, automatic fallback and a **Direct HLS / MP4 only** mode.
- **Quality:** persistent **Preferred quality** (Auto, 4K, 1080p, 720p, 480p, 360p) caps adaptive HLS and starts playback on a matching source; server quality streams are listed per source.
- **Audio:** SUB / DUB for anime, preferred audio language, embedded audio tracks, **Audio volume boost** and **Night Mode** loudness normaliser.
- **Subtitles:** preferred language, several release versions per language, automatic pick of the synced version, provider-timeline sync, per-title timing offset (`-0.5s / 0 / +0.5s`), frame-rate drift correction, **auto-translation**, full caption styling (font, weight, size, colour, edge, opacity, background, bottom distance), offline subtitles and clickable language rows.
- **Skip & next:** Skip Intro / Recap / Outro buttons and auto-skip with a configurable delay, auto-skip filler episodes (Anime), **Next Episode**, Up Next card with countdown, **Auto-Play Next Episode** and next-episode pre-resolve.
- **Playback tools:** speed control, frame step, A-B section loop, sleep timer, hold-to-seek 2.0x, resume behaviour, seek step, duration display, player control style (Bar / Compact / Minimal).
- **Picture:** default video fit, picture presets, filter levels, **Ambilight** ambient colour glow, video display mode (Performance / Compatible) and player size presets.
- **More Tools:** save a **Moment** (scene bookmark), PNG frame screenshot, **Stats for Nerds** HUD, **Picture-in-Picture / Mini Player**, **Cast to Smart TV (DLNA)**, **Watch Party sync** and **Pin window always-on-top** on desktop.
- **Desktop:** mouse and keyboard controls, grouped `?` / `F1` shortcut cheat sheet (Playback, Seek, Volume, Display, Extras), HUD feedback for every action and a PC controls card on first play.
- **Phone gestures:** swipe in the centre to seek, swipe vertically in the left/right quarters for brightness and volume, double-tap the sides to step, double-tap the centre to play/pause, pinch to zoom, swipe down to close the player; optional auto-landscape on play, auto Picture-in-Picture on Home swipe and press-and-hold 2.0x.
- **TV & remote:** native D-pad / OK / Back handling, short OK opens the focused card, long OK opens quick actions, Left/Right hold-to-seek, focusable seek bar, auto-focus on Skip / Next Episode, five-card rows, TV search keyboard, Android TV voice search and a top bar that only returns at the top. TV and Fire TV devices default to the **Compatible** video layer, and audio-only streams automatically retry an H.264 HLS level or switch to the next source.
- **Android background playback:** a foreground playback service with a lock-screen / notification card showing poster, title and episode, play/pause, previous/next and Close. Audio keeps playing with the screen off or the app in the background; Android 13+ asks for notification permission on first playback.

### Library & profiles
- **Multiple local profiles** with cover and avatar from device photos or built-in artwork, a display name, an optional 4-digit PIN lock and one-tap switching.
- **Profile overview:** watch time, episodes watched, finished titles, rewatches, watch-day streak, what you watch by type, in progress, last watched, most rewatched and hours watched.
- **Profile tabs:** Community & Friends, Continue Watching, **My List**, **Saved Moments**, **Downloads**, **History** and **Your Stats**.
- **My List:** buckets for **All, Watching, Plan to Watch, Completed and Favorites**. My List, Continue Watching, Downloads and Saved Moments split into **Movies, TV and Anime** sections with counts; bucket filters apply inside the My List sections, and downloads still group episodes per title.
- **Saved Moments:** bookmark favourite scenes from the player; each moment remembers its type and shows under the matching section.
- **History & stats:** full watch history, per-type totals and a watch-day streak.
- **Clear Watch History:** removes Continue Watching, watched history, episode marks and the streak on that device while keeping My List, bookmarks, downloads, profiles and settings.
- **Backups:** **Back up now** / **Restore from backup** include profiles, lists, progress, settings and downloads (portable data mode); tracker and API tokens are redacted from exported backups.

### Offline downloads
- Save **movies and individual episodes** with their artwork; posters and episode stills stay visible without internet.
- **Batch Save** queues a whole season or the next 3 / 5 unwatched episodes.
- **Download quality**, **Full video downloads** and **Offline storage** controls in Settings; download progress appears on the title page and in **Profile → Downloads**.
- Downloaded content plays offline from the native player; removing a download deletes only that title's local files.

### Trackers
- **AniList** — username plus optional token, two-way episode progress and list sync, friends and private messages.
- **MyAnimeList** — public list and stats import from your MAL username.
- **Trakt.tv** — device-code login, scrobbling and watchlist sync, live friends; optional **Simkl**.
- Trackers connect directly to their own APIs. There is no MoonTV account or server in between, and tokens stay in local app storage.

### Friends, Watch Party & Community
- **Friends & Watch Party:** tracker friends with presence, activity and one-tap Watch Party, plus Find / Connect shortcuts.
- **Watch Party:** create or join with a 10-character room code; play, pause, seek and episode changes follow the host almost instantly, and guests autoplay when the host changes episode while playing.
- **MoonTV Community:** opt-in public profile sharing (off by default) with a handle, bio and shared profile card, plus official Discord links for support, feedback and suggestions. Community and Watch Party use the public ntfy.sh relay — no MoonTV server — and the app explains the privacy trade-off before you enable sharing.

### Wi-Fi Sync & Couch Remote
- **Wi-Fi Sync:** one role per device — a paired client with **Switch to Host**, or an active host with **Stop Sync Host** and a 6-digit PIN. Devices on the same Wi-Fi discover each other, pair once, and auto-sync Continue Watching, watched progress, episode marks, My List, buckets and collections both ways while both apps are open. No cloud login; the PIN stays on your devices.
- **Couch Remote:** turn your phone into a remote for MoonTV on your PC. Open **Settings → Network → PC Remote Receiver** on the PC (it finds the PC automatically on the same Wi-Fi or you enter host + PIN), then control playback with Prev / Play-Pause / Next, -10s / +10s, Fullscreen, Volume, Mute, send a search query to the PC screen, and exit the player on the PC.

### Themes & appearance
- **28 handcrafted themes:** **Moonrise** (default) plus dark and light palettes. Pick manually, **Auto** (daylight palette 07:00–19:00, night palette 19:00–07:00) or **Random** (one pick per launch).
- **Appearance:** top bar or slim left spine rail, layout mode (Auto / TV / Desktop / Phone), start tab, desktop launch window, visible navigation sections, interface zoom, text size, interface font, anime title language, official title logos, ambient idle slideshow, search layout, profile page layout, hero auto-rotate, **Reduce motion / Instant UI**, navigation sounds, Continue Watching row, pin My List on browse feeds, Recently Aired / Trending / Top Rated / Airing Schedule toggles, row ordering, episode badges and tile style, and **Hidden titles**.
- Design tokens drive every screen, so themes, focus rings and typography stay consistent across the app.

### Platforms & performance
- **Windows 10/11 (x64):** single-file app on WebView2, centered window on launch, custom title bar, always-on-top mini window, **MoonTV** audio sessions labelled with the app icon in the Windows Volume mixer, and a richer media card with poster, playback state and position.
- **Android 7.0+:** phones and tablets, Android TV, Google TV and Fire TV (tvOS-style 5-card rows, D-pad bridge, native voice search, TV keyboard); background playback; external links open through the Android intent bridge; exports save to `Downloads/MoonTV`.
- **Linux (x64):** `.deb`, `.rpm` and `.AppImage` builds (WebKitGTK 4.1 + GStreamer).
- **macOS 12+:** universal `.dmg` / `.app` for Intel and Apple Silicon (ad-hoc signed, not notarized).
- **iPhone / iPad (experimental):** unsigned `.ipa` for Sideloadly / AltStore (iOS 14+, free Apple ID 7-day signature).
- **Engine:** Tauri 2 + Rust on the system WebView. HLS playback loads on demand, the localhost Rust proxy handles HLS / Range requests, and low-RAM mode, HLS buffer profile, pre-resolve, catalog memory cap and cache stats are adjustable in **Settings → Rust & Memory**.
- **Smooth pages:** directional page transitions, feed stagger, skeleton crossfade and in-place list updates; everything becomes instant with Reduce Motion. Player loading rings use JavaScript with an elapsed-seconds timer, so they keep moving even when OS animations are off.

### Privacy, updates & data
- **No MoonTV account, server, cloud sync, analytics, ads or sponsored placements.** Profiles, history, My List, downloads and settings live on your device.
- Optional connections only: AniList, MyAnimeList, Trakt.tv / Simkl, Wi-Fi Sync, Couch Remote, Watch Party and Community — each off until you turn it on.
- **Signed updates:** Ed25519-signed update manifests and SHA-256 package checks; in-app update checker and download gate on Windows and Android; installing a new APK over the old one keeps your data.
- **Portable data mode** on Windows keeps app data beside the EXE; **Export Diagnostics** saves a JSON report (including playback and display details) to your Downloads folder.
- **Data controls:** Clear Watch History, Reset Settings (two-tap confirmation), Backup & Restore, and Welcome setup to replay onboarding.

---

## Every screen

| Screen | What you can do there |
|---|---|
| **Welcome setup** | First-run onboarding: choose visible sections, theme and starting tab. Replay it any time from Settings → System & About → Welcome setup. |
| **Home** | Movies / TV / Anime tabbed feed with the spotlight hero, genre bar and Pick For Me, Continue Watching, curated rows (Recently Released / Aired, Trending, Top Rated, Upcoming, new on streaming), My List and the Anime Airing Schedule. |
| **Movies · TV · Anime** | Dedicated category feeds with genre filters, endless rows, title cards with ratings and episode badges; each tab keeps its scroll position and loaded artwork when you switch away. |
| **Search** | Search every catalog with Popular pills, instant suggestions, recent searches, type / genre / sort / grouped filters and the People & Studios band. |
| **Title details** | Artwork, synopsis and metadata; Play, Trailer, My List, season and SUB/DUB controls; Episodes with stills, progress and downloads; Batch Save; Cast & Voice Actors; More Like This; OP/ED themes. |
| **Player** | Full-screen or windowed playback with OSD controls, seek bar with chapters and buffer, skip buttons, Up Next card, plus drawers for Episodes, Sources, Quality & Video, Audio, Subtitles and More Tools (Settings tab + tools). |
| **Profile → Overview & Account** | Profile hero and cover, watch statistics, streak, Friends & Watch Party strip, quick pills for Watch Party, Couch Remote, Saved Moments, Downloads and Community, plus edit/switch profile and settings shortcuts. |
| **Profile tabs** | Community & Friends, Continue Watching, My List (buckets + Movies/TV/Anime sections), Saved Moments, Downloads, History and Your Stats. |
| **MoonTV Community** | Official Discord links, your community profile card, opt-in public sharing, friends, friend activity and public community profiles. |
| **Watch Party** | Create a room, share the 10-character code, or join one to sync playback with friends. |
| **Wi-Fi Couch Remote** | Turn the phone into a remote for MoonTV on your PC: find the PC or enter host + PIN, then use playback, volume, fullscreen and search buttons. |
| **Settings** | Two-pane settings: Appearance, Themes, Playback, Subtitles, Sources, Network, Rust & Memory, AniList, MyAnimeList, Trakt.tv, Wi-Fi Sync, Community Privacy, System & About and Support. |
| **Wi-Fi Sync** | Start a PIN-protected sync host or pair with another device; auto-sync progress and My List over local Wi-Fi. |
| **Offline Downloads** | Downloaded movies and episodes grouped by title, with storage info, play and remove actions. |
| **System & About** | Build info, update checker, backup & restore, Clear Watch History, Reset Settings, Welcome setup and keyboard & remote shortcuts. |
| **On-screen Windows** | Custom title bar (profile, offline, tracker pill, pin always-on-top, minimise/maximise/close), PC shortcut card on first playback, and Update gate when a new version is available. |

## What's new in 3.2.4

Wi-Fi Sync now uses one role per device (paired client with **Switch to Host**, or active host with **Stop Sync Host**); Android plays in the background with a lock-screen / notification card; Windows labels its audio sessions in the Volume mixer and shows a richer media card; Search gains instant suggestions and Popular pills that match the Movies / TV / Anime pages; My List, Continue Watching, Downloads and Saved Moments split into Movies, TV and Anime sections; the PC player gets a grouped `?` / `F1` shortcut sheet and keeps shortcuts after mouse clicks; pages and lists animate more smoothly with Reduce Motion respected; and Linux `.deb` / `.rpm` / `.AppImage`, macOS 12+ universal `.dmg` / `.app` and an experimental unsigned iOS `.ipa` join the release.

Full history: [Changelog](docs/changelog.md).

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/home.png" alt="MoonTV desktop home screen with the spotlight hero and curated rows" /><br/>
      <sub><b>Home</b> · spotlight hero, genre bar and curated rows</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/details.png" alt="MoonTV title details with synopsis, seasons, episodes and cast" /><br/>
      <sub><b>Title details</b> · synopsis, seasons, episodes and cast</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/search.png" alt="MoonTV search across movies, TV and anime" /><br/>
      <sub><b>Search</b> · movies, TV and anime in one place</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/player.png" alt="MoonTV player showing Dune with subtitles and the source, audio, quality, subtitle and speed controls" /><br/>
      <sub><b>Player</b> · subtitles, source, audio, quality and speed controls</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/settings.png" alt="MoonTV Settings - Appearance pane with navigation, layout and launch options" /><br/>
      <sub><b>Settings</b> · two-pane settings with 14 sections</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/profile.png" alt="MoonTV profile with watch stats, trackers, Wi-Fi Sync and Couch Remote" /><br/>
      <sub><b>Profile</b> · watch stats, community and library shortcuts</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/community.png" alt="MoonTV Community page with Discord links, profile card and public sharing settings" /><br/>
      <sub><b>MoonTV Community</b> · Discord links, profile card and sharing</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/themes.png" alt="MoonTV themes settings with 28 dark and light palettes" /><br/>
      <sub><b>28 themes</b> · Moonrise plus handcrafted dark and light palettes</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/couch-remote.png" alt="MoonTV Wi-Fi Couch Remote screen with playback, volume and search controls" /><br/>
      <sub><b>Couch Remote</b> · control MoonTV on your PC from your phone</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/watch-party.png" alt="MoonTV Watch Party dialog with create and join by room code" /><br/>
      <sub><b>Watch Party</b> · create or join with a room code</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/player-shortcuts.png" alt="MoonTV PC keyboard shortcut sheet inside the player" /><br/>
      <sub><b>PC shortcuts</b> · grouped cheat sheet with ? or F1</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/phone-home.png" alt="MoonTV on Android — home screen" /><br/>
      <sub><b>Phone home</b> · five-tab bar and artwork hero</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" align="center">
      <img src="assets/screenshots/phone-details.png" alt="MoonTV on Android — title details" width="230" /><br/>
      <sub><b>Phone details</b> · sticky Play bar</sub>
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/phone-profile.png" alt="MoonTV on Android — profile" width="230" /><br/>
      <sub><b>Phone profile</b> · stats, watch party and downloads</sub>
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/phone-mylist.png" alt="MoonTV on Android — My List grouped into TV, Movies and Anime sections with counts" width="230" /><br/>
      <sub><b>My List by type</b> · TV, Movies and Anime sections</sub>
    </td>
  </tr>
</table>
<p align="center">
  <img src="assets/screenshots/phone-mylist-anime.png" alt="MoonTV on Android — Anime section in My List with a new-episode card" width="230" /><br/>
  <sub><b>Anime section</b> · each type keeps its own heading and count</sub>
</p>

## Documentation

| Guide | What it covers |
|---|---|
| [User guide](docs/user-guide.md) | Every screen, feature and setting explained |
| [FAQ](docs/faq.md) | Accounts, privacy, updates, platforms, downloads and content sources |
| [Releases](docs/releases.md) | Current release, downloads and install notes |
| [Changelog](docs/changelog.md) | Version history |
| [Privacy](docs/privacy.md) | What stays on your device and what leaves it |
| [Security](docs/security.md) | Signing, update verification and reporting |

## Support

- **RedotPay:** [p.redotpay.com/m/kcXxuorVTp](https://p.redotpay.com/m/kcXxuorVTp) — also available as a QR code in Settings → Support.
- **Discord:** [discord.gg/V95V5hQuVZ](https://discord.gg/V95V5hQuVZ) · **Support:** [discord.gg/mynpM4vYTC](https://discord.gg/mynpM4vYTC) · **Feedback:** [discord.gg/Dp8w946pxg](https://discord.gg/Dp8w946pxg) · **Suggest an idea:** [discord.gg/cNDvaG2Krv](https://discord.gg/cNDvaG2Krv)

## Disclaimer

MoonTV does not host, upload or store media. Catalog, tracker and subtitle features use public APIs; playback comes from independent third-party sources and may be unavailable or region-restricted. Some embedded sources are third-party players with their own controls. Use MoonTV only with sources you are legally allowed to access.

© 2026 MoonTV.

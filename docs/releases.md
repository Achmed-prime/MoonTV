# Releases

## MoonTV 3.2.3 - Maintenance update (includes all 3.2.2 fixes) (current)

- **Maintenance update:** no functional changes beyond 3.2.2; version bump (`3.2.3` / Android versionCode `3002003`) so everyone on 3.2.2 receives the latest build through in-app updates.
- **Included from 3.2.2:** Subtitle sync for every language, collapsible subtitle language rows, local-date episode unlock, new-on-streaming RECENTLY RELEASED row, centered PC window, PC Skip fix, larger PC icon.
- **Centered PC window:** the Windows app opens centered on the screen on normal launch.
- **RECENTLY RELEASED TV row without a TMDB key:** TVMaze-backed "New on streaming" row on home and TV shows fresh premieres like Harry Potter out of the box.
- **Episodes unlock on the displayed local date:** `AIRS DEC 27` unlocks at local midnight Dec 27, not hours later at US-Eastern/UTC midnight.
- **Collapsible language rows:** Subtitles -> Tracks shows language rows only; click a language for its best-synced version or expand the chevron to see all versions.
- **Provider-timeline subtitle sync:** VixSrc's ~15s intro ident made all external subtitles 14-16s off; MoonTV now uses the provider's official captions as timing ground truth (e.g. `English · VixSrc Stream`) and maps every other version onto the stream timeline automatically.
- **Subtitles match the scene on every TV & Movie:** each language lists several release-labelled versions (WEBRip/WEB-DL/BluRay/HDTV/DVDRip) instead of one arbitrary track; auto-pick scores them against the episode's IntroDB recap/title/credits anchors, auto-shifts constant offsets and corrects 23.976/25/29.97 FPS drift. The chosen release is remembered per show.
- **Per-title timing sync:** `-0.5s / 0 / +0.5s` controls at the bottom of Subtitles -> Tracks are saved for that title only.
- **Preferred quality on the player:** persistent Auto / 4K / 1080p / 720p / 480p / 360p control in Quality & Video; playback starts on a matching source and HLS is capped to that tier.
- **PC Skip button fixed:** Skip Intro / Recap / Outro no longer pauses playback after skipping on Windows; Cancel X has the same guard.
- **PC icon logo about 28% larger** (~50% of the icon width), phone icon unchanged.
- Includes all 3.2.1 fixes (Fire TV / Fire Stick Compatible default, audio-only auto-recovery, diagnostics). Android versionCode `3002003` / versionName `3.2.3`. Older releases stay available alongside 3.2.3.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.2.3.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.2.1 - Fire TV / Fire Stick video fix (previous)

- **TV / Fire TV defaults to Compatible:** Fire TV, Fire Stick and Android TV use the software-safe Compatible video layer by default, removing the hardware-composited layer that caused black screens and audio-only playback. Choose Performance explicitly on the device if you want the GPU layer.
- **Audio-only streams recover automatically:** when a stream plays sound but decodes no video frames, MoonTV forces the best H.264 HLS level, then switches to the next direct server automatically (and pauses instead of showing a black screen if no backup exists). TV HLS caps levels to the player size.
- **Export Diagnostics now includes playback details:** WebView user agent, device/display mode, H.264/HEVC/AV1 decoder support, HLS codecs, video size and decoded frame counts.
- Includes all 3.2.0 fixes (Next Episode autoplay, episode/audio/Watch Party switches). Android versionCode `3002001` / versionName `3.2.1`. Older releases stay available alongside 3.2.1.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.2.1.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.2.0 - Next Episode autoplay fix (previous)

- **Next Episode starts automatically:** pressing **Next Episode** while an episode is playing now starts the next episode instead of staying on the loading screen until you press Play. The player's own pause of the old stream while switching was being treated as a viewer pause, so the new stream loaded paused; switch pauses are now tracked separately.
- **Fixed for every episode or stream switch:** picking another episode from the in-player episode list, switching anime SUB/DUB when streams are re-resolved, and Watch Party guests changing episode while the host is playing now autoplay. Real pauses still keep the next source paused.
- Includes all 3.1.9 fixes (Settings audit, real exports, native anime titles, PC icon matches phone). Android versionCode `3002000` / versionName `3.2.0`. Older releases stay available alongside 3.2.0.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.2.0.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.1.9 - Settings audit fixes, real exports, native anime titles, PC icon matches phone (previous)

- **Reduce motion / Instant UI is complete:** also pauses hero auto-rotation, makes feed row arrows jump instantly and skips the profile-switch delay.
- **Feed changes apply immediately:** Recently Aired / Trending / Top Rated / Schedule toggles, row ordering, title logos, Continue Watching and My List update without restarting. The Profile -> Library layout crash is fixed.
- **Settings only show what works:** desktop nav/side-rail/launch-window/PC receiver/search-layout rows are hidden on phones; Android-only auto-landscape and auto-PiP are hidden on Windows; Side rail animation appears only with Left Spine Rail.
- **Exports that really save:** Back up now and Export Diagnostics save to `Downloads/MoonTV` on Android (MediaStore) and `Downloads` on Windows, showing the real saved path.
- **Safer resets and honest trackers:** Reset Settings asks for two-tap confirmation and restores hidden nav sections; MAL no longer claims Connected after a failed import; DoH is labelled diagnostic-only; Anime Native titles, AnimeTV.mx on/off toggle and favorite-source head-start wait now work.
- **PC icon matches the phone icon:** Windows EXE/installer/taskbar icons rebuilt from the Android adaptive launcher icon. Old local build artifacts, retired fonts and unused files cleaned up.
- Includes all 3.1.8 fixes (TMDB episodes/rows, US premiere dates, Clear Watch History, removable recent searches, Android external links). Android versionCode `3001009` / versionName `3.1.9`. Older releases stay available alongside 3.1.9.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.9.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.1.8 - New premieres on TV (TMDB episodes & rows) + Clear Watch History (previous)

- **New premieres unlock on release day:** TV air dates use the US calendar premiere date, so the new **Harry Potter** series unlocks `The Boy Who Lived` and `The Sorting Hat` (December 25 US) immediately and plays through VixSrc Direct HLS while later episodes stay locked as `AIRS ...` - even without a TMDB key. With a valid TMDB API key in Settings -> Sources, TV details also read TMDB season episodes and air dates (names, overviews, stills, runtime).
- **Real Recently Released / Trending Today rows:** TV and Movies use TMDB `discover` (newest first-air dates up to today) and `/trending/day` when a valid TMDB key is saved, so brand-new shows appear at the top of RECENTLY RELEASED on release day. Cinemeta rows remain the fallback without a key.
- **Clear Watch History:** new Settings -> System & About button (tap twice to confirm) removes Continue Watching, watched history, watched/skipped episode marks and the watch-day streak on that device while keeping My List, bookmarks, downloads, recent searches, profile and settings.
- **Recent searches removable:** each Recent search chip has its own `x` remove button and there is a `Clear all` button next to the RECENT heading.
- **Android external links fixed:** Discord (Join / Support / Feedback / Suggest an idea), RedotPay and tracker links now open in the browser through a native Android intent bridge.
- Includes all 3.1.7 fixes (Egyptian/Turkish MyCima direct source, Wikidata Arabic titles without a TMDB key, no-source notice, Subtitles settings dropdown/scroll fix). Android versionCode `3001008` / versionName `3.1.8`. Older releases stay available alongside 3.1.8.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.8.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.1.7 - Egyptian/Turkish source fix + Subtitles scroll fix (previous)

- **Egyptian and Turkish playback fixed:** MyCima Arabic Direct outranks western backup servers for Arabic/Turkish titles (priority 128), is validated with a `Range: bytes=0-0` request before listing and retries once from a fresh page fetch, so playback no longer starts on a dead 404 embed.
- **Arabic titles even without a TMDB key:** English-titled Arabic/Turkish cards are recognised from Cinemeta language/country metadata, and MyCima resolution also searches the Arabic title looked up on Wikidata from the IMDb id (`Special Case` -> `حالة خاصة`, `Golden Boy` / Yalı Çapkını -> `الطائر الرفراف`). A saved TMDB key adds TMDB alternative titles too.
- **Clear source notice:** when no direct Arabic/Turkish source is found, the player, embed hint and Source drawer say so instead of silently leaving a 404 backup.
- **Subtitles settings no longer scroll by themselves:** the subtitle dropdown owns remote/keyboard navigation, keeps focus, ignores background D-pad movement while open, throttles held repeats, debounces focus reveal, and Back closes the open dropdown first. Phone Settings keeps its scroll position while changing subtitle options; weight and translation-engine buttons update in place.
- Includes all 3.1.6 and 3.1.5 fixes. Android versionCode `3001007` / versionName `3.1.7`. Older releases stay available alongside 3.1.7.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.7.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.1.6 - No image reload + Arabic source (previous)

- Keeps one rendered feed DOM per tab (Movies / TV / Anime / Home) so switching tabs reuses loaded poster images and restores scroll.
- Added MyCima Arabic Direct (Arabic/Egyptian and Turkish drama direct MP4 resolution).
- Includes 3.1.5 and 3.1.4 fixes. Android versionCode `3001006` / versionName `3.1.6`. Older releases stay available.

## MoonTV 3.1.5 - Clean artwork, TMDB rows & search fix (previous)

**Every kind of story. One quiet place.** Artwork and catalog update:

- **Blank poster cards removed from search:** dead Cinemeta/Metahub artwork (like the posterless Dexter results) is verified server-side and dropped, or replaced with a real TMDB poster when a TMDB API key is saved.
- **Settings → Sources → TMDB API key (optional):** paste a free TMDB v3 API key locally to unlock **UPCOMING** rows with release dates (e.g. `JAN 15, 2027`) and **EGYPTIAN SERIES** / **TURKISH SERIES** rows on Home and the Movies/TV feeds. The key stays on your device.
- **Search field contrast fixed:** selecting text like “dexter” no longer turns the search box white-on-white; the input stays dark/transparent with a theme-colored selection highlight.
- Includes all 3.1.4 updates: RedotPay support (uploaded QR + `https://p.redotpay.com/m/kcXxuorVTp`), Discord buttons **Join Discord · Support · Feedback · Suggest an idea**, refreshed MoonTV Discord layout, posterless title details, strict Arabic subtitles (never Persian), TV timeline focus and volume controls, and no silent fallback to blank embedded servers.
- Android versionCode `3001005` / versionName `3.1.5`. Older releases, tags, assets and Discord #releases posts stay available alongside 3.1.5.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.5.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json). All APKs use the same production signing key, so updates install in place and keep profiles, My List, downloads and settings.

### Highlights

- Dead posters removed from search; optional TMDB poster fallback.
- Upcoming release dates + Egyptian and Turkish series rows when a TMDB API key is saved in Settings → Sources.
- Search box/selection stays dark and readable.
- RedotPay support QR and exact decoded link in Settings → Support.
- Join Discord, Support, Feedback and Suggest an idea buttons in Settings → Support and the Community Discord card.
- Moonrise design language, Sora / Manrope / JetBrains Mono typography and 28 themes.
- Movies, TV and Anime only: Music, Manga and Open Cinema filler removed.
- Phone bottom bar reduced to five tabs: Search, Movies, TV, Anime, Profile.
- Current artwork hero preserved; no algorithmically personalised rows.
- TV remote, focus, seek-bar and voice-search improvements built in.
- HLS playback support loads on demand for a lighter startup.

### Install

- **Windows:** run the EXE. SmartScreen may warn because the EXE is not Authenticode-signed; choose **More info → Run anyway** if you downloaded it from this page or the official GitHub release. No separate WebView2 runtime download is needed on Windows 10/11.
- **Android:** open the APK and allow install from your browser/file manager. Update over the existing MoonTV install to keep your data. The universal APK is recommended on TV and when unsure.
- **Requirements:** Windows 10/11 with WebView2; Android 7.0+.

## MoonTV 3.1.4 - RedotPay support + Discord refresh (previous)

- Replaced Ko-fi with RedotPay using the uploaded QR code, **Open RedotPay** and **Copy link** for <https://p.redotpay.com/m/kcXxuorVTp>.
- Discord buttons became **Join Discord**, **Support**, **Feedback** and **Suggest an idea**; MoonTV Discord refreshed with Splash Screen, Information & Chats and VC categories.
- Fixed posterless title details, Arabic/Persian subtitle mix-ups, TV timeline focus and volume controls, and silent fallback to blank embedded servers.
- Android versionCode `3001004` / versionName `3.1.4`.

## Release history

Current and previous releases stay available on GitHub Releases, and Discord #releases keeps its history. The website changelog keeps a concise history of each version.

# Releases

## MoonTV 3.1.2 - Moonrise (current)

**Every kind of story. One quiet place.** Brand update: the app icon, Android TV banner, README cover, website icon and social preview now use the original gold crescent-and-play mark from `android-tv/tv_banner.png`. Includes all 3.1.1 TV remote fixes (seek lock-up, auto-focus for Skip Intro / Skip Outro / Play Next Episode, native voice search), all 3.1.0 upcoming episode AIRS dates/locks and the movable TV seek bar, the 3.0.1 fixes and all 3.0.0 Moonrise changes. Android versionCode `3001002`. Previous releases 3.1.1, 3.1.0, 3.0.1 and 3.0.0 remain available on GitHub.

## MoonTV 3.1.1 - TV seek lock, CTA focus & native voice search

Repeated forward/back seeking no longer traps the TV controller, **Skip Intro / Skip Outro** and **Play Next Episode** take focus as soon as they appear, and voice search uses Android's native speech recognizer with permission handling and a system voice-input fallback. Android versionCode `3001001`.

## MoonTV 3.1.0 - Upcoming episode dates & TV timeline scrubbing

Future series episodes show **AIRS MON DD** and stay locked like anime; the player seek bar can be focused with the TV remote and moved with Left/Right. Android versionCode `3001000`.

## MoonTV 3.0.1 — TV follow-up fixes

Fixes for the Android TV keyboard dismissing itself, player seek/focus when controls are hidden, first Up/Down volume jumps, subtitle-settings focus loss and TV slider stepping. Android versionCode `3000001`.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.0.0.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json). All APKs use the same production signing key as previous MoonTV releases, so updates install in place and keep profiles, My List, downloads and settings.

### Highlights

- Moonrise design language, Sora / Manrope / JetBrains Mono typography and 28 themes.
- Movies, TV and Anime only: Music and Manga hubs removed.
- Phone bottom bar reduced to five tabs: Search, Movies, TV, Anime, Profile.
- Current hero design preserved; no algorithmically personalised rows.
- TV remote fixes from 2.5.2–2.5.5 protected and tested.
- HLS playback support loads after the app shell for a lighter startup.
- Rebuilt website and documentation.

### Install

- **Windows:** run the EXE. SmartScreen may warn because the EXE is not Authenticode-signed; choose **More info → Run anyway** if you downloaded it from this page or the official GitHub release. No separate WebView2 runtime download is needed on Windows 10/11.
- **Android:** open the APK and allow install from your browser/file manager. Update over the existing MoonTV install to keep your data. The universal APK is recommended on TV and when unsure.
- **Requirements:** Windows 10/11 with WebView2; Android 7.0+.

### Updating from 2.5.5

Install the 3.0 APK or EXE as above. Your profiles, Continue Watching, My List, downloads, tracker connections and settings stay in place. Music and Manga tabs disappear; previously saved files are not deleted automatically.

## Release cleanup policy

Starting with 3.0, only the current release is kept publicly on GitHub and in Discord #releases. Older release posts, tags and assets are removed when a new major version ships, while the website keeps this concise release history.

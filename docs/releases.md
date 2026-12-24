# Releases

## MoonTV 3.1.6 - No image reload + Arabic source (current)

- **No poster reload when switching Movies / TV / Anime:** each tab keeps its rendered feed DOM and scroll position; returning reuses the same loaded poster images.
- **MyCima Arabic Direct source:** searches MyCima by title, selects the matching season/episode page (tested live on حالة خاصة episode 10) and resolves the direct MP4 stream. Helps Egyptian/Arabic and Turkish drama titles play.
- Includes all 3.1.5 fixes (dead-poster cleanup, TMDB API key rows for Upcoming + Egyptian/Turkish series, search contrast) and 3.1.4 RedotPay/Discord/playback/TV fixes.
- Android versionCode `3001006` / versionName `3.1.6`. Older releases stay available alongside 3.1.6.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.6.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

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

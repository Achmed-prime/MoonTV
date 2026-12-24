# Releases

## MoonTV 3.1.3 - Moonrise (current)

**Every kind of story. One quiet place.** Cleanup + brand update:

- **Open Cinema removed** from Movies, search, details and stream resolution — no more Tears of Steel, Sintel or Big Buck Bunny filler rows. Movies now shows only real catalog rows.
- **Original MoonTV brand restored:** the app icon, Android TV banner, README cover, website icon and social preview use the original gold crescent-and-play mark from `android-tv/tv_banner.png`.
- **TV remote fixes:** repeated forward seek no longer traps the controller, **Skip Intro / Skip Outro** and **Play Next Episode** take focus automatically, the seek bar can be focused and moved with Left/Right, and native Android voice search is wired to Android's speech recognizer.
- **Upcoming episode dates:** future series episodes show **AIRS MON DD** and stay locked like anime (Dexter: Resurrection E9/E10 fixed).
- Android versionCode `3001003` / versionName `3.1.3`. Only this current release is kept on GitHub and Discord #releases.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.3.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json). All APKs use the same production signing key, so updates install in place and keep profiles, My List, downloads and settings.

### Highlights

- Moonrise design language, Sora / Manrope / JetBrains Mono typography and 28 themes.
- Movies, TV and Anime only: Music, Manga and Open Cinema filler removed.
- Phone bottom bar reduced to five tabs: Search, Movies, TV, Anime, Profile.
- Current artwork hero preserved; no algorithmically personalised rows.
- TV remote, focus, seek-bar and voice-search improvements built in.
- HLS playback support loads on demand for a lighter startup.
- Rebuilt website and documentation.

### Install

- **Windows:** run the EXE. SmartScreen may warn because the EXE is not Authenticode-signed; choose **More info → Run anyway** if you downloaded it from this page or the official GitHub release. No separate WebView2 runtime download is needed on Windows 10/11.
- **Android:** open the APK and allow install from your browser/file manager. Update over the existing MoonTV install to keep your data. The universal APK is recommended on TV and when unsure.
- **Requirements:** Windows 10/11 with WebView2; Android 7.0+.

## Release cleanup policy

Only the current release is kept publicly on GitHub and in Discord #releases. Older releases, tags, assets and release posts are removed when a new version ships. The website changelog keeps a concise history.

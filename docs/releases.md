# Releases

## MoonTV 3.1.4 - RedotPay support (current)

**Every kind of story. One quiet place.** Support update:

- **RedotPay support replaces Ko-fi** (PayPal-backed Ko-fi is unavailable in Tunisia). The Support pane keeps the Discord and community rows and adds the uploaded RedotPay QR code, **Open RedotPay**, and **Copy link** for <https://p.redotpay.com/m/kcXxuorVTp>.
- **Discord buttons:** Settings → Support and the Community Discord card now offer **Join Discord**, **Support**, **Feedback** and **Suggest an idea** (Discord bug reports renamed to Support, and the feedback forum added to the app).
- **MoonTV Discord refreshed:** Splash Screen (#welcome, #rules), Information & Chats (#announcements, #releases, #feedback, #suggestions, #general, #support, #anime-talk, #off-topic) and VC (General, Radio).
- **Playback & TV fixes:** posterless titles open details instead of “Title not found”; Arabic subtitles never fall back to Persian/Farsi; the TV timeline keeps focus after seeking; TV volume adjusts with the remote; auto-fallback skips embedded servers instead of switching silently to a blank one.
- Includes the 3.1.3 Open Cinema removal, original `android-tv/tv_banner.png` branding, 3.1.1 TV seek and voice-search fixes, 3.1.0 upcoming episode dates and seek bar, 3.0.1 TV fixes and MoonTV 3.0 Moonrise.
- Android versionCode `3001004` / versionName `3.1.4`. Older releases, tags, assets and Discord #releases posts stay available alongside 3.1.4.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.4.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json). All APKs use the same production signing key, so updates install in place and keep profiles, My List, downloads and settings.

### Highlights

- RedotPay support QR and exact decoded link in Settings → Support.
- Join Discord, Support, Feedback and Suggest an idea buttons in Settings → Support and the Community Discord card.
- Fixed posterless title details, Arabic/Persian subtitle mix-ups, TV timeline focus and volume controls, and silent fallback to blank embedded servers.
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

## Release history

Current and previous releases stay available on GitHub Releases, and Discord #releases keeps its history. The website changelog keeps a concise history of each version.

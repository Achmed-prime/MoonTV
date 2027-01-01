# MoonTV FAQ

## Is MoonTV free? Do I need an account?

Free, and no MoonTV account. Profiles, watch history, My List, downloads and settings stay on your device. AniList, MyAnimeList, Trakt.tv and Simkl are optional tracker connections.

## Does MoonTV need a PC server or a subscription?

No. MoonTV is server-free. Wi-Fi Sync and Couch Remote work directly between your devices on your home network. There is no MoonTV login or subscription.

## Does MoonTV show ads or track users?

No ads, sponsored placements, analytics or trackers in MoonTV itself. Every built-in movie, TV and anime source is a direct HLS/MP4 stream that plays in MoonTV's own player - embedded third-party iframe players are not used.

## Which download is for my device?

| Device | Version | Download |
|---|---|---|
| Windows 10/11 (x64) | 3.2.7 | `MoonTV-3.2.7-windows-x64.exe` (WebView2) |
| Android / Android TV / Google TV / Fire TV | 3.2.7 | `MoonTV-3.2.7-android-universal.apk` (or the smaller `arm64-v8a` / `armeabi-v7a` builds) |
| Linux (x64) | 3.2.7 | `MoonTV-3.2.7-linux-x64.deb`, `.rpm` or `.AppImage` (WebKitGTK 4.1 + GStreamer) |
| macOS 12+ | 3.2.7 | `MoonTV-3.2.7-macos-universal.dmg` or `MoonTV-3.2.7-macos-universal-app.zip` |
| iPhone / iPad (experimental) | 3.2.7 | `MoonTV-3.2.7-ios-unsigned.ipa` (Sideloadly / AltStore, free Apple ID, 7-day expiry) |

Every platform is version 3.2.7: OpenSubtitles v3 and provider captions/VTT tracks are all offered as subtitle sources, subtitle language rows are full-box buttons, KissKH joins the Movies & TV resolvers and Cinejoy's subtitle database is added as an extra subtitle source, the desktop hero fills the window with higher-resolution artwork and no blur-until-loaded, phones get a scrollable season selector above the episodes, a launch splash with the real MoonTV logo and its golden glow is followed by a reliable first-run Welcome setup, and catalog feed caches are versioned so old cached feeds are replaced on first launch. All Android APKs share one production signing key, so updates install in place and keep your data.

## How do offline downloads work?

Choose **Download** on a movie or episode, or **Batch Save** a season or the next 3 / 5 unwatched episodes. Downloads keep their artwork, appear under **Profile → Downloads** grouped by title, and play offline. Download quality and offline storage live in **Settings → Rust & Memory**.

## How do trackers, Wi-Fi Sync, Couch Remote and Watch Party work?

- **Trackers:** AniList, MyAnimeList, Trakt.tv and Simkl connect directly from **Settings**; tokens stay on your device.
- **Wi-Fi Sync:** one host device with a 6-digit PIN; clients pair once and progress, episode marks and My List merge both ways over local Wi-Fi.
- **Couch Remote:** open the receiver on your PC (**Settings → Network → PC Remote Receiver**), then connect from the phone (**Profile → Couch Remote**).
- **Watch Party:** create or join with a 10-character room code. Playback state goes through the public ntfy.sh relay (no MoonTV server) — share codes only with people you trust.

## How do subtitles and translation work?

Pick a language and version in the player's **Subtitles** drawer. MoonTV auto-picks the best-synced version, and you can shift timing, auto-translate, restyle captions and keep subtitles with offline downloads.

## How do updates work?

On Windows, run the new EXE. On Android, install the new APK over the app or use **Settings → System & About → Check for updates** — profiles, My List and downloads stay. In-app updates verify a signed manifest and SHA-256 hash before installing.

## Why does Windows SmartScreen warn me?

The EXE is not Authenticode-signed. Download only from the official GitHub release or R2 link, and choose **More info → Run anyway** if prompted.

## How do I install MoonTV on iPhone or iPad?

On a Windows PC or Mac, install Apple's device drivers and **Sideloadly** (or AltStore), connect and trust the iPhone, then sign the IPA with your own free Apple ID. On iOS 16+ enable **Settings → Privacy & Security → Developer Mode** and trust your Apple ID under **Settings → General → VPN & Device Management**. Free signatures expire after **7 days** — re-sign with the same tool to renew. The iOS build is experimental and has not been tested on physical iPhone hardware yet.

## Where does the content come from?

MoonTV does not host or store media. Catalog and artwork come from public metadata services; playback comes from independent third-party sources. Availability varies by title and region. Use only sources you may legally access.

## How do I back up or move my data?

Open **Settings → System & About → Backup & Restore**. Backups include profiles, lists, progress, settings and downloads (portable data mode), while tracker and API tokens are redacted. On Windows, **Portable Data Mode** keeps app data beside the EXE.

## How do I get support, send feedback or suggest something?

Use **Settings → Support** or the MoonTV Community page: [Support](https://discord.gg/mynpM4vYTC) · [Feedback](https://discord.gg/Dp8w946pxg) · [Suggest an idea](https://discord.gg/cNDvaG2Krv) · [MoonTV Discord](https://discord.gg/V95V5hQuVZ) · [RedotPay](https://p.redotpay.com/m/kcXxuorVTp).

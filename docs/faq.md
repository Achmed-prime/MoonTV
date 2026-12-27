# MoonTV FAQ

## Is MoonTV free? Do I need an account?

MoonTV is free and has no MoonTV account. Profiles, watch history, My List, downloads and settings stay on your device. AniList, MyAnimeList, Trakt.tv and Simkl are optional tracker connections you control from Settings.

## Does MoonTV need a PC server or a subscription?

No. MoonTV is server-free. Tracker connections go directly to the tracker APIs, and Wi-Fi Sync and Couch Remote work directly between your devices on your home network. There is no MoonTV login, in-app chat, cloud progress sync or subscription.

## Does MoonTV show ads or track users?

MoonTV itself has no ads, sponsored placements, analytics or trackers. Some playback sources are third-party embedded players with their own controls and behaviour; choosing a direct HLS/MP4 source plays inside MoonTV's native player with its own subtitles, audio, quality and speed controls.

## Which download is for my device?

| Device | Download |
|---|---|
| Windows 10/11 (x64) | `MoonTV-3.2.4-windows-x64.exe` (WebView2) |
| Android phones, tablets, Android TV, Google TV, Fire TV | `MoonTV-3.2.4-android-universal.apk` (recommended), or the smaller `arm64-v8a` / `armeabi-v7a` APKs |
| Linux (x64) | `MoonTV-3.2.4-linux-x64.deb`, `.rpm` or `.AppImage` (WebKitGTK 4.1 + GStreamer) |
| macOS 12+ | `MoonTV-3.2.4-macos-universal.dmg` or `MoonTV-3.2.4-macos-universal-app.zip` |
| iPhone / iPad (experimental) | `MoonTV-3.2.4-ios-unsigned.ipa` (Sideloadly/AltStore, free Apple ID, 7-day expiry) |

## Which Android file should I install?

- **Universal APK** — recommended when unsure; works on 64-bit phones, older 32-bit devices, Android TV, Google TV and Fire TV.
- **arm64-v8a** — smaller download for modern 64-bit phones.
- **armeabi-v7a** — for older 32-bit devices.

All use the same production signing key, so updates install in place and keep your data.

## How do offline downloads work?

Open a movie or an episode and choose Download — or **Batch Save** a whole season or the next 3 / 5 unwatched episodes. Downloads keep their artwork, appear under **Profile → Downloads** grouped by title, and play offline from the native player. Download quality, full video downloads and offline storage live in **Settings → Rust & Memory**.

## How do trackers work?

Open **Settings → AniList / MyAnimeList / Trakt.tv** to connect accounts. AniList supports username + optional token, two-way progress and list sync, friends and private messages. MyAnimeList imports your public list and stats. Trakt.tv supports device-code login, scrobbling, watchlist sync and live friends; Simkl is optional. Tokens stay in local app storage and are redacted from exported backups.

## How do Wi-Fi Sync, Couch Remote and Watch Party work?

- **Wi-Fi Sync:** one device hosts with a 6-digit PIN; the other enters the host or picks it from auto-discovery. Only one role per device: a paired client shows **Switch to Host**, an active host shows **Stop Sync Host**. Progress, episode marks, My List and buckets merge both ways while both apps are open on the same Wi-Fi.
- **Couch Remote:** open the receiver on your PC (**Settings → Network → PC Remote Receiver**), then connect from your phone (**Profile → Couch Remote**) by auto-discovery or host + PIN.
- **Watch Party:** create a room or join with a 10-character code. Playback state travels through the public ntfy.sh relay (no MoonTV server), so anyone who knows the code can see playback state — share it only with people you trust.

## How do subtitles and translation work?

Subtitles draw from several release versions per language and auto-pick the version that matches the stream's timing, correcting offsets and frame-rate drift. You can shift timing per title or by default, auto-translate to your target language, restyle captions and keep subtitles with offline downloads. The player's **Subtitles** drawer lists every language and version; **Settings → Subtitles** holds the defaults.

## How do updates work?

On Windows, download and run the new EXE. On Android, install the new APK over the existing app or use **Settings → System & About → Check for updates**. Existing profiles, My List and downloads stay on the device. In-app updates verify a signed manifest and SHA-256 hash before installing.

## Why does Windows SmartScreen warn me?

The EXE is not Authenticode-signed. Download it only from the official GitHub release or R2 link, and choose **More info → Run anyway** if prompted. In-app updates verify the signed manifest and SHA-256 hash before installing.

## How do I install MoonTV on iPhone or iPad?

1. Download the unsigned `.ipa` from the release on a Windows PC or Mac.
2. Install Apple's device drivers (Apple Devices or iTunes from apple.com) and Sideloadly (or AltStore).
3. Connect and unlock the iPhone, tap **Trust This Computer**, then sign the IPA with your own free Apple ID in Sideloadly.
4. On iOS 16+ enable **Settings → Privacy & Security → Developer Mode** and restart, then trust your Apple ID under **Settings → General → VPN & Device Management**.

Free Apple ID signatures expire after **7 days** — re-sign with the same tool to continue (data is kept when reinstalling over the existing app). Requires iOS 14 or newer. The iOS build is experimental and has not been tested on physical iPhone hardware yet.

## Where does the content come from?

MoonTV does not host or store media. Catalog and artwork come from public metadata services such as AniList, Jikan, Cinemeta, TVMaze and TMDB. Playback comes from independent third-party sources. Availability and regional access vary; use only sources you may legally access.

## How do I back up or move my data?

Open **Settings → System & About → Backup & Restore**. Backups include local profiles, lists, progress, settings and downloads (portable data mode), while tracker and API tokens are redacted from exported backups. On Windows, **Portable Data Mode** keeps app data beside the EXE.

## Why do some search results disappear or use a different poster?

Some catalog entries point to dead artwork URLs (404). MoonTV checks artwork before showing results and drops dead entries instead of showing blank tiles. If you save a free **TMDB API key** in **Settings → Sources**, MoonTV can fetch a real TMDB poster fallback and also unlocks Upcoming release dates plus Egyptian and Turkish series rows. Keep your key private — it stays on your device.

## How do I get support, send feedback or suggest something?

Use the buttons in **Settings → Support** or the MoonTV Community page: **Support** (<https://discord.gg/mynpM4vYTC>), **Feedback** (<https://discord.gg/Dp8w946pxg>) and **Suggest an idea** (<https://discord.gg/cNDvaG2Krv>), or join the MoonTV Discord: <https://discord.gg/V95V5hQuVZ>. Support via RedotPay: <https://p.redotpay.com/m/kcXxuorVTp>.

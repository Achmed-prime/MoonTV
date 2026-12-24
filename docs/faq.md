# MoonTV FAQ

## Is MoonTV free? Do I need an account?

MoonTV is free and has no MoonTV account. Profiles, watch history, My List, downloads and settings stay on your device. AniList, MyAnimeList and Trakt.tv are optional tracker connections you control.

## Does MoonTV need a PC server?

No. MoonTV is server-free. Tracker connections go directly to the tracker APIs, and Wi-Fi Sync / Couch Remote work directly between devices on your home network. There is no email/Google login, in-app chat or cloud progress sync.

## Does MoonTV show ads or track users?

MoonTV itself has no ads, sponsored placements, analytics or trackers. Some playback sources are third-party embedded players with their own controls and behaviour. Choosing a direct HLS/MP4 source plays inside MoonTV's native player instead.

## What happened to Music and Manga?

They were removed in MoonTV 3.0 so the app stays focused on Movies, TV and Anime. Existing profiles and backups still load; removed hubs no longer appear in navigation. Music and Manga files already on disk are not deleted automatically.

## Does MoonTV still have "For You" or "Because you watched…" rows?

No. MoonTV 3.0 deliberately uses curated editorial rows, Continue Watching and your own My List. It does not build behavioural recommendation shelves.

## Why does the hero look familiar in 3.0?

Because it was kept on purpose. The artwork-led spotlight — logo/title, metadata, synopsis, Play + My List, carousel arrows and progress line — is unchanged in structure. 3.0 only updates its typography, spacing and theme colours.

## Which Android file should I install?

- **Universal APK** — recommended when unsure; works on 64-bit phones, older 32-bit devices, Android TV, Google TV and Fire TV.
- **arm64-v8a** — smaller download for modern 64-bit phones.
- **armeabi-v7a** — for older 32-bit devices.

All use the same production signing key, so updates install in place and keep your data.

## Why does Windows SmartScreen warn me?

The EXE is not Authenticode-signed. Download it only from the official GitHub release or R2 link, choose **More info → Run anyway** if prompted. In-app updates verify a signed manifest and SHA-256 hash before installing.

## How do I update?

On Windows, download and run the new EXE. On Android, install the new APK over the existing app or use **Settings → System & About → Check for updates**. Existing profiles and downloads stay on the device.

## The TV remote doesn't select some cards on my Android TV box

MoonTV 2.5.2–2.5.5 added a native Android TV remote bridge so D-pad, OK/Enter, DPAD_CENTER, Space and gamepad A reach the app. In 2.5.5 short OK opens the focused card, Up moves row by row, the top bar returns only at the top, and the on-screen keyboard opens for search on OK. Please make sure you are on 3.0 and report the exact TV model and Android version if a key still fails.

## Where does the content come from?

MoonTV does not host or store media. Catalog and artwork come from public metadata services such as AniList, Jikan, Cinemeta, TVMaze and TMDB. Playback comes from independent third-party sources. Availability and regional access vary; use only sources you may legally access.

## How do I back up or move my data?

Open **Settings → System & About → Backup & Restore**. Backups include local profiles, lists, progress, settings and downloads (portable data mode), while tracker/API tokens are redacted from exported backups.

## Why do some search results disappear or use a different poster?

Cinemeta sometimes lists obscure titles whose artwork URL is dead (404). MoonTV checks artwork before showing results and drops dead entries instead of showing blank tiles. If you save a free **TMDB API key** in **Settings → Sources**, MoonTV can fetch a real TMDB poster fallback, and also unlocks **Upcoming** release dates plus **Egyptian** and **Turkish** series rows. Keep your key private and stored only on your device.

## How do I get support, send feedback or suggest something?

Use the buttons in **Settings → Support** or the Community Discord card: **Support** (<https://discord.gg/mynpM4vYTC>), **Feedback** (<https://discord.gg/Dp8w946pxg>) and **Suggest an idea** (<https://discord.gg/cNDvaG2Krv>), or join the MoonTV Discord: <https://discord.gg/V95V5hQuVZ>.

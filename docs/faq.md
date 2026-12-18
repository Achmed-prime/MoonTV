# MoonTV FAQ

### Do I need a MoonTV account?
No. MoonTV has no MoonTV login and no PC server. Optional tracker connections (AniList, MyAnimeList, Trakt.tv) go directly from your device to those services.

### Is MoonTV free?
MoonTV is independently built and supported by optional tips on [Ko-fi](https://ko-fi.com/moontvapp). There is no subscription.

### Where is my data stored?
Profiles, watch history, My List, downloads, settings and tracker tokens are stored locally on your device in MoonTV’s app data folder. See [Privacy](privacy.md).

### Why does Windows warn when I run MoonTV.exe?
The EXE is not Authenticode-signed, so Windows SmartScreen may show “Unknown publisher”. Download only from the official link on the [README](../README.md) or your own R2 bucket, then choose **More info → Run anyway**. In-app updates are signed and checksum-verified.

### How do I update?
MoonTV checks its signed update manifest automatically and from **Settings → System & About → Check Updates**. On Android the APK is signed with the production key; updates install over the existing app and keep your data.

### Why is a poster blank or showing a title tile?
Some catalog providers return dead artwork URLs. MoonTV filters results with no artwork and shows a themed title tile with a play icon for dead posters, so the grid never shows an empty hole.

### How do I delete a download?
Open **Profile → Offline Downloads** and tap the trash button on the download card, or open the downloaded title’s offline details and tap the trash button in the action bar. The download’s files are removed and queued batch downloads for that title are cleared.

### My tracker friends are not showing on Profile.
1. Connect your tracker in **Settings → AniList / MyAnimeList / Trakt.tv**.
2. Open **Profile → Friends & Watch Party** and tap **Refresh**.
3. Friends come from your tracker account. Use **Find** to browse MoonTV community profiles instead.

### How does Watch Party work?
Open a title in the player → Player tools → **Watch Party** → create a room code, or join a friend’s code. From Profile you can tap the party badge on a friend’s circle to generate a room code and copy an invite. Everyone must open the same title and enter the same code. The room code is the only secret; do not share it publicly.

### Is there a private group chat?
No. MoonTV is server-free. AniList messages are one-to-one chat with AniList friends. The Community Lounge is a public discussion area, and Watch Party syncs playback via room code.

### Which platforms are supported?
- Windows 10/11 (x64)
- Android 7.0+ (arm64-v8a / armeabi-v7a / Universal)

### Can I use MoonTV on multiple profiles?
Yes. Create/switch profiles from the Profile screen. Each profile has its own watch history, My List, downloads and settings on that device.

### Where is the source code?
MoonTV’s source code is not published. This repository contains the public documentation, screenshots and branding assets only.

### How can I support MoonTV?
Visit [ko-fi.com/moontvapp](https://ko-fi.com/moontvapp) or scan the Ko-fi QR code in **Settings → Support** on Windows.

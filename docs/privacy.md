# Privacy

MoonTV is local-first. There is no MoonTV server, account system, cloud database, analytics SDK or crash reporter.

## What stays on your device

- Profiles, names, avatars and cover choices.
- Continue Watching, My List, collections, history, stats, bookmarks and preferences.
- Offline downloads, artwork, local backups and app settings.
- Tracker tokens and API keys, stored in local app storage.

## What leaves your device

MoonTV must contact third-party services to work:

- **Catalog and artwork:** AniList, Jikan, Cinemeta, TVMaze, TMDB and Kitsu.
- **Playback:** the third-party source you choose, usually through MoonTV's localhost proxy. The source, subtitle and artwork servers see your IP address as any website would.
- **Trackers (optional):** AniList, MyAnimeList and Trakt.tv only when you connect an account or trigger a sync.
- **Subtitles:** OpenSubtitles, SubDL or translation providers when you use those features.
- **Discord (optional):** MoonTV reads a public invite's member counts when you open the Support/Community card. Joining Discord happens in your browser.
- **Updates:** GitHub Releases / the MoonTV R2 bucket are contacted to check for updates.

Those services receive your connection like any other website. MoonTV does not upload your profile, watch history or identifiers to a MoonTV-operated server.

## Local network features

- **Wi-Fi Sync** and **Couch Remote** listen on your local network only while enabled. Pairing uses a 6-digit PIN with a lockout after repeated wrong attempts.
- **Watch Party** uses a public ntfy.sh relay when you create or join a room; the app shows a clear public-relay warning in the room dialog.
- **MoonTV Community** profile sharing is opt-in and off by default. Nothing is published to the public relay unless you enable community sharing or post there yourself.

## Removed Music and Manga data

MoonTV 3.0 no longer includes the Music and Manga hubs. Existing profile files load safely and the removed hubs disappear from the UI. Previously saved music or manga offline files are not deleted automatically; you can remove them from the app's data folder if you no longer need them.

## Your choices

- Disconnect trackers at any time in Settings.
- Disable Wi-Fi Sync / Couch Remote / community sharing.
- Use **Clear cache** or export/delete profiles from Settings.
- Uninstalling MoonTV removes its local app data according to your platform's normal behaviour; export a backup first if you want to keep a copy.

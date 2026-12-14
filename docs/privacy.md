# Privacy

MoonTV is designed to work without a MoonTV server or MoonTV account.

## What stays on your device
- Profiles, names, avatars, watch history, Continue Watching, My List, Saved Moments, downloads and settings.
- Tracker credentials and API keys you enter in Settings (stored in the local profile data file).
- Offline download files and cached artwork.

## What leaves your device
- **Catalog and metadata requests** to the providers MoonTV uses for search, artwork, episodes and streams (for example AniList, TMDB/Cinemeta, Trakt, MyAnimeList, OpenSubtitles and configured stream providers).
- **Tracker requests** directly from your device to AniList, MyAnimeList or Trakt.tv when you connect or use those features.
- **Community & Lounge**: public posts, reviews, comments and public profile fields are relayed through public `ntfy.sh` topics. Anyone who knows or guesses a topic can read or post. Do not share private information there.
- **Watch Party**: room state is relayed through a public `ntfy.sh` topic named from the room code. The room code is the only access control.
- **AniList chat**: private messages use your AniList account/token.
- **Embedded video providers**: third-party player pages are loaded in iframes and can see your IP address and set their own cookies/storage under their own privacy policies.

## Backups
**Settings → System & About → Back up now** exports profile data to a JSON file. Exported backups redact tracker tokens and API keys. Keep backups private anyway — they contain your watch history and preferences.

## Local network features
- **Wi-Fi Sync / Couch Remote** run temporary HTTP servers on your local Wi-Fi only while you enable them. They use a 6-digit PIN with a lockout after repeated failures. Traffic is not encrypted on the LAN.
- **Downloads proxy** runs on `127.0.0.1` only and serves files from MoonTV’s downloads folder.

## No tracking or ads by MoonTV
MoonTV does not include analytics, advertising SDKs, or a MoonTV account system. Third-party sites you open in the embedded player or external browser have their own policies.

## Children / Kids mode
Kids mode and profile PINs are convenience controls for shared devices; they are not a security boundary against someone with access to your device’s files.

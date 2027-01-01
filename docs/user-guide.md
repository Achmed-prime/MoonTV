# MoonTV User Guide

MoonTV brings movies, TV and anime together for Windows, Android, Android TV, Linux, macOS and iPhone/iPad. This guide covers every screen, feature and setting.

## Getting started

- Download the build for your device from [Releases](releases.md) or the [releases page](https://github.com/Achmed-prime/MoonTV/releases). Every platform - Windows, Android, Linux, macOS and iPhone/iPad - is current at 3.2.7.
- **Windows:** run the EXE (WebView2 is required). **Android:** open the APK and allow installs from your browser or file manager. **Linux:** install the `.deb` / `.rpm` or make the `.AppImage` executable. **macOS:** open the `.dmg` and drag MoonTV to Applications. **iPhone/iPad:** sign the unsigned `.ipa` with Sideloadly or AltStore and a free Apple ID (see [Platform notes](#platform-notes)).
- A short launch splash showing the real MoonTV logo (gold crescent, play mark and wordmark with their native glow on a dark backdrop) plays while MoonTV starts; tap or press any key to skip it. On first run, **Welcome setup** opens right after it: name, age group, country and language, then interests and genres, then theme and layout. You can replay it any time from **Settings → System & About → Welcome setup**.
- No MoonTV account is needed. Profiles, history, My List, downloads and settings stay on your device.

## Navigation

- **Phone:** five tabs — **Search, Movies, TV, Anime and Profile**. Settings opens from Profile.
- **Desktop / TV:** **Movies, TV and Anime** tabs, plus search, settings and profile in the top bar. You can switch to a slim **Left Spine Rail** and choose the layout mode (Auto / TV / Desktop / Phone).
- **Top bar chips:** Refresh, Profile, Offline (downloads), tracker quick-connect, search, settings and your profile avatar. On Windows the custom title bar also holds pin always-on-top and the window buttons.
- Sections can be hidden in Welcome setup or **Settings → Appearance → Sections in navigation**. Search, Profile and Settings always stay available, and at least one video section stays visible.
- Use **Back** (or Esc on desktop) to return; the top bar and rail follow your layout choice.

## Home

- Switch between **Movies**, **TV** and **Anime** from the top bar on desktop/TV or the bottom bar on phones.
- The artwork-led spotlight hero fills the desktop window with high-resolution background art, a title logo (when available), metadata, synopsis, **Play**, **+ My List**, carousel arrows and a progress line. Artwork is preloaded and decoded before it is shown, so the hero swaps in sharp with no blur. Use the arrows or swipe to move through featured titles.
- Below the hero: **Continue Watching** when you have progress, your next-episode countdowns, **Recently Aired / Recently Released**, **Trending**, **Top Rated**, **Upcoming**, **My List** and an **Airing Schedule** on Anime.
- The genre bar starts compact: **Pick For Me**, **All**, five popular genres and **More**. Expand it in place to see every genre.
- Rows can be toggled and reordered in **Settings → Appearance** (Continue Watching row, Recently Aired & Trending rows, Row ordering, Pin My List on browse feeds).
- Upcoming episodes show `AIRS MON DD` and stay locked until their local release date; unaired episodes can be hidden from cards.
- MoonTV does not add algorithmic "For You" or "Because you watched…" shelves. The rows are curated and predictable.
- **Refresh:** pull down at the top of a page on a phone to refresh, press the **Refresh** button in the top bar on desktop or with a TV remote D-pad, or press **F5**. The current page reloads from the catalog without losing your place when nothing changed.
- **Artwork loads on entry:** hero art and visible posters are warmed as soon as a page opens and kept in a bounded decoded-image memory cache (smaller in Low-RAM mode), so pages and title cards appear with their images already in place. Rows keep end padding so the last card is never clipped.

## Movies, TV and Anime feeds

- Each tab is its own feed with genre filters, endless rows and title cards showing rating, year, runtime and episode badges.
- Each tab keeps its rendered feed and scroll position when you switch away, so posters do not reload.
- With an optional free **TMDB API key** saved in Settings → Sources, TV and Movies also gain real **Upcoming** dates, **Trending Today**, **Egyptian series** and **Turkish series** rows, plus season and episode names, air dates, overviews and stills on title pages.

## Search

- Search across **Movies, TV and Anime** from the Search tab/icon.
- With an empty box, the **All / Movies / TV / Anime** pills show the same titles, order and cache as those category pages; **All** mixes the three lists.
- **Suggestions** appear as you type, built only from recents, your local library/cache and live results already returned (no extra provider calls). **Enter** or the magnifier runs the search and closes the keyboard; tapping outside or scrolling results dismisses it; TV Down moves from the search bar into results.
- **Recent searches** can be removed one by one (`x`) or with **Clear all**. Zero-result searches offer local "Try one of these" chips.
- **Filters:** type, genre, sort (Best Match, Top Rated, Newest, A-Z) and **Grouped** results by Movies / TV / Anime.
- **People & Studios** appears below results for cast/director filmography and studio catalogs.
- Empty, offline and error states have a clear message and an action (**Clear filters**, **Retry**). On phones the keyboard closes when you open a result. TV has an on-screen keyboard option; Android TV adds native voice search.

## Title details

- Backdrop artwork, title logo or title, status, rating, year, genres, runtime and synopsis.
- A compact action row: **Play**, **Trailer** (when available), **My List**, season selector, and audio/subtitle preferences; anime adds **SUB / DUB**.
- **Episodes** show stills, titles, air dates, overviews, watched progress and per-episode download buttons. Use **Batch Save** for a whole season or **Download Next 3 / 5 Unwatched Episodes**.
- On phones and tablets (outside the desktop layout), a horizontally scrollable row of **season pills** sits above the Episodes list. Tap, click or focus them with a D-pad; choosing a season resets the episode page and episode search to the top.
- Below: **Cast & Voice Actors**, **More Like This** and official **OP / ED themes** (anime).
- On phones, **Play / SUB / + List** sits in a sticky bottom bar so the primary action is always in reach.

## Player

### Playback

- MoonTV plays HLS and MP4 through its localhost Rust stream proxy, and every built-in source is a direct stream that plays in MoonTV's native player (embedded third-party iframe players are no longer included).
- The seek bar shows chapters and buffer; the OSD shows title, clock, pin, keyboard shortcuts, lock, sleep timer and more tools.
- **Skip Intro / Recap / Outro** buttons appear when chapter or AniSkip data marks a segment. Auto-skip can run automatically with a configurable delay.
- **Next Episode** starts the next episode immediately; **Up Next** shows a countdown card at the end, and Auto-Play Next Episode continues without input. Next episodes can be pre-resolved while you watch.
- **Preferred quality** (Auto, 4K, 1080p, 720p, 480p, 360p) caps adaptive HLS and starts playback on a matching source when available.
- **Audio:** SUB / DUB choice for anime, preferred audio language, embedded audio tracks, volume boost and **Night Mode** loudness normalising.
- **Picture:** fitted/preset layouts, picture filter levels, **Ambilight** ambient glow, and Performance / Compatible display modes. TV and Fire TV default to **Compatible**, which avoids black screens on TV sticks; audio-only streams automatically retry an H.264 HLS level or switch to the next source.
- **Tools:** playback speed, frame step, A-B section loop, sleep timer, hold-seek at 2.0x, resume behaviour, seek step, duration display and player control styles (Bar / Compact / Minimal).

### Player drawers

- **Episodes:** switch episodes or seasons without leaving the player.
- **Sources:** pick a native direct stream (VixSrc, VidSync, HDHub, VidApi, KissKH, MyCima, custom addon and the direct anime resolvers), see source health, and test sources; every built-in source plays in MoonTV's own player - embedded iframe players are no longer included. Placeholder splash clips and HTML pages are rejected so a dead mirror is never marked online.
- **Quality & Video:** preferred quality, per-source quality streams, picture presets, fit and zoom, Ambilight, display mode and filter levels.
- **Audio:** SUB / DUB, preferred audio language, embedded audio tracks, volume boost and Night Mode. For anime, the checked stream is always what is actually playing: when English (DUB) is unavailable, Japanese (Original · SOFTSUB) is checked and the DUB row is dimmed with "Not available for this episode — playing Japanese (SUB)"; the paused info card reads SUB.
- **Subtitles:** every language row is a full-height button you can click or focus anywhere on the row, with separate translate and expand controls; expand to see OpenSubtitles versions, auto-translation, caption styling and timing offset.
- **More Tools → Settings:** toggles for auto-skip intro/outro/recap/filler, auto-skip delay, Auto-Play Next Episode, Up Next countdown and resume behaviour.
- **More Tools → More Tools:** **Moments, Frame Step & A-B Loop**, **Save Frame Screenshot**, **Stats for Nerds HUD**, **Picture-in-Picture / Mini Player**, **Cast to Smart TV (DLNA)**, **Watch Party Sync** and **Pin Window Always-on-Top** (desktop).

### Subtitles and translation

- **Multiple subtitle sources:** every direct source offers OpenSubtitles v3 tracks alongside its own provider subtitles - stream/HLS captions and provider VTT tracks - deduplicated by URL. Online subtitle search stays OpenSubtitles v3, and provider captions remain the timing reference for aligning external subtitles.
- The **Subtitles** drawer lists each language once; every language row is a single full-height button, so pressing anywhere on it selects the best-synced version. The chevron is its own button that expands every release version, and the Preferred Language card is a full button too.
- MoonTV lists several OpenSubtitles release versions per language and auto-picks the version that matches the episode's timing, correcting constant offsets and frame-rate drift; the chosen version is remembered per show. When scores tie, the release that covers the whole episode wins.
- If your preferred subtitle language is not available, a short toast says which language is playing instead. A track that cannot be loaded never keeps a stale language label. On macOS, captions embedded in an HLS stream are suppressed so only the subtitle you picked is shown.
- Timing offsets (`-0.5s / 0 / +0.5s`) at the bottom of Subtitles → Tracks are saved for that title; the global default lives in **Settings → Subtitles**.
- **Auto-translate** converts subtitles to your target language. Caption styling covers font family, weight, size, colour, edge style, text opacity, background opacity and bottom distance.
- Offline subtitles can be kept with downloads so captions work without internet.
- **Hardsub sources (AnimeHeaven):** those MP4 mirrors have English subtitles burned into the video and are labelled `(Hardsub EN)` in Sources. They cannot be turned off; switching to one shows a notice, and the Subtitles drawer shows the same note. A German/other softsub you pick (from OpenSubtitles) is lifted above the burned-in English line so they do not collide, and when English is selected no second English softsub is stacked on top of the burned-in English.

### Phone gestures

- Swipe in the centre to seek; swipe vertically in the left and right quarters for brightness and volume.
- Double-tap the sides to skip a step; double-tap the centre to play/pause; pinch to zoom.
- Press and hold the video for 2.0x speed (optional), rotate to landscape on play (optional) and auto Picture-in-Picture when swiping Home (optional).
- The **Player Gestures** guide opens on first use.

### Desktop controls and shortcuts

- Click the video to play/pause, double-click for fullscreen, hold to speed up, and use the mouse wheel for volume.
- Keyboard shortcuts keep working after clicking an OSD button or dragging a slider (focused sliders own the arrow keys; mouse drags release focus). Press **?** or **F1** (or the keyboard icon) for the grouped cheat sheet; **Esc** closes the sheet, then panels, then the player. PC shows only the keyboard guide button; phones and TVs keep the hand gesture/remote button.

| Group | Keys |
|---|---|
| Playback | `Space` / `K` Play / Pause · `,` / `.` Frame step (pauses) |
| Seek | `←` / `→` Step (hold to seek faster) · `J` / `L` Step · `0-9` Jump to 0-90% · `Home` / `End` Start / end |
| Volume | `↑` / `↓` Volume · `M` Mute / unmute |
| Display | `F` Fullscreen · `I` Stats for nerds · `S` Save screenshot |
| Extras | `C` Subtitles · `E` Episodes · `B` Saved moments · `Shift + <` / `>` Speed · `?` / `F1` Shortcut sheet · `Esc` Close |

### TV and remote

- D-pad and OK handling from the native Android TV remote bridge: short OK opens the focused card, long OK opens quick actions, **Left/Right** steps and hold-to-seeks, the seek bar is focusable, and focus jumps to **Skip Intro / Skip Outro / Play Next Episode** when they appear.
- In the player, when the controls are visible and nothing is focused, **Up/Down** enters the bottom chip row (last-used chip, else Episodes, else Subtitles) instead of changing volume, and **OK** opens the focused chip. **Left/Right** still seeks, volume changes only while the volume control is focused, and **OK** while the controls are hidden still plays/pauses. The Episodes sheet is a multi-row, vertically scrolling grid on TV so Down walks through episodes.
- Five-card rows on TV, a top bar that returns only when you reach the top, Up moving row by row, the TV search keyboard and native Android TV voice search.
- Back closes sheets, drawers and the player in order.

### Background playback (Android)

- A foreground media-playback service keeps audio running with the screen off or the app in the background.
- The lock-screen and notification card shows the poster, title and episode with play/pause, previous/next and Close. Tapping the notification returns to MoonTV; the paused card can be swiped away. Android 13+ asks for notification permission on first playback.

## Profile & library

- **Overview & Account:** cover and avatar (device photos or built-in artwork), display name, watch stats (watch time, episodes, finished, rewatches, watch-day streak, what you watch by type, in progress, last watched, most rewatched) and quick pills for **Watch Party**, **Couch Remote**, **Saved Moments**, **Offline Downloads** and **MoonTV Community**. Use **Edit profile** for name, avatar, cover and an optional 4-digit PIN lock, and the profile switch button to add or switch local profiles.
- **Profile tabs:** Community & Friends, Continue Watching, **My List**, **Saved Moments**, **Downloads**, **History** and **Your Stats**, each with counts.
- **My List:** buckets **All, Watching, Plan to Watch, Completed, Favorites**. My List, Continue Watching, Downloads and Saved Moments split into **Movies, TV and Anime** sections with counts when present; My List bucket filters apply inside the sections and downloads still group episodes per title.
- **Saved Moments:** scene bookmarks saved from the player's Moments tool; each moment remembers its media type.
- **History & Your Stats:** full watch history and per-type totals. **Settings → System & About → Clear Watch History** removes Continue Watching, watched history, episode marks and the watch-day streak on that device while keeping My List, bookmarks, downloads, profiles and settings.
- **Hidden titles:** titles you hide no longer appear in feeds; manage them in Settings → Appearance → Hidden titles.

## Offline downloads

- Save movies and episodes from details pages, or use **Batch Save** for a season or the next 3 / 5 unwatched episodes.
- Progress appears on the title page and under **Profile → Downloads**, grouped per title with storage information; posters and episode stills stay visible without internet.
- Downloaded titles play offline in the native player. Removing a download deletes only that title's local files.
- **Settings → Rust & Memory** holds download quality, **Full video downloads** and offline storage controls.

## Community, Friends & Watch Party

- **Friends & Watch Party** on the profile connects to friends from connected trackers, with presence and activity. **Find** and **Connect** shortcuts open tracker and friend tools.
- **Watch Party:** choose **Create Watch Party** or enter a 10-character code and **Join**. Both devices open the same title; play, pause and seek stay in sync, the host's episode changes carry guests along, and guests autoplay when the host is playing.
- Watch Party uses the public **ntfy.sh** relay (no MoonTV server). Anyone who knows or guesses the room code can see or post playback state, so share the code only with people you trust.
- **MoonTV Community:** official Discord links (**Join Discord**, **Support**, **Feedback**, **Suggest an idea**), your community profile card, friends, friend activity and public profiles. **Public profile sharing** is off by default; turn it on only if you want your profile published. Community profiles also use the public ntfy.sh relay.

## Wi-Fi Sync and Couch Remote

- **Wi-Fi Sync:** open **Settings → Wi-Fi Sync**. One device starts a **Sync Host** with a 6-digit PIN; the other finds it automatically or enters host + PIN. Each device has one role — a paired client shows **Switch to Host**, an active host shows **Stop Sync Host**. Pair once and MoonTV auto-syncs Continue Watching, watched progress, episode marks, My List, watchlist buckets and collections both ways while both apps are open on the same Wi-Fi. No cloud login; the PIN stays on your devices.
- **Couch Remote:** on the PC open **Settings → Network → PC Remote Receiver** (it shows the PIN). On the phone open **Profile → Couch Remote**, **Find my PC** (or enter host + PIN), then use Prev, Play/Pause, Next, -10s, +10s, Fullscreen, Vol -, Mute, Vol +, send a search query to the PC screen, and **Exit Video Player on PC**.

## Trackers

- Open **Settings → AniList / MyAnimeList / Trakt.tv** to connect accounts; all connections go directly to the tracker APIs, with no MoonTV server in between.
- **AniList:** username + optional access token; two-way progress and list sync; friends and private messages.
- **MyAnimeList:** import your public list and stats with your MAL username.
- **Trakt.tv:** one-click device-code login, scrobbling, watchlist sync and live friends. **Simkl** is available as an optional extra connection.
- Tracker tokens stay in local app storage and are redacted from exported backups.

## Themes and appearance

- **Settings → Themes:** 28 palettes — **Moonrise** (default for new installs) plus dark and light themes. Choose **Manual**, **Auto** (daylight palette 07:00–19:00, night palette 19:00–07:00) or **Random** (one pick per app launch).
- **Settings → Appearance:** navigation bar (Top Bar / Left Spine Rail), layout mode (Auto / TV / Desktop / Phone), open app on (Movies / TV / Anime / Search / Remember), desktop launch window, visible sections, interface zoom, text size, interface font, anime title language, official title logos, ambient idle slideshow, search layout, profile page layout, hero auto-rotate, Reduce motion / Instant UI, navigation sounds, Continue Watching row, pin My List, Recently Aired & Trending toggles, row ordering, episode badges and upcoming episodes, episode tile style and hidden titles.

## Settings reference

| Section | What it controls |
|---|---|
| **Appearance** | Shell layout, top bar or left rail, typography, title language, home rows, episode cards and motion |
| **Themes** | Palette picker, theme mode and daylight/night palettes |
| **Playback** | Preferred quality, video fit and framing, Ambilight, display mode, audio options, player HUD, auto-skip, auto-play next, resume, auto-fallback, mobile gestures |
| **Subtitles** | Preferred language, translation engine and target language, caption styling, background, position and default timing offset |
| **Sources** | Anime source priority, Movies & TV primary source and resolver priority (Auto / VixSrc / VidSync / HDHub / VidApi / KissKH), optional TMDB API key, failover timing, source health diagnostics |
| **Network** | DNS diagnostic check, latency and catalog region, localhost stream proxy, PC Remote Receiver and Couch Remote |
| **Rust & Memory** | HLS buffer profile, low-RAM mode, pre-resolve next episode, catalog memory cap, full video downloads, download quality, offline storage, stream proxy and cache stats |
| **AniList** | AniList username/token, two-way sync and connect |
| **MyAnimeList** | MAL username, import watchlist and connect |
| **Trakt.tv** | Device-code login, manual token, optional Simkl and sync now |
| **Wi-Fi Sync** | Host sync code on this device, quick connect, pairing and auto-sync |
| **Community Privacy** | Public profile sharing, Watch Party sync relay |
| **System & About** | Build info, Portable Data Mode, fullscreen/always-on-top, in-app updates, Welcome setup, backup & restore, Clear Watch History, Reset Settings, keyboard & remote shortcuts |
| **Support** | MoonTV Discord, Support, Feedback, Suggest an idea and RedotPay support with QR code |

## Platform notes

- **Windows 10/11 (x64):** single-file app on WebView2, centered window on launch, custom title bar, always-on-top mini window and **MoonTV** audio sessions labelled with the app icon in the Windows Volume mixer plus a richer media card. Backups and diagnostics save to your Downloads folder; **Portable Data Mode** keeps app data beside the EXE.
- **Android 7.0+ / Android TV / Google TV / Fire TV:** universal, arm64-v8a or armeabi-v7a APKs share one signing key, so updates install in place and keep your data. Background playback, lock-screen card, native external-link bridge, exports to `Downloads/MoonTV`, auto-landscape, auto PiP and the TV remote bridge are included. TV and Fire TV default to the Compatible video layer.
- **Linux (x64):** `.deb`, `.rpm` and `.AppImage`; needs WebKitGTK 4.1 and the usual GStreamer plugins.
- **macOS 12+:** universal `.dmg` / `.app` for Intel and Apple Silicon; ad-hoc signed (not notarized) — on first launch use Finder → right-click Open or allow it in System Settings → Privacy & Security.
- **iPhone / iPad (experimental, iOS 14+):** the unsigned `.ipa` must be signed with your own free Apple ID using Sideloadly or AltStore on a Windows PC or Mac. Connect and trust the iPhone, sign the IPA, then on iOS 16+ enable **Settings → Privacy & Security → Developer Mode** and trust your Apple ID under **Settings → General → VPN & Device Management**. Free-account signatures expire after 7 days — re-sign with the same tool to continue. Local network access, HTTP streams and background audio are enabled; the iOS build has not been tested on physical iPhone hardware yet.

## Updates and data

- **Windows:** download the new EXE from the official release and run it. **Android:** install the new APK over the existing app, or use **Settings → System & About → Check for updates**. Both keep profiles, My List, downloads and settings.
- Update manifests and packages are signed (Ed25519) and checksummed (SHA-256); in-app updates verify both before installing. The live manifest is at <https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json>.
- **Backup & Restore:** Settings → System & About → Back up now / Restore from backup. Backups include profiles, lists, progress, settings and downloads (portable data mode); tracker and API tokens are redacted.
- **Export Diagnostics:** saves a JSON report with device, display, codec and playback details to `Downloads/MoonTV` on Android or your Downloads folder on Windows.
- **Reset Settings:** two-tap confirmation; clears saved API keys and tracker logins and restores hidden navigation sections.

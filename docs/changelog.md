# Release Notes

## 2.4.0 - Refreshed player, seamless next episode, floating PiP, live download progress
- **Home spotlight:** fixed the phone Play button so it stays above the animated hero and responds immediately; stopped Home from jumping when hero artwork rotates; capped phone hero title logos to 56px high / 240px wide. Refreshed main navigation icons (Search, Movies clapperboard, TV screen-play, Profile, Settings) with 1.8 stroke while keeping the original Anime torii.
- **Details & Offline downloads:** reserved the title-logo slot so loading logos no longer shift metadata/actions; live download % now refreshes on episode and movie details pages, not only on the Downloads card; pressing **Offline** from an open details/trailer view closes it and lands directly on **Profile → Downloads**.
- **TV / Android remote onboarding:** D-pad and OK events reported with `key="Unidentified"` and native keyCodes (19–23, 66, 13, 32, 4) now navigate/activate controls; Left/Right changes selects, OK opens pickers and focuses the onboarding name field for the on-screen keyboard.
- **Player:** next episode preloads in an off-screen video (HLS/direct) and swaps in ready to play with no loading screen; fast Back/close stops audio/video immediately and invalidates in-flight stream resolutions; refreshed SVG gesture trigger, guide/HUD icons and player controls (hold-speed pill, Up Next Play, mini-player, skip cancel); gesture guide adds a screen map and horizontal swipe-to-seek works from edge to edge.
- **Android floating PiP:** PiP keeps the WebView rendering live 16:9 video without chrome, enters automatically on Home/leave, adds a native Play/Pause action with icon state, and the Mini Player button opens PiP directly (in-app Now Playing card fallback).
- **PC mini-player:** redesigned compact bar and expanded card with live 16:9 preview, timestamped draggable seek bar and Rewind 10s / Play-Pause / Forward 10s row.
- **Watch Party & episode sheet:** near-instant live relay sync, Profile Watch Party shortcuts and room modal, direct **Go to Episode**, live modal refresh, hidden bottom Episodes sheet with image cards, season tabs and swipe controls; Skip Intro/Outro follows controller bar height.
- **Wi-Fi Sync & Couch Remote:** local UDP discovery, auto-filled and remembered host, auto-connect/sync once the 6-digit PIN is complete, 6-cell PIN field and copy host/PIN buttons.
- **Cleaner app:** removed in-app episode comments, star ratings, reactions, likes and Episode Discussions/reviews; kept Community Profiles, Tracker Friends, Discord, Watch Party, 27 themes, trackers and signed updates.
- **Release downloads:** Windows x64 single-file MSVC EXE (15.72 MB), Android arm64-v8a (14.14 MB), armeabi-v7a (10.34 MB) and Universal (22.17 MB) APKs; all APKs signed with the production key. Live download progress, Offline shortcut and updater were verified on Windows and Android (in-place 2.3.16 → 2.4.0).

## 2.3.16 - Refreshed Home & Details, ambient idle slideshow, cleaner Settings/Player
- **Home:** rounded spotlight hero card, quick genre filters and the original horizontal scrolling poster rows restored. Phone spotlight uses 1:1 square artwork with side spacing, left-aligned logo/metadata/Play, a full-width progress line at the bottom edge, centered `1 / 10`, right-grouped arrows, a fully visible Your Next Episode Countdowns card, and Continue Watching below the bottom nav. Windows uses the same bottom control layout with the hero slightly smaller and moved up so the countdown card is fully visible on the first screen.
- **Section icons:** Movies uses a clapperboard, TV uses a screen with play and stand, and Anime uses a torii gate in desktop/rail and mobile navigation.
- **Title details:** actions moved to a horizontal pill row under the title/meta; episodes are full-width below the overview and cast. Phone details content sits lower so backdrop artwork shows above it, keeping the bottom Play / SUB / + List bar.
- **Ambient idle slideshow (PC & TV only):** disabled on phones; after 5 minutes of inactivity (default, configurable 15s–10m) a 10-second countdown opens a full-screen slideshow of Anime/TV/Movies hero artwork with official title logos. Any input exits; toggle, delay and Test live in Settings → Appearance.
- **Settings:** PC/TV Settings now fits the window with an independently scrollable sidebar and content pane, so System & About and Support at the bottom are always reachable; sidebar scroll position is kept when switching tabs.
- **Player:** desktop title bar is hidden while the full player is open; a single loading card is used during startup (no duplicate spinner).
- **Onboarding / TV remote:** the initially focused Continue button now has a visible focus ring, and Enter, Select, Accept, OK and DPAD_CENTER remote keys activate the focused control (D-pad focus still starts on Continue; gamepad A works).
- Landing page keeps the classic layout, now with the in-app titlebar crescent/play mark as the site/favicon icon and dedicated Android **arm64-v8a**, **armeabi-v7a** and **Universal** APK downloads.

## 2.3.15 — Separate Support + color theme names
- **Android APK variants:** release now includes **arm64-v8a** (14.3 MB), **armeabi-v7a** (10.45 MB) and **Universal** (arm64-v8a + armeabi-v7a, 22.47 MB), all signed with the production key. `SHA256SUMS-2.3.15.txt` lists all four files.
- **Support** is now its own Settings page: MoonTV Discord (Join, Report a bug, Suggest an idea, live member/online count) and Ko-fi support with QR on Windows. **System & About** no longer mixes support links into app/system settings.
- All **27 themes renamed to color names** (Amber Black, Amber Navy, Teal Black, Purple Black, Blue Steel, Green Moss, Cream Brown, Cool Blue, Sea Green, Neon Pink, Leaf Green, Burnt Orange, Neon Cyan, Snow Blue, Desert Orange, Spring Green, Autumn Orange, Wine Red, Lime Green, Crimson Red, Olive Green, Navy Red, Charcoal Red, Gold Navy, Sky Blue, Violet Purple, Coral Red). Saved theme ids stay compatible.
- Removed old game/movie/anime theme badges from the picker.
- **System & About → Active resolvers** now says **Built-in** instead of a misleading “Online” label when offline.
- Offline testing on Android 2.3.14/2.3.15: cached tabs, Offline cards, Search unavailable offline, Discord fallback card and profile/download data preserved.
- Discord: added read-only **`#releases`** channel for MoonTV version notes and download links (https://discord.gg/CNvv6KwWet).

## 2.3.14 — Official MoonTV Discord
- Added the official MoonTV Discord server to **MoonTV Community** and **Settings → Support MoonTV**.
- Shows live member/online counts from Discord's public invite API, with a safe fallback when offline.
- Quick buttons: **Join Discord**, **🐞 Report a bug** (`#bug-reports`) and **💡 Suggest an idea** (`#suggestions`) — opens in your browser.
- No Discord login, chat or account linking inside the app; MoonTV remains server-free.
- Invite links: https://discord.gg/V95V5hQuVZ · bug reports: https://discord.gg/mynpM4vYTC · suggestions: https://discord.gg/cNDvaG2Krv

## 2.3.13 — Top notifications
- Removed the extra Copy code button; tap the room-code card to copy.
- Notifications now appear at the top center of the app.
- Offline: cold-start tabs without cache now show an Offline card with Try again / Open Downloads; failed offline searches show a clear offline message; empty/offline feeds are never cached as valid; catalog/search requests time out instead of hanging. Verified on Android with Wi-Fi and mobile data disabled.

## 2.3.12 — Profile interactions + download smoothness
- Restored the Use tracker photo button and tracker avatar.
- Fixed the clipped online dot on profile photos.
- Moved Switch Profile and Settings to the right side of the profile hero with a clearer profiles icon.
- Tap the watch-party room code to copy it.
- Added MoonTV Community beside Offline Downloads; friends Refresh is now an icon-only button at the top-right.
- Downloads page updates progress in place instead of flickering on every percentage tick.
- Cleaner toast notifications: deduped, capped at three, adaptive timing.

## 2.3.11 — Device photos only
- Old remote/tracker avatar photo URLs are ignored; profile photos are chosen from device storage.
- Shortened the cover search placeholder for phones.

## 2.3.10 — Device photos + profile polish
- Profile cover: choose a photo from device storage (auto-resized), search title artwork, pick a recent title or use the last watched title. The URL field was removed.
- Fixed the cover search dialog clipping/scroll issue on phones; search results replace the recent list while searching.
- Profile photo: choose from device storage; removed photo URLs and the tracker photo option.
- New avatar icon choices with the moon as default, and a clearer switch-profile icon.
- Extra spacing around the Friends Refresh / Lounge buttons.

## 2.3.9 — Security update
- Signed update manifests (Ed25519) and SHA-256 verification before installing updates.
- HTTPS-only update downloads; unsigned manifests are rejected.
- Backup exports redact tracker/API tokens; restore keeps the device's current secrets.
- Wi-Fi Sync / Couch Remote: 6-digit PINs and a 30-second lockout after five wrong attempts; wildcard CORS removed.
- Ko-fi QR on Windows and Copy link in System & About.

## 2.3.8 — Friends, QR and copy titles
- Ko-fi QR code on Windows (hidden on phones) with Support and Copy link actions.
- Long-press (or right-click) a poster, title, history row or details title to copy its name.
- Circle friends strip: Find circle, friend avatars, presence dots and quick watch-party badges.
- Account & Trackers box removed from Profile; trackers are managed in Settings.
- System & About restored on phones.

## 2.3.7 — Cleaner profile + community
- Removed the Account & Trackers box from Profile.
- Added Support MoonTV on Ko-fi in System & About.
- Circle friends strip replaced the large friend cards.

## 2.3.6 — Profile polish + phone layout
- Tighter phone top spacing on Profile and Search.
- Searchable cover art picker: search a title, choose its backdrop or paste a URL.
- Profile photo URL, tracker photo, larger avatar ring and online dot.
- Community & Friends profile tab; standalone Community button removed.
- Smaller moon in the Android launcher icon.
- 27 themes, offline downloads, trackers and Wi-Fi features preserved.

## 2.3.5 — Starry icon + download fixes
- New starfield app icon for Windows, Android and iOS, with matching in-app brand mark and Android TV banner.
- Delete control on every offline download card and for downloaded movies.
- Fixed offline delete handlers and removed blank poster holes.
- Fixed backup import, offline artwork port, tracker state after profile switches, and playback of completed downloads.

## 2.3.4 — Personal profile
- Cover photo/hero profile with avatar, tracker identity, Edit profile and Change cover.
- Compact AniList / MyAnimeList / Trakt.tv login buttons.
- Dead poster URLs show a themed title tile instead of a blank card.

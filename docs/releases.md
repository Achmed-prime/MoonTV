# Releases

## MoonTV 3.2.7 - Multiple subtitle sources, larger hero, phone season selector, launch splash and Welcome (current)

- **Multiple subtitle sources:** OpenSubtitles v3 tracks are shared across every direct source alongside each source's own provider subtitles - stream/HLS captions (VixSrc, VidApi, etc.) and provider VTT tracks (KickAss, Miruro, MegaPlay, AnimeTV) - with duplicate URLs removed. Online subtitle search stays OpenSubtitles v3.
- **Full-box subtitle controls:** every subtitle language row in the Subtitles drawer is a real full-height button, with separate 40 px translate and expand buttons and a real Preferred Language button.
- **Bigger, sharper hero:** the desktop spotlight hero fills the window instead of capping at 1240 px, with a larger title, synopsis and Play / My List buttons while official title logos stay compact (up to 104 px tall). Metahub artwork is upgraded to large backdrops, medium posters and large logos everywhere.
- **Instant hero and title pages, no loading skeletons:** paging the hero swaps the title, logo, metadata and buttons immediately and brings in the prefetched, decoded backdrop when ready; the plain title stays visible until the logo is decoded. Title/episode pages paint immediately from the clicked card with no skeleton or shimmer placeholders, keep the decoded backdrop and logo when changing season, episode page, search or save state, and cache opened titles for the session. Detail logos are 72 px tall on desktop and 60 px on phones.
- **No blur-until-loaded:** the details skeleton backdrop and player boot backdrop are sharp immediately, and hero art is preloaded and decoded before it is shown.
- **Phone Episodes season selector:** a horizontally scrollable row of season pills sits above the episode ranges outside the desktop layout, focusable by touch and D-pad, and selecting a season resets the episode page and search.
- **Launch splash + Welcome setup:** a skippable, reduced-motion-aware launch splash with the real MoonTV lockup and its native golden glow plays first on a dark cinema backdrop, then the first-run Welcome wizard opens reliably.
- **Fresh feeds after updating:** feed caches are versioned (`home_feed_v2`, `cat_v2_*`, WebView feed cache v8) and legacy cached feeds are pruned on startup, so anime heroes cached without title logos and pre-3.2.7 `medium` artwork URLs are replaced on first launch; the anime hero artwork lookup allows up to 4 s on cold starts.
- **Cleaner Anime and TV feeds:** the Anime hero shows one card per show, collapsing duplicate seasons such as "Black Clover" and "Black Clover Season 2"; anime is kept out of the TV tab and TV rows (Cinemeta, TMDB and TVMaze Japanese Animation entries are filtered, Western animation stays).
- **Translate icon feedback + calm placeholders:** each subtitle track's translate button turns orange while translating and stays orange for the active translated track; pressing it again turns translation off and restores the original captions. The choice is saved in Subtitles settings. Title pages keep their instant backdrop and title, animating placeholders that mirror the full page (meta, genres, actions, synopsis, episode rows and cast grid) until details arrive, poster cards show a soft accent sweep while their artwork loads, and catalog cards are top-aligned with a reserved genre line so every poster and title shares one baseline.
- **Refresh on every screen:** pull down at the top of a page on phone (Pull / Release / Refreshing indicator), press the new top-bar Refresh button on desktop or with a TV remote D-pad, or press F5. Catalog refreshes bypass the backend cache and update the saved feed without flicker when nothing changed; Profile, Search, Settings, filmography, community and remote screens refresh in place.
- **Artwork loads on page entry:** pages warm hero backdrops/logos and every visible card immediately, decoded images are held in a bounded memory cache (smaller in Low-RAM mode) and reused across page switches, and card images load eagerly, so pages open with artwork already in place.
- **Clean row ends:** horizontal rows keep end padding and scroll-padding on desktop, phone and TV layouts so the last card is never clipped; finished or failed endless rows stop requesting, drop the loading card and stay stable.
- **Native-player sources only:** built-in iframe/embed players (RiveStream, VidLink Pro, VidFast, VidPrime, VixSrc Cloud, MegaPlay / AnimeTV.mx / VidLink embeds) are removed, so every movie, TV and anime source plays in MoonTV's own player with OpenSubtitles v3. New native direct providers: VidSync (HLS with host fallback), HDHub (4K/1080p/720p MP4) and VidApi (HLS/MP4, with the localhost proxy inheriting the signed `token` into child `/plp/` playlists and segments), alongside VixSrc Direct and the direct anime resolvers. The redundant "Direct HLS / MP4 only" toggle is removed; Settings → Sources offers Auto / VixSrc / VidSync / HDHub / VidApi and migrates saved orders.
- **KissKH + Cinejoy subtitles + PC episode strip drag:** KissKH (Asian dramas/movies, signed `kkey` stream + subtitle API) joins the Movies & TV resolvers with its own subtitle tracks; Cinejoy's open subtitle database (`subs.wing.st`, TMDB-keyed SRTs) is merged as an extra subtitle source for every Movies & TV stream; on PC the Episodes strip can be grabbed and dragged horizontally (with momentum) and a vertical mouse wheel scrolls it sideways.
- **VidApi playback fixed + cleaner source headers:** VidApi's `/plp/` playlists serve JPEG-wrapped MPEG-TS segments (`/staticp/...jpg`); the localhost proxy now strips the JPEG prefix before playback, and the embed origin follows the provider's current host. Source group headers in the Video Sources drawer center their provider name ("VidApi", "VixSrc Direct", "MyCima") with proper left padding.
- Android versionCode `3002007` / versionName `3.2.7`. Windows, Android, Linux, macOS and iOS are all rebuilt for 3.2.7.

### Downloads

| Platform | Version | File | Notes |
|---|---|---|---|
| Windows 10/11 (x64) | 3.2.7 | [MoonTV-3.2.7-windows-x64.exe](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-windows-x64.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | 3.2.7 | [MoonTV-3.2.7-android-universal.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | 3.2.7 | [MoonTV-3.2.7-android-arm64-v8a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | 3.2.7 | [MoonTV-3.2.7-android-armeabi-v7a.apk](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-android-armeabi-v7a.apk) | Older devices |
| Linux (x64) | 3.2.7 | [.AppImage](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-linux-x64.AppImage) - [.deb](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-linux-x64.deb) - [.rpm](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-linux-x64.rpm) | WebKitGTK 4.1 + GStreamer plugins |
| macOS 12+ universal | 3.2.7 | [.dmg](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-macos-universal.dmg) - [.app.zip](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-macos-universal-app.zip) | Universal; ad-hoc signed, not notarized |
| iPhone / iPad (experimental) | 3.2.7 | [unsigned .ipa](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/MoonTV-3.2.7-ios-unsigned.ipa) | Sideloadly/AltStore, free Apple ID (7-day expiry) |
| Checksums | 3.2.7 | [SHA256SUMS-3.2.7.txt](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.7/SHA256SUMS-3.2.7.txt) | SHA-256 for every 3.2.7 file |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/tag/v3.2.7>

Checksums: `SHA256SUMS-3.2.7.txt` covers every 3.2.7 file (10 files). The [version manifest](https://github.com/Achmed-prime/MoonTV/releases) carries the Windows and Android 3.2.7 hashes and signature once published.

## MoonTV 3.2.6 - Anime audio state and hardsub handling (previous)

- **Audio panel matches what is playing:** when English (DUB) is requested for an anime episode with no English dub, the Audio & Enhancement panel now checks/activates Japanese (Original · SOFTSUB) with "Currently playing - this episode has no English dub", dims the unavailable English (DUB) row without a checkmark, and the PAUSED info card badge reads SUB instead of DUB.
- **AnimeHeaven is labelled Hardsub EN:** server rows read `Direct/Mirror 1080p MP4 (Hardsub EN)` because English subtitles are burned into those MP4s and cannot be turned off. Switching to one shows a one-time notice, and the Subtitles drawer shows the same note; pick another source for clean subtitles.
- **No double subtitles on hardsub sources:** a chosen German/other softsub is lifted 76px above the burned-in English line so they do not collide; with English selected, auto-pick no longer stacks a second English softsub on the burned-in English.
- Android versionCode `3002006` / versionName `3.2.6`. Windows, Android, Linux, macOS and iOS are all rebuilt for 3.2.6. Includes all 3.2.5 fixes: TV remote D-pad navigation and vertical TV episode grid, AnimeHeaven placeholder-splash fix and stream probe, complete-release subtitle picking with fallback notices, macOS WebKit captions disabled, and one PC guide button.

### Downloads

| Platform | Version | File | Notes |
|---|---|---|---|
| Windows 10/11 (x64) | 3.2.6 | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) · [GitHub EXE](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-windows-x64.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | 3.2.6 | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) · [GitHub APK](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | 3.2.6 | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) · [GitHub APK](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | 3.2.6 | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) · [GitHub APK](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-android-armeabi-v7a.apk) | Older devices |
| Linux (x64) | 3.2.6 | [.AppImage](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-linux-x64.AppImage) · [.deb](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-linux-x64.deb) · [.rpm](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-linux-x64.rpm) | WebKitGTK 4.1 + GStreamer plugins |
| macOS 12+ universal | 3.2.6 | [.dmg](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-macos-universal.dmg) · [.app.zip](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-macos-universal-app.zip) | Universal; ad-hoc signed, not notarized; includes the anime audio state and hardsub fixes |
| iPhone / iPad (experimental) | 3.2.6 | [unsigned .ipa](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.6/MoonTV-3.2.6-ios-unsigned.ipa) | Sideloadly/AltStore, free Apple ID (7-day expiry) |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/tag/v3.2.6>

Checksums: `SHA256SUMS-3.2.6.txt` in the v3.2.6 release covers every 3.2.6 file. The live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json) carries the Windows and Android 3.2.6 hashes and signature. Older releases remain available.

## MoonTV 3.2.5 - TV remote fix, anime sources, subtitles and one guide button

- **TV remote D-pad in the player:** with the player controls visible and no control focused, Up/Down moves focus into the bottom control row (last-used chip, else Episodes, else Subtitles) instead of changing volume. Episodes and Subtitles are now reachable on a physical Android TV / Google TV remote.
- **Seeking and volume stay predictable:** Left/Right still seeks; volume changes only while the volume control is focused; the seek bar keeps Left/Right while focused; OK while controls are hidden still plays/pauses.
- **TV episode sheet:** on TV, Episodes is a multi-row, vertically scrolling grid so Down walks through episodes; the active episode is centered vertically. Phones and desktop keep the horizontal strip.
- **AnimeHeaven placeholder fix:** Direct and Mirror now skip the tiny `&bot` / `&error2` "Watch episodes on AnimeHeaven.Me" splash clips and only expose size-checked episode mirrors; the source health probe also rejects placeholder-sized MP4s and HTML bodies instead of marking them online.
- **Subtitles & dub fixes:** when anchor scores tie (anime), auto-pick prefers the track that covers the whole episode - for example the full OpenSubtitles German track instead of a provider VTT that starts ~2 minutes in. A toast says when the preferred subtitle language is unavailable, failed tracks no longer keep a stale label, and native WebKit captions are disabled on macOS so they cannot cover the chosen softsub.
- **One PC guide button:** the duplicate hand "Player Gestures" button is hidden on PC; the keyboard button opens the same shortcut sheet. Phones and TVs keep the gesture/remote button.
- Android versionCode `3002005` / versionName `3.2.5`. Windows, Android, Linux, macOS and iOS are all rebuilt for 3.2.5. Includes all 3.2.4 fixes.

### Downloads

| Platform | Version | File | Notes |
|---|---|---|---|
| Windows 10/11 (x64) | 3.2.5 | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) · [GitHub EXE](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-windows-x64.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | 3.2.5 | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) · [GitHub APK](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | 3.2.5 | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) · [GitHub APK](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | 3.2.5 | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) · [GitHub APK](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-android-armeabi-v7a.apk) | Older devices |
| Linux (x64) | 3.2.5 | [.AppImage](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-linux-x64.AppImage) · [.deb](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-linux-x64.deb) · [.rpm](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-linux-x64.rpm) | WebKitGTK 4.1 + GStreamer plugins |
| macOS 12+ universal | 3.2.5 | [.dmg](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-macos-universal.dmg) · [.app.zip](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-macos-universal-app.zip) | Universal; ad-hoc signed, not notarized; includes anime source and softsub fixes |
| iPhone / iPad (experimental) | 3.2.5 | [unsigned .ipa](https://github.com/Achmed-prime/MoonTV/releases/download/v3.2.5/MoonTV-3.2.5-ios-unsigned.ipa) | Sideloadly/AltStore, free Apple ID (7-day expiry) |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/tag/v3.2.5>

Checksums: `SHA256SUMS-3.2.5.txt` in the v3.2.5 release covers every 3.2.5 file. The live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json) carries the Windows and Android 3.2.5 hashes and signature. Older releases remain available.

## MoonTV 3.2.4 - Wi-Fi Sync roles, background playback, smarter Search, smoother pages, new platforms (previous)

- **Wi-Fi Sync one role per device:** paired client (Switch to Host) or active host (Stop Sync Host), never both. Stop frees the sync and discovery ports and keeps your PIN/port; pairing as a client stops an active host first; both-flags devices migrate to client on startup.
- **Android background playback:** foreground media-playback service with platform MediaSession + MediaStyle notification/lock-screen card: poster artwork, title/episode, play/pause, previous/next, Close. Tap returns to the app; Android 13+ asks for notification permission; paused card is dismissible; the WebView keeps running while playing.
- **Windows sound identity:** MoonTV's audio sessions are labelled MoonTV with the app icon in the Volume mixer and an explicit AppUserModelID; richer media card with poster, local icon fallback, playback state and position.
- **Search:** instant catalog-only suggestions (recents + local library/cache + already-returned live results, max 8), Enter/IME/magnifier finishes and hides the keyboard, outside tap and result scroll dismiss it, TV Down enters results. Zero-result "Try one of these" chips. Popular Movies/TV/Anime pills use the same feeds, order, cache and genre mapping as the category pages; All mixes the three lists.
- **My List / Downloads / Continue Watching / Saved Moments:** separate Movies, TV and Anime sections (with counts) when available; bucket filters apply inside My List sections; downloads still group episodes per title; old moments classify automatically.
- **PC keyboard:** shortcuts survive OSD clicks and slider drags, sliders release focus after mouse drag, Tab walks controls, arrows always seek/volume on PC, toggles ignore repeat, Ctrl/Alt/Meta combos ignored, `?`/`F1`/keyboard icon opens grouped cheat sheet shared with Settings, Esc stack fixed, HUD feedback for every action.
- **Page animations:** directional page enter, short feed stagger, skeleton crossfade, in-place list fade with scroll preserved; Reduce Motion / system reduced motion makes it instant.
- **Subtitle language boxes** are clickable across the whole box; translate/chevron stay separate. **Volume popup** closes on outside tap/click, stage taps, swipes, Esc; TV Left/Right leaves; drag still works. **PC icon** mark ~11% larger, Android icon unchanged.
- **New builds:** Linux `.deb`/`.rpm`/`.AppImage`; macOS 12+ universal `.dmg`/`.app` (ad-hoc signed, not notarized); iPhone/iPad unsigned experimental `.ipa` for Sideloadly/AltStore with a free Apple ID (7-day expiry). CI validates each package and builds with `--locked`.
- Android versionCode `3002004` / versionName `3.2.4`. Includes all 3.2.3 fixes. Older releases stay available alongside 3.2.4.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |
| Linux (x64) | `MoonTV-3.2.4-linux-x64.deb` / `.rpm` / `.AppImage` | GitHub release; WebKitGTK 4.1 + GStreamer plugins |
| macOS 12+ universal | `MoonTV-3.2.4-macos-universal.dmg` / `MoonTV-3.2.4-macos-universal-app.zip` | GitHub release; `.zip` contains `MoonTV.app`; ad-hoc signed, not notarized |
| iPhone / iPad (experimental) | `MoonTV-3.2.4-ios-unsigned.ipa` | GitHub release; unsigned, Sideloadly/AltStore free Apple ID (7-day expiry) |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.2.4.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).
## MoonTV 3.2.3 - Maintenance update (includes all 3.2.2 fixes)

- **Maintenance update:** no functional changes beyond 3.2.2; version bump (`3.2.3` / Android versionCode `3002003`) so everyone on 3.2.2 receives the latest build through in-app updates.
- **Included from 3.2.2:** Subtitle sync for every language, collapsible subtitle language rows, local-date episode unlock, new-on-streaming RECENTLY RELEASED row, centered PC window, PC Skip fix, larger PC icon.
- **Centered PC window:** the Windows app opens centered on the screen on normal launch.
- **RECENTLY RELEASED TV row without a TMDB key:** TVMaze-backed "New on streaming" row on home and TV shows fresh premieres like Harry Potter out of the box.
- **Episodes unlock on the displayed local date:** `AIRS DEC 27` unlocks at local midnight Dec 27, not hours later at US-Eastern/UTC midnight.
- **Collapsible language rows:** Subtitles -> Tracks shows language rows only; click a language for its best-synced version or expand the chevron to see all versions.
- **Provider-timeline subtitle sync:** VixSrc's ~15s intro ident made all external subtitles 14-16s off; MoonTV now uses the provider's official captions as timing ground truth (e.g. `English · VixSrc Stream`) and maps every other version onto the stream timeline automatically.
- **Subtitles match the scene on every TV & Movie:** each language lists several release-labelled versions (WEBRip/WEB-DL/BluRay/HDTV/DVDRip) instead of one arbitrary track; auto-pick scores them against the episode's IntroDB recap/title/credits anchors, auto-shifts constant offsets and corrects 23.976/25/29.97 FPS drift. The chosen release is remembered per show.
- **Per-title timing sync:** `-0.5s / 0 / +0.5s` controls at the bottom of Subtitles -> Tracks are saved for that title only.
- **Preferred quality on the player:** persistent Auto / 4K / 1080p / 720p / 480p / 360p control in Quality & Video; playback starts on a matching source and HLS is capped to that tier.
- **PC Skip button fixed:** Skip Intro / Recap / Outro no longer pauses playback after skipping on Windows; Cancel X has the same guard.
- **PC icon logo about 28% larger** (~50% of the icon width), phone icon unchanged.
- Includes all 3.2.1 fixes (Fire TV / Fire Stick Compatible default, audio-only auto-recovery, diagnostics). Android versionCode `3002003` / versionName `3.2.3`. Older releases stay available alongside 3.2.3.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.2.3.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.2.1 - Fire TV / Fire Stick video fix (previous)

- **TV / Fire TV defaults to Compatible:** Fire TV, Fire Stick and Android TV use the software-safe Compatible video layer by default, removing the hardware-composited layer that caused black screens and audio-only playback. Choose Performance explicitly on the device if you want the GPU layer.
- **Audio-only streams recover automatically:** when a stream plays sound but decodes no video frames, MoonTV forces the best H.264 HLS level, then switches to the next direct server automatically (and pauses instead of showing a black screen if no backup exists). TV HLS caps levels to the player size.
- **Export Diagnostics now includes playback details:** WebView user agent, device/display mode, H.264/HEVC/AV1 decoder support, HLS codecs, video size and decoded frame counts.
- Includes all 3.2.0 fixes (Next Episode autoplay, episode/audio/Watch Party switches). Android versionCode `3002001` / versionName `3.2.1`. Older releases stay available alongside 3.2.1.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.2.1.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.2.0 - Next Episode autoplay fix (previous)

- **Next Episode starts automatically:** pressing **Next Episode** while an episode is playing now starts the next episode instead of staying on the loading screen until you press Play. The player's own pause of the old stream while switching was being treated as a viewer pause, so the new stream loaded paused; switch pauses are now tracked separately.
- **Fixed for every episode or stream switch:** picking another episode from the in-player episode list, switching anime SUB/DUB when streams are re-resolved, and Watch Party guests changing episode while the host is playing now autoplay. Real pauses still keep the next source paused.
- Includes all 3.1.9 fixes (Settings audit, real exports, native anime titles, PC icon matches phone). Android versionCode `3002000` / versionName `3.2.0`. Older releases stay available alongside 3.2.0.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.2.0.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.1.9 - Settings audit fixes, real exports, native anime titles, PC icon matches phone (previous)

- **Reduce motion / Instant UI is complete:** also pauses hero auto-rotation, makes feed row arrows jump instantly and skips the profile-switch delay.
- **Feed changes apply immediately:** Recently Aired / Trending / Top Rated / Schedule toggles, row ordering, title logos, Continue Watching and My List update without restarting. The Profile -> Library layout crash is fixed.
- **Settings only show what works:** desktop nav/side-rail/launch-window/PC receiver/search-layout rows are hidden on phones; Android-only auto-landscape and auto-PiP are hidden on Windows; Side rail animation appears only with Left Spine Rail.
- **Exports that really save:** Back up now and Export Diagnostics save to `Downloads/MoonTV` on Android (MediaStore) and `Downloads` on Windows, showing the real saved path.
- **Safer resets and honest trackers:** Reset Settings asks for two-tap confirmation and restores hidden nav sections; MAL no longer claims Connected after a failed import; DoH is labelled diagnostic-only; Anime Native titles, AnimeTV.mx on/off toggle and favorite-source head-start wait now work.
- **PC icon matches the phone icon:** Windows EXE/installer/taskbar icons rebuilt from the Android adaptive launcher icon. Old local build artifacts, retired fonts and unused files cleaned up.
- Includes all 3.1.8 fixes (TMDB episodes/rows, US premiere dates, Clear Watch History, removable recent searches, Android external links). Android versionCode `3001009` / versionName `3.1.9`. Older releases stay available alongside 3.1.9.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.9.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.1.8 - New premieres on TV (TMDB episodes & rows) + Clear Watch History (previous)

- **New premieres unlock on release day:** TV air dates use the US calendar premiere date, so the new **Harry Potter** series unlocks `The Boy Who Lived` and `The Sorting Hat` (December 25 US) immediately and plays through VixSrc Direct HLS while later episodes stay locked as `AIRS ...` - even without a TMDB key. With a valid TMDB API key in Settings -> Sources, TV details also read TMDB season episodes and air dates (names, overviews, stills, runtime).
- **Real Recently Released / Trending Today rows:** TV and Movies use TMDB `discover` (newest first-air dates up to today) and `/trending/day` when a valid TMDB key is saved, so brand-new shows appear at the top of RECENTLY RELEASED on release day. Cinemeta rows remain the fallback without a key.
- **Clear Watch History:** new Settings -> System & About button (tap twice to confirm) removes Continue Watching, watched history, watched/skipped episode marks and the watch-day streak on that device while keeping My List, bookmarks, downloads, recent searches, profile and settings.
- **Recent searches removable:** each Recent search chip has its own `x` remove button and there is a `Clear all` button next to the RECENT heading.
- **Android external links fixed:** Discord (Join / Support / Feedback / Suggest an idea), RedotPay and tracker links now open in the browser through a native Android intent bridge.
- Includes all 3.1.7 fixes (Egyptian/Turkish MyCima direct source, Wikidata Arabic titles without a TMDB key, no-source notice, Subtitles settings dropdown/scroll fix). Android versionCode `3001008` / versionName `3.1.8`. Older releases stay available alongside 3.1.8.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.8.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.1.7 - Egyptian/Turkish source fix + Subtitles scroll fix (previous)

- **Egyptian and Turkish playback fixed:** MyCima Arabic Direct outranks western backup servers for Arabic/Turkish titles (priority 128), is validated with a `Range: bytes=0-0` request before listing and retries once from a fresh page fetch, so playback no longer starts on a dead 404 embed.
- **Arabic titles even without a TMDB key:** English-titled Arabic/Turkish cards are recognised from Cinemeta language/country metadata, and MyCima resolution also searches the Arabic title looked up on Wikidata from the IMDb id (`Special Case` -> `حالة خاصة`, `Golden Boy` / Yalı Çapkını -> `الطائر الرفراف`). A saved TMDB key adds TMDB alternative titles too.
- **Clear source notice:** when no direct Arabic/Turkish source is found, the player, embed hint and Source drawer say so instead of silently leaving a 404 backup.
- **Subtitles settings no longer scroll by themselves:** the subtitle dropdown owns remote/keyboard navigation, keeps focus, ignores background D-pad movement while open, throttles held repeats, debounces focus reveal, and Back closes the open dropdown first. Phone Settings keeps its scroll position while changing subtitle options; weight and translation-engine buttons update in place.
- Includes all 3.1.6 and 3.1.5 fixes. Android versionCode `3001007` / versionName `3.1.7`. Older releases stay available alongside 3.1.7.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.7.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json).

## MoonTV 3.1.6 - No image reload + Arabic source (previous)

- Keeps one rendered feed DOM per tab (Movies / TV / Anime / Home) so switching tabs reuses loaded poster images and restores scroll.
- Added MyCima Arabic Direct (Arabic/Egyptian and Turkish drama direct MP4 resolution).
- Includes 3.1.5 and 3.1.4 fixes. Android versionCode `3001006` / versionName `3.1.6`. Older releases stay available.

## MoonTV 3.1.5 - Clean artwork, TMDB rows & search fix (previous)

**Every kind of story. One quiet place.** Artwork and catalog update:

- **Blank poster cards removed from search:** dead Cinemeta/Metahub artwork (like the posterless Dexter results) is verified server-side and dropped, or replaced with a real TMDB poster when a TMDB API key is saved.
- **Settings → Sources → TMDB API key (optional):** paste a free TMDB v3 API key locally to unlock **UPCOMING** rows with release dates (e.g. `JAN 15, 2027`) and **EGYPTIAN SERIES** / **TURKISH SERIES** rows on Home and the Movies/TV feeds. The key stays on your device.
- **Search field contrast fixed:** selecting text like “dexter” no longer turns the search box white-on-white; the input stays dark/transparent with a theme-colored selection highlight.
- Includes all 3.1.4 updates: RedotPay support (uploaded QR + `https://p.redotpay.com/m/kcXxuorVTp`), Discord buttons **Join Discord · Support · Feedback · Suggest an idea**, refreshed MoonTV Discord layout, posterless title details, strict Arabic subtitles (never Persian), TV timeline focus and volume controls, and no silent fallback to blank embedded servers.
- Android versionCode `3001005` / versionName `3.1.5`. Older releases, tags, assets and Discord #releases posts stay available alongside 3.1.5.

### Downloads

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | [MoonTV.exe](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV.exe) | Single-file Tauri 2 build with WebView2 |
| Android universal (recommended) | [MoonTV-android-universal.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-universal.apk) | arm64-v8a + armeabi-v7a; phones and TV |
| Android 64-bit | [MoonTV-android-arm64-v8a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-arm64-v8a.apk) | Modern phones |
| Android 32-bit | [MoonTV-android-armeabi-v7a.apk](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/MoonTV-android-armeabi-v7a.apk) | Older devices |

GitHub release: <https://github.com/Achmed-prime/MoonTV/releases/latest>

Checksums are listed in the release's `SHA256SUMS-3.1.5.txt` and in the live [version manifest](https://pub-3fb3895db2b44ee7a5744ab24cc956bf.r2.dev/version.json). All APKs use the same production signing key, so updates install in place and keep profiles, My List, downloads and settings.

### Highlights

- Dead posters removed from search; optional TMDB poster fallback.
- Upcoming release dates + Egyptian and Turkish series rows when a TMDB API key is saved in Settings → Sources.
- Search box/selection stays dark and readable.
- RedotPay support QR and exact decoded link in Settings → Support.
- Join Discord, Support, Feedback and Suggest an idea buttons in Settings → Support and the Community Discord card.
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

## MoonTV 3.1.4 - RedotPay support + Discord refresh (previous)

- Replaced Ko-fi with RedotPay using the uploaded QR code, **Open RedotPay** and **Copy link** for <https://p.redotpay.com/m/kcXxuorVTp>.
- Discord buttons became **Join Discord**, **Support**, **Feedback** and **Suggest an idea**; MoonTV Discord refreshed with Splash Screen, Information & Chats and VC categories.
- Fixed posterless title details, Arabic/Persian subtitle mix-ups, TV timeline focus and volume controls, and silent fallback to blank embedded servers.
- Android versionCode `3001004` / versionName `3.1.4`.

## Release history

Current and previous releases stay available on GitHub Releases, and Discord #releases keeps its history. The [changelog](changelog.md) keeps a concise history of each version.

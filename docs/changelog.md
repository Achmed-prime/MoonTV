# MoonTV Changelog

## 3.2.7 - Multiple subtitle sources, larger hero, phone season selector, launch splash and Welcome

- **Multiple subtitle sources:** OpenSubtitles v3 tracks are shared across every direct source alongside each source's own provider subtitles - stream/HLS captions (VixSrc, VidApi, etc.) and provider VTT tracks (KickAss, Miruro, MegaPlay, AnimeTV) - with duplicate URLs removed. Online subtitle search stays OpenSubtitles v3.
- **Full-box subtitle controls:** every subtitle language row in the Subtitles drawer is a real full-height button (no overlay hack), with the translate and expand controls as their own 40 px buttons and the Preferred Language card converted to a real button. Press, hover and focus rings cover the whole row on touch, mouse and remote.
- **Bigger, sharper hero:** the desktop spotlight hero no longer stops at 1240 px - it fills the window, with a larger title, synopsis and Play / My List buttons while official title logos stay compact (up to 104 px tall on the hero). Metahub artwork is upgraded to large backdrops, medium posters and large logos everywhere.
- **Instant hero and title pages, no loading skeletons:** switching hero artwork updates the title, logo, metadata and buttons on the same click, while the next backdrop is prefetched in the background and swapped in only after it is decoded. The plain title text is readable from the first frame and is replaced by the logo only once it is decoded (hero and title/episode pages alike). Title pages open immediately from the clicked card - no skeleton or shimmer logo slot - and changing season, episode page, search or save state keeps the decoded backdrop and logo in place. Detail logos are smaller too (72 px desktop, 60 px phone), and opened titles are cached for the session.
- **No blur-until-loaded:** the details skeleton backdrop and player boot backdrop are sharp immediately, and hero art is fully preloaded and decoded before it is swapped in.
- **Phone Episodes season selector:** a horizontally scrollable row of season pills sits above the episode ranges outside the desktop layout, focusable by touch and D-pad, and selecting a season resets the episode page and search.
- **Launch splash + Welcome setup:** a branded launch intro using the real MoonTV lockup (crescent, play mark and wordmark with their native golden glow on a dark cinema backdrop; skippable, reduced-motion aware, about 1.5 s) now plays on start, and the first-run Welcome wizard opens reliably after it, independent of the first feed request.
- **Fresh feeds after updating:** catalog feed caches are versioned (`home_feed_v2`, `cat_v2_*`, WebView feed cache v8) and legacy cached feeds are pruned at startup, so old cached anime heroes without official title logos and pre-3.2.7 `medium` artwork URLs are replaced on first launch. The anime hero artwork lookup now allows up to 4 s so a cold start still resolves logos.
- **Cleaner Anime and TV feeds:** the Anime hero shows one card per show - duplicate seasons such as "Black Clover" and "Black Clover Season 2" are collapsed before and after Metahub enrichment - and anime stays out of the TV tab and TV rows (Japanese Animation entries from Cinemeta, TMDB and TVMaze are filtered from TV feeds and the TV hero, while Western animation remains).
- **Translate icon feedback + calm title-page placeholders:** the translate button on each subtitle track turns orange while a translation is running and stays lit for the active translated track; pressing the orange icon again turns translation off and restores the original captions. The choice is saved (the Subtitles settings view shows Google and the target language active too). Title pages keep their instant backdrop and title, showing placeholders that mirror the full page - meta chips, genres, action pills and synopsis lines in the info column, plus the real episode-row and cast-grid layout with a soft accent sweep - while details load, never a full-page skeleton or logo loader. Poster cards also show a soft accent sweep while their artwork loads instead of an empty dark box.
- **Aligned catalog cards:** Recently Released and other poster rows are top-aligned card columns with a reserved genre line, so posters, titles and metadata share one baseline even when a title has no rating or genres.
- **Refresh on every screen:** pull down at the top of a page on phone (with a Pull / Release / Refreshing indicator), press the new Refresh button in the top bar on desktop or with a TV remote D-pad, or press F5 to force-refresh the current page. Catalog refreshes bypass the backend cache, update the saved feed and keep the current view when nothing changed; Profile, Search, Settings, filmography, community and remote screens refresh in place.
- **Posters load as soon as a page opens:** pages warm their artwork on entry (hero backdrops and logos first, then every visible card), decoded images are kept in a bounded memory cache (smaller in Low-RAM mode) and reused across page switches and re-renders, so posters and backdrops are already there instead of appearing late.
- **Clean row ends:** horizontal rows keep end padding and scroll-padding on desktop, phone and TV layouts so the last card is never clipped by the row edge or paddle; when a row has no more pages it stops requesting, removes the loading card and never flickers at the end again.
- **Native-player sources only:** built-in iframe/embed players (RiveStream, VidLink Pro, VidFast, VidPrime, VixSrc Cloud, and the MegaPlay / AnimeTV.mx / VidLink anime embeds) are removed, so every movie, TV and anime source plays in MoonTV's own player with OpenSubtitles v3. New native direct providers: VidSync (HLS, with rotating-host fallback), HDHub (direct 4K / 1080p / 720p MP4) and VidApi (HLS/MP4, including extension-less `/plp/` playlists whose signed token the localhost proxy now inherits for every child playlist and segment), alongside VixSrc Direct and the direct anime resolvers (KickAss, Miruro, MegaPlay Direct, AnimeHeaven, AnimeTV.mx Direct, MyCima). The redundant "Direct HLS / MP4 only" toggle is gone, and Settings → Sources now offers Auto / VixSrc / VidSync / HDHub / VidApi in the primary source picker and priority order, migrating existing saved orders in place.
- **KissKH + Cinejoy subtitles + PC episode strip drag:** KissKH (Asian dramas/movies, signed `kkey` stream + subtitle API) joins the Movies & TV resolvers with its own subtitle tracks; Cinejoy's open subtitle database (`subs.wing.st`, TMDB-keyed SRTs) is merged as an extra subtitle source for every Movies & TV stream; on PC the Episodes strip can be grabbed and dragged horizontally (with momentum) and a vertical mouse wheel scrolls it sideways.
- **VidApi playback fixed + cleaner source headers:** VidApi's `/plp/` playlists serve JPEG-wrapped MPEG-TS segments (`/staticp/...jpg`); the localhost proxy now strips the JPEG prefix before playback, and the embed origin follows the provider's current host. Source group headers in the Video Sources drawer center their provider name ("VidApi", "VixSrc Direct", "MyCima") with proper left padding.
- Version **3.2.7** (Android versionCode `3002007`). Windows, Android, Linux, macOS and iOS are all rebuilt for 3.2.7.

## 3.2.6 - Anime audio state and hardsub handling

- **Audio panel matches what is playing:** when English (DUB) is requested for an anime episode with no English dub, the Audio & Enhancement panel now checks/activates Japanese (Original · SOFTSUB) with "Currently playing - this episode has no English dub", dims the unavailable English (DUB) row without a checkmark (its subtext still says "Not available for this episode - playing Japanese (SUB)"), and the PAUSED info card badge reads SUB instead of DUB. The Audio chip already said Japanese (SUB).
- **AnimeHeaven is labelled Hardsub EN:** server rows now read `Direct 1080p MP4 (Hardsub EN)` / `Mirror 1080p MP4 (Hardsub EN)` because English subtitles are burned into those MP4s and cannot be turned off. Switching to one shows a one-time notice - "English subtitles are burned into this AnimeHeaven video and can't be turned off. Pick another source for clean subtitles." - and the Subtitles drawer shows the same note.
- **No double subtitles on hardsub sources:** with an AnimeHeaven source active, a chosen non-English softsub (e.g. German) is lifted 76px above the burned-in English line so the two do not collide; with English selected, auto-pick no longer stacks a second English softsub on top of the burned-in English (the chip shows Subtitle Off and the notice explains why).
- Version **3.2.6** (Android versionCode `3002006`). Windows, Android, Linux, macOS and iOS are all rebuilt for 3.2.6. Includes all 3.2.5 fixes.

## 3.2.5 - TV remote fix, anime sources, subtitles and one guide button

- **Android TV / Google TV remote in the player:** when the player controls are visible and no control is focused, Up/Down now moves focus into the bottom control row (last-used chip, else Episodes, else Subtitles) instead of changing volume, so Episodes and Subtitles are reachable with a physical TV remote. Left/Right still seeks; volume changes only while the volume control is focused; the seek bar keeps Left/Right for scrubbing while focused; OK on hidden controls still plays/pauses.
- **TV episode sheet:** on TV the Episodes sheet is a multi-row, vertically scrolling grid so Down walks through episodes; the active episode is centered vertically and the list resets to the top when opened. Phones and desktop keep the horizontal swipe strip.
- **AnimeHeaven sources fixed:** the resolver now skips the tiny `&bot` / `&error2` "Watch episodes on AnimeHeaven.Me" placeholder clips and size-checks each candidate, so Direct and Mirror are real episode mirrors instead of the splash clip. The stream health probe also rejects placeholder-sized MP4s and HTML bodies, so a splash clip is never shown as online.
- **Subtitles pick the complete release:** when anchor scores tie (typical for anime, where IntroDB has no anchors), the auto-pick now prefers the track that covers the whole episode over a partial provider track - e.g. the full OpenSubtitles German track instead of a provider VTT that starts ~2 minutes in. A toast says when your preferred subtitle language is not available for the source, and a track that fails to load no longer keeps a stale "German" label.
- **macOS subtitles and audio:** native WebKit text tracks (captions embedded in HLS) are kept disabled so they can no longer appear in English over the chosen German/other softsub, and the softsub layer is composited above the video plane on Apple WebKit. SUB / DUB / Auto keep falling back to Japanese SUB with a clear note when the source has no English dub.
- **One PC guide button:** the hand "Player Gestures" button and the keyboard button opened the same PC shortcut sheet; PC now shows only the keyboard button, while phones and TVs keep the gesture/remote button.
- Version **3.2.5** (Android versionCode `3002005`). Windows, Android, Linux, macOS and iOS are all rebuilt for 3.2.5. Includes all 3.2.4 fixes.

## 3.2.4 - Wi-Fi Sync roles, background playback, smarter Search, smoother pages, new platforms

- **Wi-Fi Sync one role per device:** paired clients show **Switch to Host**; an active host shows **Stop Sync Host** and hides pairing controls. Stopping frees the sync and discovery ports, keeps the PIN/port, and pairing as a client stops an active host first. Startup migrates devices with both flags to client mode.
- **Android background playback + lock screen:** foreground `mediaPlayback` service with platform `MediaSession` and `Notification.MediaStyle` (no new Gradle dependency), poster large icon with app fallback, white status icon, play/pause, previous/next, Close, tap-to-return, dismissible paused card, Android 13+ notification permission, and WebView kept resumed while playing.
- **Windows sound output identity:** MoonTV labels its own audio sessions in the Volume mixer with the app name and exe icon (and sets an explicit AppUserModelID), alongside a richer media card with poster, local icon fallback, playback state and position.
- **Search keyboard + suggestions:** Enter/IME or the magnifier runs search immediately, blurs and hides the keyboard; tapping outside or scrolling results dismisses the keyboard while taps still work; TV Down moves from the search bar into results/suggestions. The suggestions panel uses recents, local library/cache and live results already returned (no extra provider calls), max 8 rows with highlighted match, type tag and year; zero-result searches offer local "Try one of these" chips. Applied to the main search, episode jump field and profile cover search.
- **Search Popular matches category pages:** empty-query Movies/TV/Anime pills use the same cache keys and `getCategoryFeed(kind, genre)` endpoint as those pages (including genre), with cached instant paint + silent refresh; All mixes the three lists round-robin.
- **My List, Downloads, Continue Watching and Saved Moments split by type:** Movies/TV/Anime sections with counts, only shown when available; My List bucket filters apply inside sections and Downloads still groups episodes per title first. Saved moments now store their media type with automatic inference for older/synced bookmarks.
- **PC shortcut overhaul + cheat sheet:** shortcuts keep working after clicking OSD buttons or dragging sliders; focused sliders own arrows; mouse drags/clicks release focus; PC arrows always seek/volume; Tab walks controls; Enter activates keyboard-focused buttons; toggles ignore key repeat; Ctrl/Alt/Meta combos are ignored. `?`/`F1` or the new keyboard icon opens a grouped Playback / Seek / Volume / Display / Extras sheet built from the same list as Settings -> Shortcuts. Esc closes cheatsheet -> popovers/drawers -> focused control -> player. HUD feedback covers every action.
- **Smoother page updates:** directional route transitions (right/left/phone rise), short feed section stagger capped at 6 steps, skeleton-to-content crossfade, in-place list fade-through with scroll preserved, all disabled under Reduce Motion or the system reduced-motion preference. Player loading rings are driven by JavaScript with an elapsed-seconds timer so they keep moving even with OS animations off; native HLS is limited to Apple WebKit while Chromium/WebView2 waits for hls.js.
- **Subtitle language boxes fully clickable:** the whole language box picks the best version with hover/press/active/focus ring; translate and chevron stay separate; version rows use the full row except translate.
- **Volume popup dismisses:** outside click/tap blurs and closes; stage taps, swipes and Esc close; TV Up/Down adjusts volume and Left/Right moves away; dragging still works.
- **Larger PC icon + new platform builds:** PC icon master scale 3.2 (Android icon unchanged), separate full-bleed iOS icon master; CI adds Linux deb/rpm/AppImage, macOS 12+ universal dmg/app (ad-hoc signed, not notarized) and unsigned experimental iOS IPA jobs with artifact self-checks and `--locked` builds; desktop-only window calls are gated out on iOS. Native HLS fallback added for iPhone/iPad WebKit.
- Version **3.2.4** (Android versionCode `3002004`). Includes all 3.2.3 fixes.
## 3.2.3 - Maintenance update

- Same app as 3.2.2 with all fixes included; version bump (Android versionCode `3002003`) so everyone on 3.2.2 receives the latest build (provider-timeline subtitle sync, collapsible subtitle language rows, local-date episode unlock, new-on-streaming RECENTLY RELEASED row, centered PC window, PC Skip fix, larger PC icon). No functional changes beyond 3.2.2. Older releases stay available.

## 3.2.2 - Subtitle sync for every language, PC Skip fix, larger PC logo

- **Centered PC window:** the Windows app now opens centered on the screen on normal launch.
- **RECENTLY RELEASED TV row without a TMDB key:** home and the TV tab now add a new-on-streaming row from TVMaze's recent premiere schedule, so brand-new shows like Harry Potter appear even without a TMDB API key.
- **Episodes unlock on the displayed local date:** future episodes marked `AIRS DEC 27` now unlock at local midnight Dec 27 instead of waiting for US-Eastern/UTC midnight.
- **Collapsible language rows:** Subtitles -> Tracks now shows only language rows (translate icon + chevron-down); click the language name for its best-synced version, or expand the chevron to see every version for that language.
- **Provider-timeline subtitle sync:** VixSrc streams add a ~15s intro ident (and small mid-episode edits), which made every external subtitle run 14-16s out of sync. MoonTV now lists the provider's own official captions first (e.g. `English · VixSrc Stream`) and piecewise-maps every other subtitle version onto the exact stream timeline automatically.
- **Multiple subtitle versions per language (TV & Movies):** every language now lists several release-labelled tracks (e.g. `English · WEBRip Netflix`, `Arabic · 720p BluRay`, `English · DVDRip`, `Arabic · FLUX WEB-DL`) instead of one arbitrary version. Modern WEB/BluRay releases are ranked first, and Granite variants are kept too.
- **Auto-pick synced to the episode:** versions are scored against the episode's IntroDB recap / opening-title / credits anchors (few cues during the dialogue-free title gap, dialogue resuming after it, last cue near the credits), with a constant auto-shift when it clearly helps. Old mis-timed versions are skipped automatically.
- **Line-level timing refinement:** non-English versions are aligned to the best-synced English release's cue grid, correcting constant offsets (e.g. ~1s early WEBRip tracks) for that version only.
- **FPS drift correction:** the player estimates the real video frame rate and time-scales subtitle versions authored for 23.976 / 25 / 29.97 fps so they do not drift.
- **Remembered version and per-title timing:** the chosen release is saved per show for later episodes, and the `-0.5s / 0 / +0.5s` timing sync now sits at the bottom of Subtitles -> Tracks and is stored for that title only.
- **Preferred quality on the player:** the Quality & Video drawer now starts with a persistent Preferred quality section (Auto, 4K, 1080p, 720p, 480p, 360p). Playback starts on a source matching the preferred tier when available, adaptive HLS is capped to it, and Settings -> Playback exposes the same tiers.
- **Compact Subtitle chip:** the player chip now shows only the language (`Subtitle English`, `Subtitle English → AR` when translated); the full release name stays in the tooltip and tracks list.
- **PC Skip button fixed:** clicking Skip Intro / Recap / Outro with a mouse no longer pauses playback after skipping; the Cancel X has the same guard.
- **PC icon mark bigger:** the Windows icon mark is about 28% larger (~50% of the icon width); the Android/phone icon is unchanged.
- Version **3.2.2** (Android versionCode 3002002). Includes all 3.2.1 and 3.2.0 fixes. Older releases stay available.

## 3.2.1 - Fire TV / Fire Stick video fix

- **TV defaults to the Compatible video layer:** Fire TV, Fire Stick and Android TV now use the software-safe Compatible display mode by default, fixing the hardware-composited layer that rendered black screens or played only audio. Picking Performance explicitly in Settings -> Playback (or Player Settings -> Video display mode) still overrides it on that device.
- **Audio-only auto-recovery:** if a stream plays audio but decodes no video frames (for example HEVC/10-bit/4K anime levels a TV stick cannot decode), the player first forces the best H.264 HLS level, then switches to the next direct server automatically. With no backup it pauses instead of leaving a black screen. TV HLS playback also caps levels to the player size.
- **Richer diagnostics:** Export Diagnostics now includes the WebView user agent, device/display mode, H.264/HEVC/AV1 decoder support, HLS level codecs, video size and decoded frame counts in a `playback` section.
- Version **3.2.1** (Android versionCode 3002001). Includes all 3.2.0 fixes. Older releases stay available.

## 3.2.0 - Next Episode autoplay fix

- **Next Episode starts on its own:** pressing **Next Episode** while an episode is playing no longer leaves the new episode paused behind the loading screen until you press Play. The player pauses the old stream to switch, and that programmatic pause was treated as a viewer pause so the newly resolved stream skipped `play()`; switch pauses are now marked and ignored by the pause handler.
- **Fixed for every switch path:** picking another episode from the in-player episode list, switching anime SUB/DUB when streams are re-resolved, and Watch Party guests following a host episode change while playing now autoplay. Genuine pauses (Play/Pause, media key, sleep timer, frame-step, cast, paused Watch Party rooms) still stay paused on the next source.
- Version **3.2.0** (Android versionCode 3002000). Includes all 3.1.9 fixes. Older releases stay available.

## 3.1.9 - Settings audit fixes, real exports, native anime titles, PC icon matches phone

- **Reduce motion / Instant UI:** now also pauses hero auto-rotation, makes feed row paddle arrows jump instantly and skips the 220 ms profile-PIN switch delay.
- **Feed settings repaint immediately:** saving settings clears the per-tab feed DOM cache, so Recently Aired / Trending / Top Rated / Anime Schedule toggles, row ordering, title logos, Continue Watching and Pin My List update as soon as you return to a feed.
- **Profile - Library layout:** fixed the `mountProfileEmbeddedHub()` TypeError; Library, Dashboard, Story and all profile sub-tabs render.
- **No-op settings gated:** Navigation bar, Side rail animation (only shown for Left Spine Rail), Search layout and shortcut legend are hidden on phones/Phone layout; Desktop launch window and PC Remote Receiver are hidden on Android (Open Couch Remote stays available); auto-rotate landscape and auto PiP are hidden on Windows.
- **Working exports:** Back up now and Export Diagnostics use native saves - `Downloads/MoonTV` on Android via MediaStore (`AndroidBridge.saveTextFile`) and the Downloads folder on Windows (`save_text_export`) - with the real saved path in the toast instead of silent WebView2/Android download failures.
- **Safer Reset Settings:** two-tap confirmation, accurate description (clears saved API keys/tracker logins), restores hidden navigation sections immediately.
- **Honest settings:** MyAnimeList requires verified profile data before showing Connected; DoH is labelled as a diagnostic DNS probe only and dead `dnsCustomUrl` was removed; favorite-source head-start wait now gives Slot #1 extra seconds before auto-fallback; Anime title language "Native" renders AniList native titles; AnimeTV.mx has its own on/off toggle.
- **Polish:** TMDB key description includes season/episode overlay + Recently Released/Trending rows; HLS buffer labels match real 45/90/180/300s values; "Interface zoom" label; dynamic About build row; nav sound highlights Off by default.
- **PC icon matches phone:** Windows icons regenerated from the Android adaptive launcher art (flat `#0B0805` squircle with centered gold crescent/play mark).
- **Cleanup:** old local release binaries (2.5.5-3.1.7), old SHA256SUMS, workspace release copies/previews, leftover WebView2Loader.dll, retired TTFs and unused Android vector launcher drawables removed.
- Version **3.1.9** (Android versionCode 3001009). Older releases stay available.

## 3.1.8 - New premieres on TV (TMDB episodes & rows) + Clear Watch History

- **TMDB TV episodes and air dates:** when a TMDB API key is saved in Settings -> Sources, TV details overlay TMDB season episodes (names, overviews, stills, runtime, `air_date`). An episode dated today is unlocked immediately (on the date shown), so the new **Harry Potter** series (tt13918446) shows its two December 25 episodes (`The Boy Who Lived`, `The Sorting Hat`) as available while the January episodes stay locked as `AIRS ...`. Without a key the Cinemeta episode list stays and now converts each air timestamp to its US Eastern calendar air date (`2026-12-26T04:00Z` = Dec 25 US) compared with today's US date, so the same two Harry Potter episodes unlock and play through `VixSrc Direct` HLS even without a TMDB key; future episodes show their US air date (e.g. `AIRS JAN 03`).
- **Real Recently Released / Trending Today rows:** TV and Movies feeds use TMDB `discover` (`first_air_date.desc` / `primary_release_date.desc`, up to today, `vote_count.gte=50`, anime excluded) and `/trending/day` when a valid TMDB key is saved, with load-more pagination; Cinemeta rows remain the fallback without a key and for genre filters.
- **Clear Watch History:** new Settings -> System & About button (tap twice to confirm) clears Continue Watching, watched history, watched/skipped episode marks and the watch-day streak on the active profile while keeping My List, bookmarks, downloads, recent searches, profile and settings.
- **Recent searches removable:** every Recent chip on Search has an `x` remove button, plus a `Clear all` button next to the RECENT heading.
- **Android external links fixed:** Discord buttons (Join / Support / Feedback / Suggest an idea), RedotPay and tracker links now open through a native Android `Intent.ACTION_VIEW` bridge instead of the `am start` shell command that fails inside the app sandbox.
- Includes all 3.1.7 fixes. Version **3.1.8** (Android versionCode 3001008). Older releases stay available.

## 3.1.7 - Egyptian/Turkish source fix + Subtitles scroll fix

- **Egyptian and Turkish direct source:** MyCima Arabic Direct now gets priority `128` for Arabic/Turkish titles (ahead of VixSrc Direct at up to `110` and every embedded backup), validates the direct MP4 with `Range: bytes=0-0` before listing it, and retries once from a fresh page fetch.
- **Arabic title lookup without a TMDB key:** English-titled Arabic/Turkish cards are recognised from Cinemeta language/country metadata (`Special Case` `tt30808759` is Arabic/Egypt), and MyCima resolution looks up the Arabic title on Wikidata from the IMDb id (`Special Case` -> `حالة خاصة`, `Golden Boy` / Yalı Çapkını -> `الطائر الرفراف`) in parallel with the card title. A saved TMDB API key adds TMDB Arabic alternative/translated titles too.
- **Clear no-source notice:** if no direct Arabic/Turkish source is found, a notice appears as a toast, in the empty player state, on the embedded-player hint and in the Source drawer instead of silently leaving you on a 404 backup.
- **Subtitles settings scroll fix:** the subtitle dropdown handles Up/Down/OK/Back itself, keeps focus on its trigger without auto-focusing the filter input, ignores background D-pad navigation while open, throttles held repeats to 130 ms, debounces focus reveal, and hardware/gesture Back closes the open dropdown first. Phone Settings keeps its scroll position while changing subtitle options, and weight / translation-engine buttons update in place.
- Includes all 3.1.6 and 3.1.5 fixes. Version **3.1.7** (Android versionCode 3001007). Older releases stay available.

## 3.1.6 - No image reload + MyCima Arabic source

- Movies, TV, Anime and Home keep their rendered feed DOM and scroll position per tab, so switching tabs reuses loaded poster `<img>` nodes instead of repainting/reloading them.
- Added **MyCima Arabic Direct** resolver: searches MyCima by title, picks the matching season/episode page (live-tested on حالة خاصة), follows the `secure_stream` redirect and returns the direct MP4 source.
- TMDB Egyptian/Turkish rows use localized Arabic/Turkish titles so Arabic source search matching works.
- Includes all 3.1.5 and 3.1.4 fixes. Version **3.1.6** (Android versionCode 3001006). Older releases stay available.

## 3.1.5 - Clean artwork, TMDB rows & search fix

- **No more blank poster cards in search:** dead Cinemeta/Metahub artwork (such as the posterless Dexter entries) is checked server-side and removed, or replaced with a real TMDB poster when a TMDB API key is saved.
- **TMDB API key in Settings → Sources:** paste a free TMDB v3 API key locally to enable **UPCOMING** rows with release dates (e.g. `JAN 15, 2027`) and **EGYPTIAN SERIES** / **TURKISH SERIES** rows on Home and the Movies/TV feeds. The key is stored only on the device.
- **Search field contrast fixed:** the search input stays transparent/dark and uses a theme-colored selection highlight, so selecting “dexter” no longer turns white-on-white.
- Includes all 3.1.4 updates: RedotPay support, Discord buttons (Join Discord · Support · Feedback · Suggest an idea), refreshed Discord layout, posterless title details, strict Arabic subtitles (never Persian), TV timeline focus/volume fixes, and no silent fallback to blank embedded servers.
- Version **3.1.5** (Android versionCode 3001005). Older releases, tags and Discord #releases posts stay available alongside 3.1.5.

## 3.1.4 - RedotPay support + refreshed Discord

- **Support now uses RedotPay instead of Ko-fi** (PayPal-backed Ko-fi is unavailable in Tunisia). The Support pane shows the uploaded RedotPay QR code, **Open RedotPay**, and **Copy link** for <https://p.redotpay.com/m/kcXxuorVTp>.
- **Discord buttons:** Settings → Support and the Community Discord card now show **Join Discord**, **Support**, **Feedback** and **Suggest an idea**. Discord bug reports were renamed to Support, and the feedback forum was added to the app.
- **MoonTV Discord refreshed:** Splash Screen (#welcome, #rules), Information & Chats (#announcements, #releases, #feedback, #suggestions, #general, #support, #anime-talk, #off-topic) and VC (General, Radio).
- **Playback & TV fixes:** posterless Cinemeta titles open details instead of “Title not found”; Arabic subtitles never fall back to Persian/Farsi; the TV timeline keeps focus after seeking; TV volume adjusts with the remote when the volume control is focused; auto-fallback only switches between direct sources and never silently lands on a blank embedded server.
- Includes 3.1.3 Open Cinema removal, 3.1.2 original brand restoration, 3.1.1 TV seek lock / CTA focus / native voice search, 3.1.0 upcoming episode dates and movable seek bar, 3.0.1 TV fixes and MoonTV 3.0 Moonrise.
- Version **3.1.4** (Android versionCode 3001004). Older releases, tags and Discord #releases posts stay available alongside 3.1.4.

## 3.1.3 - Open Cinema removed

- **Open Cinema removed** from Movies, search, details and stream resolution: no Tears of Steel, Sintel or Big Buck Bunny filler rows or `OPEN` source labels. Movies uses only real catalog rows.
- Includes the 3.1.2 original `android-tv/tv_banner.png` brand (icon, Android TV banner, README, website, social preview), 3.1.1 TV seek lock / CTA focus / native voice search, 3.1.0 upcoming episode dates and movable seek bar, 3.0.1 TV fixes and MoonTV 3.0 Moonrise.
- Version **3.1.3** (Android versionCode 3001003).

## 3.1.2 - Original MoonTV brand restored

- **App icon + Android TV banner:** the launcher icons on Windows, Android, Android TV and iOS now use the gold crescent, play triangle and sparkle from `android-tv/tv_banner.png` on its warm-black background; the Android TV banner is that exact original artwork.
- **GitHub / website branding:** README cover, site icon/favicon, logo lockup and social preview now use the same mark and banner.
- Includes all 3.1.1 TV seek lock, CTA auto-focus and native voice-search fixes, plus 3.1.0 dates/seek bar, 3.0.1 fixes and MoonTV 3.0 Moonrise.
- Version **3.1.2** (Android versionCode 3001002). Earlier 3.1.1, 3.1.0, 3.0.1 and 3.0.0 releases stay available.

## 3.1.1 - TV seek lock, CTA focus & native voice search

- **Repeated forward/back seek no longer locks the TV controller:** synthetic TV seek keys stay with the player and never walk focus onto the seek bar or hidden buttons; leaving seek stops held seek acceleration and hidden controls always wake again.
- **Skip Intro / Skip Outro take focus when they appear:** one OK skips immediately, and focus restores cleanly when the prompt hides.
- **Play Next Episode takes focus when it appears:** the Play Now button on the Up Next card is focused automatically, so no scrolling up is needed.
- **Native Android TV voice search:** the search mic uses Android's `SpeechRecognizer` with microphone-permission handling, partial/final results, retry and a system voice-input fallback when no on-device recognition service exists.
- Version **3.1.1** (Android versionCode 3001001). Earlier 3.1.0, 3.0.1 and 3.0.0 releases stay available.

## 3.1.0 - Upcoming episode dates & TV timeline scrubbing

- **Release dates on upcoming series episodes:** Cinemeta/TMDB and TVMaze episode dates are compared with today; future episodes show `AIRS MON DD` (for example `AIRS DEC 25`) and stay locked. Unaired rows cannot play or download, so tapping an unreleased episode no longer opens the player and hits a 404.
- The existing **Show Upcoming / Hide Unaired** setting now applies to live-action series as well as anime.
- **TV timeline scrubbing:** focus the player's seek bar with the remote and use Left/Right to move the line (with hold-to-seek acceleration). The focused bar highlights in the accent colour, OK toggles play/pause, and focus stays on the timeline while scrubbing.
- Reported with Dexter: Resurrection episodes 9–10 and the TV seek-bar request.
- Version **3.1.0** (Android versionCode 3001000). Earlier 3.0.1 and 3.0.0 releases stay available.

## 3.0.1 — TV follow-up fixes

- **TV keyboard stays open:** Android remote forwarding now lets the system keyboard consume D-pad/OK while it is visible, and the keyboard request is re-asserted after focus settles if Android TV dismisses it during the OK key-up transition.
- **Player seek stays seek:** when the TV controller has auto-hidden, stale focus is cleared before Left/Right seeking, so repeated forward/back presses keep seeking instead of jumping to Full-screen/Subtitles.
- **First Up/Down only wakes controls:** when the player controller is hidden, Up/Down reveals it without changing volume. OK/Enter while hidden always pauses/resumes while watching.
- **Subtitle settings keep focus:** changing font weight, edge style or colour re-renders the panel without losing focus; the controller stays awake while adjusting subtitle options.
- **TV sliders work:** Left/Right explicitly steps Font size, opacity, background, position and timing sliders on Android TV synthetic remote events.
- Version **3.0.1** (Android versionCode 3000001).

## 3.0.0 — Moonrise

**A calmer MoonTV, focused on Movies, TV and Anime.**

### New look
- **Moonrise** default theme: midnight indigo ground, moon-gold accent, bone text and twilight-violet watch progress.
- New default type system: **Sora** (display), **Manrope** (body/UI) and **JetBrains Mono** (figures and metadata).
- New presentation layer for the navigation bar, section headers, genre pills, cards, Search, Settings, Profile and phone bottom bar.
- 28 themes: Moonrise plus the existing 27 dark and light palettes. Existing users keep their chosen theme; fresh installs start on Moonrise.

### Focused on video
- Removed the **Music** and **Manga** hubs, their navigation, profile shortcuts, Rust commands, local defaults and dedicated assets/styles.
- Phone navigation is now **Search, Movies, TV, Anime, Profile** — five tabs, no cramped seven-item bar.
- Removed the **For You** and **Because you watched…** rows. Home is curated: hero, Continue Watching, countdowns, Recently Aired/Released, Trending, My List, Airing Schedule and Pick For Me.
- Genre bar is compact by default: Pick For Me, All, five popular genres and **More**.

### Hero kept
- The current artwork-led hero keeps its structure: logo/title, metadata, synopsis, Play + My List, carousel arrows, counter and progress line; the 1:1 phone hero card stays intact.
- Refreshed with smoother typography, softer controls and theme-aware colours.

### TV fixes protected
- Native Android TV / Google TV remote bridge: D-pad, OK/Enter, DPAD_CENTER, Space and gamepad A reach the app.
- Short OK opens the focused card; long hold opens quick actions.
- Top bar stays hidden until the page reaches the top; Up moves row-by-row and only reveals the nav when there is no row above.
- Five-card TV rows, hold-to-seek with timer-driven acceleration, and the TV search keyboard bridge.

### Faster, lighter
- HLS playback support (`hls.js`) loads on demand after the app shell is ready instead of blocking startup.
- Removed the Music and Manga JavaScript modules and their large CSS block.
- Search keyboard now dismisses when a result opens on phone.

### Website & docs
- Rebuilt website in the Moonrise design with current screenshots, honest answers and working download links.
- Rewritten README, user guide, FAQ, privacy, security and release docs in the new voice.

### Existing features preserved
- Offline downloads, profiles, My List buckets, collections, bookmarks, AniList/MAL/Trakt integrations, Wi-Fi Sync, Couch Remote, Watch Party, Discord/Support links, signed updates and 27 legacy themes.

## Earlier releases

Release notes for 2.3.13 through 2.5.5 are preserved on GitHub for the current release only; older release posts and tags are removed as part of the 3.0 cleanup. Highlights from 2.5.x: Music and Manga hubs (since removed in 3.0), native TV remote forwarding, hold-to-seek, five-card TV rows, TV keyboard bridge, Up-navigation fixes and the universal Android update target.

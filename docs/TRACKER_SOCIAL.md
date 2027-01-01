# MoonTV Tracker Account & Social (AniList + MyAnimeList + Trakt.tv)

MoonTV uses **AniList, MyAnimeList (MAL), and Trakt.tv** directly as your account and social layer right on the **Profile** page (and split into dedicated **AniList**, **MyAnimeList**, and **Trakt.tv** tabs in **Settings**). There is no PC-hosted MoonTV server, email/Google login, or online presence counter.

## What you get

- **Friends list** — AniList accounts you follow + Trakt friends, merged in **Community → Friends**.
- **What they're watching** — Trakt's live `watching` state, plus recent AniList episode activity.
- **Friend Activity** — recent AniList progress posts and Trakt "watching now" entries.
- **Profile connections** — your AniList/Trakt avatars, handles and stats appear on the Profile page.
- **Tracker stats** — AniList following/followers, MyAnimeList friends/episodes/mean score, and Trakt friends/episodes/movies appear directly on your Profile & Settings cards.

## Connect MyAnimeList (MAL)

1. Open **Profile** (or **Settings → MyAnimeList**).
2. Type your public MyAnimeList username.
3. Press **Connect & Import MAL** to import your Watching, Plan to Watch, and Completed titles and load your MAL profile, stats, and friends.

## Connect AniList

1. Open **Community → Friends**.
2. Type your AniList username. Public profiles work without a token.
3. For private profiles (or to use the token for auto-progress), paste an access token from
   <https://anilist.co/settings/developer>.
4. Press **Save & Load Friends**.

## Connect Trakt

Trakt needs your own free API app for device-code login:

1. Create an app at <https://trakt.tv/oauth/applications/new>.
   - Redirect URI: `urn:ietf:wg:oauth:2.0:oob`
2. Copy the **Client ID** and **Client Secret**.
3. Open **Community → Friends → Trakt** and paste them, then **Save API App**.
   (They are also available in **Settings → System & About → Cloud Tracker Sync**.)
4. Press **Connect with code**. Your browser opens `trakt.tv/activate`; enter the 6-character code shown in MoonTV.
5. MoonTV saves the access + refresh token and loads your Trakt friends.

If you already have a Trakt access token, you can paste it under **Manual token / API app** as `client_id:token` or a bare token.

## Notes

- **In-app friend profiles:** tap **View profile** on any friend card to see their avatar, presence, now-watching, recent activity and links.
- **Chat:** AniList friends have **💬 Chat**, which sends real AniList private messages through your account. It requires an AniList access token (Community → Friends → Edit username / token). Trakt has no messaging API, so Trakt friends don't show a chat button.
- **No in-app comments or ratings:** episode/movie comments, star ratings, reactions and the Episode Discussions feed were removed. Use Discord for community discussion; Community profiles, Tracker Friends and Friend Activity remain.
- **Watch Party:** room state is relayed through public `ntfy.sh` topics using the room code; anyone with the code can read that room state.
- AniList rate limits: the app reads up to 4 pages of 50 follows and recent activity in one refresh.
- Trakt friends and `watching` depend on the friends' privacy settings; private profiles return no data.
- Presence labels:
  - **Watching now** — returned live by Trakt.
  - **Recently watched** — an AniList activity update from the last 6 hours.
  - **Offline** — no recent tracker activity.
- Trakt access tokens expire after 24 hours. MoonTV stores a refresh token and renews automatically when both the API app credentials and refresh token are present.


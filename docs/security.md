# Security

MoonTV is a local-first app. This page summarizes the protections in version 2.3.15 and the remaining trade-offs.

## Update security
- Update manifests are **Ed25519-signed**. The public key is embedded in the app; the private signing key is kept offline/outside the app.
- The app refuses unsigned manifests, rejects non-HTTPS download URLs and only installs packages listed in a verified manifest.
- The downloaded Windows EXE or Android APK is **SHA-256 verified** against the signed manifest before installation.
- Android additionally enforces the production APK signing certificate at install time.

## Backups
- Exported backup JSON files **redact** AniList, Trakt, Simkl, TMDB and Gemini tokens/keys.
- Restoring a backup keeps the device’s existing secrets instead of overwriting them.

## Local network (Wi-Fi Sync / Couch Remote)
- Temporary hosts are only active while enabled (sync 10 minutes; remote 4 hours or until closed).
- 6-digit PINs, random per session.
- Five failed attempts trigger a 30-second lockout.
- Sync/remote responses do not include wildcard CORS headers.
- Sync and remote traffic is HTTP on your local Wi-Fi; do not use them on untrusted networks.

## App sandbox
- MoonTV uses Tauri with a Content-Security-Policy that blocks inline/remote scripts.
- The local downloads proxy binds to `127.0.0.1` and blocks path traversal outside the downloads folder.
- Diagnostics exports redact API keys.

## Remaining considerations
- Tracker tokens are stored in the local profile file in plain text; protect your device account and don’t share app-data files.
- The Windows EXE is not Authenticode-signed (the in-app update path is signature/hash checked).
- Community, public profiles and Watch Party are public/shared by design.
- Third-party streaming providers are loaded as embedded pages and are outside MoonTV’s control.

## Reporting
For security or privacy questions, contact the developer through [Ko-fi](https://ko-fi.com/moontvapp).

# Security

MoonTV is a local-first desktop and mobile app. This page describes how updates, backups and local-network features are protected.

## Updates

- Update manifests are **Ed25519-signed** and verified by the app.
- Package files are checked against their **SHA-256** digests before installation.
- Update downloads require HTTPS; unsigned or invalid manifests are rejected.
- Android builds use the same production signing key so updates install in place. Check that you downloaded from the official GitHub Releases page or the MoonTV R2 bucket.

## Backups

- Exported backups redact tracker/API tokens.
- Restoring a backup keeps the device's existing secrets.
- Treat backup files as personal data: they can contain profiles, watch history and lists.

## Local-network features

- **Wi-Fi Sync** and **Couch Remote** use 6-digit PINs with a 30-second lockout after five wrong attempts, and no wildcard CORS headers.
- They are only active while enabled and only communicate on the local network.
- **Watch Party** uses the public ntfy.sh relay and is clearly labelled as public in the dialog. Use a different room code if an unexpected participant joins.

## Data on disk

- Settings, profiles, tracker tokens and downloads live in the app's private data directory.
- Android release builds are production-signed; debug keys are not used for public releases.
- MoonTV does not run a PC-hosted social server and does not require sharing credentials with any MoonTV-operated service.

## Reporting a security issue

Please report vulnerabilities privately to the maintainer through Discord or GitHub rather than posting exploit details publicly. Include the MoonTV version, platform, and reproduction steps without sharing live tokens or personal backups.

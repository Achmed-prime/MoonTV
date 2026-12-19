# MoonTV Releases

All official releases, downloads, SHA-256 checksums and release notes are published on the GitHub **Releases** page:

**➡️ [Download the latest MoonTV release](https://github.com/Achmed-prime/MoonTV/releases/latest)**

- **All releases:** https://github.com/Achmed-prime/MoonTV/releases
- **Changelog:** [changelog](changelog.md)

Each release includes the Windows EXE, Android APKs (arm64-v8a, armeabi-v7a and universal), `SHA256SUMS-<version>.txt` and release notes. All Android APKs are signed with the same MoonTV production key, so updates install in place and keep your data.

**Already on an older version?** Open **Settings → System & About → Check for updates** inside MoonTV. Updates are delivered through the signed manifest and verified before installation.

### Install

- **Windows:** download the EXE from the latest GitHub release and run it. SmartScreen may warn because it is not Authenticode-signed — choose **More info → Run anyway** from the official release. The Windows EXE is a single-file MSVC build with no separate `WebView2Loader.dll` needed.
- **Android:** download an APK from the latest GitHub release and allow installation from your browser/file manager. Choose arm64-v8a for modern phones, armeabi-v7a for older 32-bit phones, or Universal if unsure.
- **Requirements:** Windows 10/11 with WebView2 · Android 7.0+.

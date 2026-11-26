# Retro Typewriter Keyboard — Public APK Updates

This repository is a public, binary-only update channel for the Android app `com.retro.typewriter`. It contains release metadata and signed APK release assets; the application source repository and release signing key are not published here.

Installed users can open the app's settings and tap **检查更新**. The app contacts the public update channel only after that tap. It verifies the downloaded APK's SHA-256 before opening Android's installer; Android may ask the user to allow installs from this app and always requires confirmation to install.

- [Latest signed APK release](https://github.com/shuting52/retro-typewriter-keyboard-updates/releases/latest)
- [Current update metadata](https://github.com/shuting52/retro-typewriter-keyboard-updates/blob/main/update.json)

For each future release, upload the signed APK as a GitHub Release asset and update `update.json` with the app ID, monotonically increasing `versionCode`, `versionName`, exact asset URL, and SHA-256 digest. Use the same signing certificate so existing installations can upgrade in place.

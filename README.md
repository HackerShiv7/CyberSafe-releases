# Cyber Safe Mobile releases

Installable APKs for Cyber Safe Mobile.

| Version | Package | APK | SHA-256 |
|---|---|---|---|
| 1.14.0 | com.cybersafe.mobile (official signing key) | [CyberSafe-1.14.0.apk](CyberSafe-1.14.0.apk) | `e9823720050e50b1cfaa7bf5e0213bedba93a984bce949182ece9bd5c573b078` |
| 1.13.0-beta | com.cybersafe.mobile.debug (old test copy) | [CyberSafe-1.13.0-beta-debug.apk](CyberSafe-1.13.0-beta-debug.apk) | `badb55e479b06e0dd65b62755143108a9c1088b910ebc949ae350ced4d83af6d` |

From 1.14.0 the app is `com.cybersafe.mobile` and reads `latest-app.json` for updates. Old test copies (`.debug`) read `latest.json`; they move to the new app once and then ask to be removed.

To publish a new version: build with the same signing key, add the APK here, and update `latest-app.json` (versionCode, versionName, apkUrl, sha256, notes).

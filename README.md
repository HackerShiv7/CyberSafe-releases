# Cyber Safe Mobile releases

| Version | Package | APK | SHA-256 |
|---|---|---|---|
| 1.14.7 | com.cybersafe.mobile (official signing key) | [CyberSafe-1.14.7.apk](CyberSafe-1.14.7.apk) | `b6881ef5e584941030a44c53d7ca1b19b2de7b553245a55ae687dca6bc13593c` |

The app reads `latest-app.json` for updates. `minVersionCode` makes the update required for older versions.

`CyberSafe-upgrade-helper.apk` exists only so old test copies (`com.cybersafe.mobile.debug`, listed in `latest.json`) can update once: it opens on a locked screen that installs the real app and then asks to uninstall the old copy. It can't sign in or scan. Don't install it directly.

To publish a new version: build with the official signing key, add the APK here, and update `latest-app.json`.

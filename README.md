# Cyber Safe Mobile releases

| Version | Package | APK | SHA-256 |
|---|---|---|---|
| 1.14.6 | com.cybersafe.mobile (official signing key) | [CyberSafe-1.14.6.apk](CyberSafe-1.14.6.apk) | `c1d6e9771c902f8f37b300b6e315ba5c94630d4489566a381cd828d298db5d74` |

The app reads `latest-app.json` for updates. `minVersionCode` makes the update required for older versions.

`CyberSafe-upgrade-helper.apk` exists only so old test copies (`com.cybersafe.mobile.debug`, listed in `latest.json`) can update once: it opens on a locked screen that installs the real app and then asks to uninstall the old copy. It can't sign in or scan. Don't install it directly.

To publish a new version: build with the official signing key, add the APK here, and update `latest-app.json`.

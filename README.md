# PRP Browser Updates

This public repository contains only update metadata and release downloads for PRP Browser. The application source remains in the private `prp-browser` repository.

## Update feed

`https://raw.githubusercontent.com/prabeeshthottunkal93-crypto/prp-browser-updates/main/update.json`

When publishing a new version:
1. Build and test the APK from the private source repository.
2. Create a release in this repository.
3. Upload the APK asset with the exact name `PRP-Browser.apk`.
4. Update `update.json` with a higher `versionCode`, the user-facing `versionName`, release notes, and the download URL.
5. Publish the release.

The app should only offer an update when the feed's `versionCode` is greater than its installed version code.

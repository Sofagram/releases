# Sofagram releases

APK files of Sofagram, an unofficial Telegram client for TV (Android TV and Google TV). It is built step by step. Today it plays videos from your own Telegram chats and channels. Posts come next, then chats and messages.

Sofagram is an independent app. It uses the Telegram API. It is not made by, affiliated with or endorsed by Telegram.

This repository holds only release files. It has no source code.

## Best way: the Google Play test

With the Google Play test you get updates automatically.

1. Join the group with the Google account of your TV: https://groups.google.com/g/sofagram-testers
2. Open https://play.google.com/apps/testing/app.sofagram.androidtv and tap "Become a tester".
3. Install Sofagram on your TV from Google Play.

On Fire TV, Sofagram is in the Amazon Appstore.

## APK

Download the APK from [Releases](../../releases). It is for TV only. It needs Android 7.0 or newer.

An APK from this page does not update by itself. Check this page for new versions, or join the Google Play test.

## Check the file

Google Play signs the APK. It has the same signature as the app from Google Play. Each release lists:

- the SHA-256 checksum of the file,
- the SHA-256 fingerprint of the signing certificate.

To check the checksum on a computer: `shasum -a 256 sofagram-*.apk` (macOS, Linux) or `certutil -hashfile sofagram-*.apk SHA256` (Windows).

## Contact

Bugs and ideas: sofagram.org@gmail.com

[Privacy policy](https://sofagram.github.io/privacy/) · [Terms of use](https://sofagram.github.io/terms/)

© 2026 Sofagram. All rights reserved. You may download the APK and install it on your own devices. Please share a link to this page and do not upload the file to other sites.

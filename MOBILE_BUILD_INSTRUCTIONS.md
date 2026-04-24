# Build Momentum APK from mobile

You can build the APK without Android Studio by using GitHub Actions.

1. On your phone, open GitHub and create a new repository, for example `momentum-apk`.
2. Upload all files/folders from this ZIP into the repository.
3. Go to the repository's **Actions** tab.
4. Open **Build Momentum APK**.
5. Tap **Run workflow**.
6. Wait 3–8 minutes.
7. Open the finished run and download the artifact named **Momentum-debug-apk**.
8. Unzip it on your phone; inside is `app-debug.apk`.
9. Install it. Android may ask you to allow installing from your browser/file manager.

This produces a debug APK. It is fine for personal use/testing. For Play Store publishing, create a signed release APK/AAB later.

Google Drive sync note: if Google login does not work in the APK, create an Android OAuth client in Google Cloud Console using package `com.momentum.tracker` and the SHA-1 from the APK/signing key, then update the app's Google configuration as needed.

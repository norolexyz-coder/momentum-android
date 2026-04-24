# Momentum Android APK Project

Package: `com.momentum.tracker`
App name: `Momentum`

This is a native Android WebView wrapper around the existing single-file tracker app. The HTML is bundled at `app/src/main/assets/index.html`, so the app UI and localStorage data work offline.

## Build APK
1. Open this folder in Android Studio.
2. Let Android Studio sync Gradle.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Install the APK from `app/build/outputs/apk/debug/app-debug.apk`.

## Google login / Drive sync note
The original app uses Google Identity Services and Drive sync from the HTML. For APK builds, Google may require the OAuth consent flow and client setup to match the Android package. Use package name `com.momentum.tracker` when creating an Android OAuth client in Google Cloud Console.

For a release build, generate a signing key and add its SHA-1 fingerprint to Google Cloud Console.

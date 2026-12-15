# Star catcher (Android)

The game is a single HTML page (`app/src/main/assets/index.html`) shown full screen in a WebView.

## Build the APK

1. Install Android Studio and open this folder (`StarCatcher`).
2. Let Gradle sync. Android Studio offers to download anything missing.
3. Plug in a phone with USB debugging on, or start an emulator, then press Run.
4. For a file to install or share: Build > Build Bundle(s) / APK(s) > Build APK(s).

## Change the game

Edit `app/src/main/assets/index.html` and rebuild. No Kotlin changes are needed.

## Before publishing to Google Play

- Change `applicationId` and `namespace` in `app/build.gradle.kts` (and the package folder and
  `package` line in `MainActivity.kt`) from `com.example.starcatcher` to your own.
- Add an app icon (File > New > Image Asset) and sign a release build.

## Get an APK without installing anything

1. Create a new GitHub repository and upload the contents of this folder (keep the `.github` folder).
2. Open the repository's Actions tab. The "Build APK" workflow runs on every push, or run it by hand.
3. When it finishes (a few minutes), open the run and download `star-catcher-apk`. Unzip it to get `app-debug.apk`.
4. Copy the APK to your phone and open it. Android asks you to allow installs from that source.

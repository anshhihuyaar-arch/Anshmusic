# Music FM — Android APK build

This project wraps the supplied `anshindex.html` as an Android app using Capacitor.

## Build on GitHub (no PC required)

1. Create a new **public or private** GitHub repository.
2. Upload the contents of this ZIP so `package.json`, `capacitor.config.json`, `www/`, and `.github/` are at the repository root.
3. Open **Actions** → **Build Music FM APK**.
4. Tap **Run workflow** (or wait for the first push build).
5. When the run finishes successfully, open the run and download the `Music-FM-debug-APK` artifact.
6. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.

The workflow builds a **debug APK** for testing/installing on your own Android device. A Play Store release requires a separately signed release build.

## App details

- App name: Music FM
- Android application ID: `com.anshmaurya.musicfm`
- Web assets: `www/index.html`

The original HTML uses generated Web Audio tones for its demo tracks; it does not include licensed/streaming song files.

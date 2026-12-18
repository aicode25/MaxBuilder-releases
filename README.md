Max builder
An Android app (Kotlin + Jetpack Compose) that turns any Gradle-based Android project into an installable APK using GitHub Actions — straight from your phone. Import a project ZIP, tap Build APK, and the app uploads it to your GitHub repository, runs Gradle there, downloads the APK and lets you install or share it.

Package: com.max.builder.app · App name: Max builder

Features
Import a project as a ZIP (Kotlin or Java, single or multi-module)
Builds in the background (foreground service) — keep working or close the app
Private or public repository (choose in Settings → Build repository)
Debug or Release build type
Release: the APK is signed automatically and published in the repository's Releases section on GitHub (tag <project>-v<run number>)
A generated, formatted README (badges, download link, project table) is pushed to the repository
Notification shows only the current step and a timer — no download icon / progress bar
Instant start: the logo splash shows the moment you tap the app (no black screen), saved data loads in the background, and the APK is small (no huge icon library) builds need internet and the app tells you when you're offline
Exact build errors in the log, with a one-tap copy button
Build history with Install and Share
Setup
Create a classic Personal Access Token with the repo and workflow scopes (GitHub → Settings → Developer settings → Tokens). Release builds use the workflow's own token, so no extra scope is needed.
In the app: Settings → GitHub, paste the token, Save & verify.
Settings → Build repository: type a name, pick Private or Public, tap Use / Create (visibility applies when the repository is created; an existing repo keeps its own).
Home → Import Project ZIP, then Build APK.
Building this app itself
Open the folder in Android Studio, or push it to GitHub and run the APK Build workflow (.github/workflows/build-debug-apk.yml) from the Actions tab. Launcher icon: adaptive, round-friendly, with a themed (monochrome) variant for Android 13+.

Notes
Every build (Debug and Release) is signed with the same fixed key that ships inside Max builder, so a new build installs as an update over the old one without uninstalling. A build made before this change used a random key, so it has to be uninstalled once; after that updates work. The key is the same for every Max builder user, so it is for testing only.
Settings › App signing key: choose My own key to import a keystore (.jks/.keystore/.p12) or create a new one in the app. It then signs every Debug and Release APK and every AAB. The key is encrypted on the phone and stored as GitHub Actions secrets of the build repository (never as a file in the repository), so it works with private and public repositories. Export a backup and keep the password: a lost key means the app can never be updated on Google Play.
Settings › Output format: AAB (Google Play) builds a signed Release app bundle for the Play Store (needs your own key). APK builds an installable file.
ESP8266 / ESP32 / PlatformIO / Arduino sketches (.ino) build to a firmware .bin (PlatformIO on GitHub Actions); pick the board in Settings › Microcontroller board.
The in-app updater reads package=… versionCode=… from the GitHub release notes (added automatically to Release builds) and skips releases of other apps.
Settings › Publish releases: upload a finished APK / AAB / firmware as a GitHub Release of a separate repository (only the file, never the source), with the Publish button or automatically after every Release build. The app's own updates are read from AppConfig.UPDATE_REPO (aicode25/MaxBuilder-releases).
Supported projects: native Gradle (Kotlin/Java, Compose, multi-module, NDK, Kotlin Multiplatform), Flutter, React Native, Expo, Capacitor / Ionic and Cordova. Not supported: Unity, Godot, Unreal, .NET MAUI/Xamarin (they need their own toolchains or licenses).
While a build runs you can Cancel it (the GitHub run is stopped too). While the APK downloads, Pause stops the download and Resume continues from the same byte.
The workflow is pushed with every build; the run is found by the commit SHA (workflow_dispatch is only a fallback).
Updates and protection
Remote updates: publish Max builder with a Release build (it creates a GitHub Release in the build repository). Set AppConfig.UPDATE_REPO to that repository (or type it in Settings > App updates). Installed copies show the bell on the home screen, send a notification, download the new APK and install it only if it is signed with the same key as the installed app.
Integrity lock: build Max builder as a Release with My own key, copy the SHA-256 from Settings > Security into AppConfig.PINNED_CERT_SHA256, build again. A changed or re-signed copy, a debuggable copy or an attached debugger then refuses to open.
Release builds are shrunk and obfuscated; app backup is off; the workflow templates and the built-in key are stored AES-GCM encrypted in the APK (tools/assets-src holds the readable sources, run python3 tools/encrypt_assets.py after changing one). No protection is absolute: a determined attacker with a rooted device can still analyse an app, this only raises the effort a lot.
App updates
The bell at the top of Max builder shows a new version of the app. Update now downloads the APK from the GitHub Release of the update repository (Settings › App updates; if empty, the repository you build into). The file is accepted only if it is Max builder, newer than the installed version and signed with exactly the same key as the installed app. This is checked after the download and again right before the installer starts; otherwise it is deleted and nothing is installed.

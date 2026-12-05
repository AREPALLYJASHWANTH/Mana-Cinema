# Mana Cinema

Mana Cinema is an Android movie and series streaming app. The Android client is
implemented in Kotlin with Jetpack Compose and Material 3; despite an older
project note mentioning Flutter, this repository is a native Android project.

## Features

- Movie and series browsing, search, details, watchlists, and profiles
- Media3/ExoPlayer playback, including HLS, DASH, and SmoothStreaming modules
- Playback progress and catalog caching with Room
- Firebase Authentication, Realtime Database, Firestore, Cloud Functions, and
  push-notification integration
- Downloads, offline-related local data, and Chromecast support
- Localized UI resources for Bengali, Hindi, Tamil, and Telugu

Availability of a feature can depend on Firebase configuration, backend data,
device capabilities, and account permissions.

## Project layout

| Path | Purpose |
| --- | --- |
| `app/` | Android application, Compose UI, playback, downloads, and local database |
| `functions/` | Firebase Cloud Functions (Node.js 20) |
| `server/` | Administrative scripts for Firebase operations |
| `database.rules.json` | Realtime Database security rules |
| `firestore.rules` | Firestore security rules |
| `AUDIT_REPORT.md` | Existing audit notes, verification status, and known follow-up work |

The main Android package is `com.manacinema.app`. `MainActivity` launches the
Compose UI; `MovieViewModel` coordinates screen state and `MovieRepository`
connects Firebase data with local Room storage.

## Requirements

- JDK 17
- Android SDK platform 34 and compatible Android build tools
- Firebase project configuration and a Firebase API key
- Node.js 20 and npm for Cloud Functions work
- Firebase CLI for deploying Firebase resources

## Android setup and build

1. Open the project root in Android Studio or AndroidIDE and configure the
   Android SDK.
2. Provide `FIREBASE_API_KEY` in the root `secrets.properties` file:

   ```properties
   FIREBASE_API_KEY=your-firebase-api-key
   ```

   The build also accepts the `FIREBASE_API_KEY` environment variable. Do not
   commit `secrets.properties`, `local.properties`, service-account files, or
   signing credentials; these are ignored by Git.
3. Build and run the local unit tests:

   ```sh
   bash ./gradlew assembleDebug
   bash ./gradlew testDebugUnitTest
   ```

   To build the debug APK and copy it to the project root:

   ```sh
   bash ./gradlew copyApk
   ```

Release APK assembly additionally requires the release signing properties
(`RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, and
`RELEASE_KEY_PASSWORD`) in `secrets.properties` or the environment. Use a
keystore that you control and keep it out of source control.

## Firebase backend

The Firebase CLI configuration points to the rules in this repository and the
Cloud Functions in `functions/`. Before deploying, verify the selected Firebase
project, review the rules and function changes, and back up production data when
appropriate. Some functions require server-side secrets or admin privileges;
never put service-account credentials in the Android app.

Install Functions dependencies when working on the backend:

```sh
npm --prefix functions install
```

The scripts in `server/` perform administrative operations. Read each script
and confirm its target project and options before running it.

## Verification

Run Android builds and tests in an environment with a working Android SDK. The
existing `AUDIT_REPORT.md` documents earlier environment-limited build attempts
and device/Firebase checks that still need live verification; consult it before
treating those checks as complete.

# VideoFlow — Android local video player

VideoFlow is an Android Studio project for a minimal, immersive local-video player.

## First version features
- Opens directly into a full-screen, portrait video experience.
- Hides Android status and navigation bars (swiping from the screen edge can temporarily reveal system bars, as Android requires).
- The only persistent control is the exact three-line menu image supplied for this project, at the top-left.
- Imports multiple videos from the Android document/photo picker (`video/*`).
- Stores selected content URIs and restores the library on later launches when Android's persisted permission remains valid.
- Vertical swipe navigation through a shuffle-bag queue: each imported video appears once per shuffle round before a new round is randomized.
- The currently selected video loops continuously until the user swipes to another video.
- Tap the video to pause/resume without showing permanent playback controls.
- Menu actions for importing, viewing/removing videos, and reshuffling.
- Video is center-cropped to fill the screen.

## Build and run
1. Open the `VideoFlow` folder in Android Studio (Android Gradle Plugin 8.7.3 / Kotlin 2.0.21).
2. Allow Gradle sync to download dependencies.
3. Run the `app` configuration on an Android phone (minimum Android 8.0 / API 26).

This workspace did not have the Android SDK/Gradle build toolchain installed, so an APK has not been compiled or device-tested here. The project source is provided for building in Android Studio.

## Build using only an Android phone (cloud build)

This project includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`.
To build without installing Android Studio on the phone:
1. Create a GitHub repository in your mobile browser.
2. Upload the contents of this `VideoFlow` project into the repository, preserving folder paths (including `.github/workflows/build-apk.yml`).
3. Open the repository's **Actions** tab and run **Build VideoFlow APK** (or push to `main`/`master`).
4. Open the completed workflow run, find **Artifacts**, and download `VideoFlow-debug-apk`.
5. Extract the downloaded artifact ZIP on your phone, tap `app-debug.apk`, and allow installation from that browser/file manager if Android asks.

The cloud workflow uses Java 17, Gradle 8.9, Android platform 35, and produces a debug APK. A successful cloud build is not a substitute for testing playback on your specific phone.

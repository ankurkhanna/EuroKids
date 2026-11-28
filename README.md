# EuroKids

A colorful, offline-friendly arcade racing game for ages 9–12. English UI, touch controls, keyboard support in browser, collectible stars, traffic dodging, and increasing speed.

## Build the Android APK
1. Install Android Studio (with Android SDK Platform 35 and a compatible JDK).
2. Open this `EuroKids` folder in Android Studio.
3. Allow Gradle sync to finish.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Find the APK at `app/build/outputs/apk/debug/app-debug.apk`.

Command line alternative from this folder:
`gradle assembleDebug`

The APK is not prebuilt in this package because this build environment does not include the Android SDK or Gradle. The complete Android Studio project and playable game are included.

## Play without building
Open `app/src/main/assets/index.html` in a modern browser. The game runs locally and does not need a network connection.

# ENOFALLOWERS Android project

Android Studio project. App display name: ENOFALLOWERS.

## Build APK
1. Open this folder in Android Studio.
2. Let Gradle sync. Install Android SDK Platform 35 if prompted.
3. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Android Studio creates the debug APK under app/build/outputs/apk/debug/.

## What it does
The app wraps the ENOFALLOWERS follower comparison page in an Android WebView. Users manually import Instagram JSON follower export files. The first import saves a baseline; later imports compare the new list against it.

It does NOT connect to Instagram, scrape arbitrary profiles, or provide live/unfollower notifications. Results depend on the export data the user imports. Data is stored in the app's WebView local storage.

# How to Build the Installable Android `.apk`

## Option 1: Zero-Install Cloud Build (GitHub Actions — Easiest!)
1. Unzip this folder and upload all files to a new GitHub repository.
2. Open the **Actions** tab on GitHub and click **Run workflow** on `Build Android APK`.
3. After ~2 minutes, download `WhaleSync-Mobile-Debug-APK` (`app-debug.apk`) and install it on your Android phone.

## Option 2: Local Build (PC with Node.js + Android Studio)
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
Your `.apk` will be generated at:
`android/app/build/outputs/apk/debug/app-debug.apk`

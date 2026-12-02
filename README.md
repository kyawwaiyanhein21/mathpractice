# Get the APK without installing anything (GitHub Actions)
1. Create a free GitHub account and a new repository.
2. Upload everything in this folder (including the hidden .github folder). If the folder does not upload,
   use Add file > Create new file, type .github/workflows/build-apk.yml and paste the file contents.
3. Open the Actions tab > Build APK > Run workflow. It takes about 5-8 minutes.
4. Open the finished run, download the ARM-LAB-apk artifact (a zip containing app-debug.apk).
5. Copy app-debug.apk to your Android phone and open it (allow "install unknown apps" when asked).

# ARM-LAB Android app

Kinematics and inverse kinematics game for Android (Capacitor wrapper around www/index.html).

## Build an APK (needs Node 18+ and Android Studio)
1. npm install
2. npx cap add android
3. npm run assets   (optional: app icon from /assets)
4. npx cap sync android
5. npx cap open android, then in Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
   The APK is in android/app/build/outputs/apk/debug/. Copy it to a phone and open it (allow "install unknown apps").
   Or plug in a phone with USB debugging and press Run.

Landscape (recommended): in android/app/src/main/AndroidManifest.xml add to the <activity> tag:
android:screenOrientation="sensorLandscape"

Play Store: Build > Generate Signed Bundle (AAB). A Google Play developer account is a one-time $25 fee.

## No Android Studio? Two shortcuts
- Host the www folder (GitHub Pages / Netlify drop), open the link in Chrome on Android, menu > Install app.
- Or use https://www.pwabuilder.com with your hosted link to download an Android package.

## Notes
- Touch controls (arrow pad + Elbow button) appear automatically on phones. In IK levels drag a finger on the canvas.
- The smart AI tutor only runs inside claude.ai. In the app it uses the built-in keyword tutor.
  Bringing the AI tutor to the app needs a small backend that holds an API key.
- Progress and settings are saved on the device (localStorage).

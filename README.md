# OrderHub Android app v1.0.0

One app per restaurant. Change the 4 lines at the top of app/build.gradle
(STORE_URL, APP_NAME, APP_ID, BRAND_COLOR), then build.

Build an APK (Windows or Mac)
1. Install Android Studio: https://developer.android.com/studio
2. Android Studio > Open > choose this folder (orderapp-android-v1.0.0). Wait for "Gradle sync" to finish.
   If it offers to upgrade the Android Gradle Plugin, click Upgrade.
3. Build > Build App Bundle(s) / APK(s) > Build APK(s)
4. Click "locate" — the file is app/build/outputs/apk/debug/app-debug.apk

Install on a phone with USB
- Copy app-debug.apk to the phone (USB, WhatsApp, email…), open it, allow "Install unknown apps", Install.
- Or: phone Settings > About phone > tap Build number 7 times > Developer options > USB debugging ON,
  plug in USB, then press the green Run ▶ button in Android Studio.

Google Play (later)
- Build > Generate Signed App Bundle or APK > Android App Bundle > create a key (keep the .jks file and passwords safe forever).
- Upload the .aab in Google Play Console (developer account $25 once).
- For every update: raise APP_VERSION_CODE by 1.

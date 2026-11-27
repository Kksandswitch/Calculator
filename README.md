# Calculator APK builder

This folder builds an Android APK of the calculator web app using
Capacitor, with the actual build running for free on GitHub Actions
(no Android Studio or SDK needed on your side).

## Steps

1. Create a new, empty repository on GitHub (public or private).
2. Upload every file in this folder to it, keeping the same folder
   structure (the `.github/workflows` folder must stay as-is).
3. On GitHub, open the repo's **Actions** tab. A workflow called
   "Build APK" runs automatically. If it doesn't start, click it and
   press **Run workflow**.
4. Wait for it to finish (a few minutes), then open the finished run
   and download the **calculator-debug-apk** file under "Artifacts".
   It's a .zip containing `app-debug.apk`.
5. Copy `app-debug.apk` to your phone and tap it to install. You may
   need to allow "Install unknown apps" for your file manager or
   browser once, in Android Settings.

This produces a debug build, which is fine for your own use. It is
not signed for the Play Store.

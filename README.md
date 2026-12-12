# Snooker Counter: get the APK without installing anything

Option A: GitHub builds it for you (free, no Android Studio)
1. Make a free account at github.com and click New repository (name it snooker-counter, keep it Public or Private).
2. Click "uploading an existing file" and drag in EVERYTHING from this folder (www, package.json, capacitor.config.json, the .github folder). Click Commit.
   - If the .github folder did not upload: click Add file > Create new file, type  .github/workflows/build.yml  as the name, paste the contents of build-apk-workflow.yml, and Commit.
3. Open the Actions tab. Wait for "Build APK" to finish (about 5 to 8 minutes). If it does not start, click Build APK > Run workflow.
4. Click the finished run, scroll to Artifacts, download snooker-counter-apk. Unzip it to get app-debug.apk.
5. Send app-debug.apk to your phone, open it, and allow "Install unknown apps" if asked.

Option B: Android Studio on a computer
Run: npm install, npx cap add android, npx cap sync, npx cap open android.
Then Build > Build APK(s). The file is android/app/build/outputs/apk/debug/app-debug.apk

To change the app later, edit www/index.html and build again.
Note: fonts load from Google Fonts, so the first launch needs internet. History and saved players are stored on the phone.

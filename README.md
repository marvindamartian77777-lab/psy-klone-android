# PSY-KLONE Android APK (free build)

This project wraps your existing Hercules website in an Android WebView app.

- App name: PSY-KLONE
- Package: `com.psyklone.app`
- Website: https://psy-klone.onhercules.app/
- Build output: `app/build/outputs/apk/debug/app-debug.apk`

## Easiest free build: GitHub Actions

You can do this from an Android phone using a browser.

1. Sign in to or create a free GitHub account at https://github.com/.
2. Create a new **public** repository named `psy-klone-android`.
3. On the new repository page choose **Add file → Upload files**.
4. Extract this ZIP on your device first, then upload the *contents* of the `psy-klone-android` folder (including the hidden `.github` folder). If your phone's file picker hides dot-folders, use GitHub's web editor or a computer to add `.github/workflows/build-apk.yml`.
5. Commit the files to the `main` branch.
6. Open the repository's **Actions** tab. Select **Build PSY-KLONE APK**, then **Run workflow** if it has not started automatically.
7. Wait for the workflow to finish successfully. Open the completed run and download the artifact named **PSY-KLONE-Android-APK**.
8. Extract the downloaded artifact ZIP. Install `app-debug.apk` on your Android phone. Android may ask you to allow installation from your browser or file manager.

## Important notes

- This is a debug APK for personal testing and direct installation. It is not a Play Store release.
- The APK loads your live Hercules website; it does not contain a copy of the website. Internet access is required.
- Your Hercules account, app permissions, and website availability remain controlled by Hercules.
- Some third-party sign-in flows may open or behave differently inside a WebView. Test login, app creation, uploads, downloads, and navigation on your phone.
- Do not put API keys, passwords, signing keys, or other secrets in this public repository.
- For a Play Store release, create a properly signed release build and review current Google Play requirements.

IMM Loss Calculator - Android Studio / GitHub Actions project

This project contains an offline Android WebView app. A GitHub Actions workflow is included
so the debug APK can be built in the cloud without a PC.

BUILD FROM A PHONE:
1. Download and extract this ZIP using your phone's file manager.
2. In Chrome, open https://github.com and sign in / create an account.
3. Create a new PUBLIC repository named imm-loss-calculator.
4. Upload the extracted project files and folders to the repository root.
   Ensure hidden folder .github/workflows/build-apk.yml is uploaded too.
5. Open the repository's Actions tab. Select "Build IMM Loss Calculator APK".
6. Tap "Run workflow" (or wait for the first push build to finish).
7. Open the completed workflow run, scroll to Artifacts, and download
   IMM-Loss-Calculator-APK. Extract it to get app-debug.apk.
8. Open app-debug.apk on your Android phone and allow installation from this source if Android asks.

App ID: com.imm.calculator
Minimum Android: 6.0 (API 23)
The APK is unsigned debug build, suitable for personal testing. Do not publish it as a
production Play Store release without creating and protecting a release signing key.

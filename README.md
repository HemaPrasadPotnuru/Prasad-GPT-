# Prasad GPT Android project

This wraps the supplied Prasad GPT Live HTML in an Android WebView app.

## Build APK (free)
1. Create a GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Run **Build Prasad GPT APK** (or push to `main`).
4. Open the completed workflow run and download the `Prasad-GPT-debug-APK` artifact.
5. Extract it and install `app-debug.apk` on your Android phone. You may need to allow installation from that source.

The app needs internet for OpenRouter. Enter your API key in the app's Settings. The supplied HTML keeps the key in page memory until reload; do not share screenshots containing it.

This is a debug APK for personal testing, not a Play Store release. A production release should use a secure backend so the API key is not exposed to a client app.

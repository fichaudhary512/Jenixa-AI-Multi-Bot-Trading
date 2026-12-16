# Android build status

The repository currently stores the source project in
`Jenixa_AI_Multi_Bot_Trading_Android.zip`. The GitHub Actions workflow
`.github/workflows/android.yml` extracts that archive and attempts to build
a debug APK.

## Build

1. Open the repository's **Actions** tab.
2. Select **Build Jenixa AI Multi-Bot Android APK**.
3. Choose **Run workflow** and enter the deployed HTTPS app URL.
4. Download the `Jenixa-AI-Multi-Bot-Android-APK` artifact after a successful run.
5. Extract the artifact and install `app-debug.apk` on Android.

## Important offline limitation

This first APK workflow uses the deployed HTTPS app URL because the current
application has server-side API routes for market candles, screenshot scanning,
and WhatsApp alerts. Those server routes are not included in a standalone
Android package. Therefore this first build is a WebView wrapper around the
deployed site and still needs internet for the live site and server APIs.

The PWA service worker caches a limited app shell, but that is not proof that
all screens, charts, market feeds, or server functions work offline. A later
offline-native milestone must verify the actual production build output,
bundle the web assets into Capacitor, and add clear offline states for features
that require a server. Do not treat this first APK as a fully offline app.

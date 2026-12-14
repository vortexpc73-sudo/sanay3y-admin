# Sanay3y Android app

Android WebView wrapper for the Sanay3y customer PWA.

- Package: `com.sanay3y.egypt`
- Minimum Android: API 24
- Customer app URL: https://vortexpc73-sudo.github.io/sanay3y-admin/app/

## Build

Use JDK 17 and Gradle 8.9:
```bash
gradle -p android :app:bundleRelease
gradle -p android :app:assembleDebug
```

## Google Play upload signing

The release AAB must be signed with a persistent upload key before uploading to Google Play. Never commit the keystore or passwords to this repository and never send them in chat.

Create an upload keystore locally and keep a secure backup. Then add these repository Actions secrets under Settings > Secrets and variables > Actions:

- `SANAY3Y_UPLOAD_KEYSTORE_BASE64`: Base64-encoded contents of the keystore file.
- `SANAY3Y_STORE_PASSWORD`: keystore password.
- `SANAY3Y_KEY_ALIAS`: key alias.
- `SANAY3Y_KEY_PASSWORD`: key password.

The Android workflow detects the keystore and signs the release AAB when all required secrets are configured. Without them, the AAB is unsigned and is not ready for Play Console upload. The debug APK remains for local testing only.

Before Google Play submission, complete device testing, privacy policy and Data safety declarations, store assets, and policy review. This app currently wraps the customer PWA in a WebView; Google Play may reject apps with limited functionality, so meaningful app-specific functionality and a policy review are required before submission.

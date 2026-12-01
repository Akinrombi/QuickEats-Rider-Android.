# ZENZORA Rider & Driver Android wrapper

This is the Android WebView wrapper for the live ZENZORA partner site. It does not replace the partner website or its backend.

## Current behavior
- Opens the ZENZORA Rider & Driver partner site over HTTPS.
- Enables JavaScript and browser storage required by the dashboard.
- Requests location only for the trusted ZENZORA partner website.
- Shows an in-app explanation before Android displays the location permission prompt.
- Supports Android's system file picker for rider identity and vehicle-document uploads; it does not request broad storage permissions.
- Uses foreground/while-in-use location only. This wrapper does NOT guarantee background GPS tracking after Android suspends the app.

## Android build
- Compile SDK: 36
- Target SDK: 36
- Minimum SDK: 23
- Existing application ID ng.quickeats.rider is intentionally retained for update compatibility. Do not change it if a Play listing already exists under this ID.

## Build artifacts
GitHub Actions creates a debug APK preview when no upload key is configured. A debug APK is for testing only and must not be uploaded to Google Play.

For a signed Play Store AAB, add these GitHub Actions repository secrets:
- ANDROID_KEYSTORE_BASE64: base64-encoded upload keystore
- ANDROID_KEYSTORE_PASSWORD
- ANDROID_KEY_ALIAS
- ANDROID_KEY_PASSWORD

After the secrets are configured, run the Build ZENZORA Rider Android workflow. It produces a signed release AAB and APK.

## Still required before Play submission
- Implement and test a native foreground location service if continuous rider GPS while the app is backgrounded is required. The current wrapper deliberately does not request background location.
- Public ZENZORA Privacy Policy and external account-deletion request page are now deployed and linked from the Rider/Driver profile. The request form and admin review process still need an end-to-end test; requests are reviewed manually and do not instantly delete accounts.
- Complete Google Play Data safety, location declarations, store listing, content rating and reviewer access.
- Test Google sign-in, OTP flows, location denial, app lifecycle, active delivery, active passenger trip and account deletion on physical Android devices.
- Review the final package name and signing key against the actual Play Console listing before first upload.

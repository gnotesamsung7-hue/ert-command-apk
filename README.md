# ERT Command (Android app)

The CCF CW ERT **Volunteer Management** portal as an Android app.

- It opens the live portal at `gnotesamsung7-hue.github.io/ccf-cw-ert-portal/admin.html`, with the same Firebase records and command PIN as the website.
- Website updates reach the app automatically. You only rebuild the app if the website address changes (edit `START_URL` in `MainActivity.java`).
- The team access code is **not** in the app (this repo is public). The first time it opens, the portal asks for the code and remembers it on that phone.
- The Volunteer Portal and Team Leader's Portal are **not** in the app. Links to them open in the phone's browser.
- **Export backup** and **Volunteers CSV** save to the phone's **Downloads** folder. **Import backup** opens the phone's file picker.

## Build

Every push to `main` builds the APK on GitHub Actions:
**Actions → Build ERT Command APK → latest run → Artifacts → ERT-Command-APK**.

Each build is signed with the same key, so a new APK installs over the old one.
The key is kept in GitHub Secrets (**Settings → Secrets and variables → Actions**: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`), never in the repo. Keep a backup of the secrets file: without it, updates can't install over the existing app.

# AstrovA Releases (OTA Auto-Update Channel)

Official public release distribution repository for the **AstrovA** Android app.

AstrovA automatically checks `https://api.github.com/repos/khalil4ever/astrova-releases/releases/latest` whenever the device has an internet connection. When a release has a semantic version tag newer than the installed app (for example `v1.0.1` > `1.0.0`) and an `.apk` asset attached, AstrovA prompts the user to download and install the update in-app.

## Publishing an Immediate Update

1. Increment `versionCode` and `versionName` in `app/build.gradle.kts` and build the APK.
2. Create a new GitHub Release on this repository with a tag matching `v<versionName>` (e.g., `v1.0.2`).
3. Attach the `.apk` file and click **Publish release**.

## Scheduling a Future Update

1. Create a **Draft** GitHub Release with your new version tag (e.g., `v1.0.2`) and attach the `.apk`.
2. Add a line anywhere in the release notes specifying the UTC publish timestamp:
   ```text
   SCHEDULE_AT: 2026-12-10T14:00:00Z
   ```
3. The included [`scheduled-release.yml`](.github/workflows/scheduled-release.yml) GitHub Actions workflow checks hourly and automatically publishes the draft release once the scheduled UTC time arrives (or trigger it anytime via **Actions → Scheduled AstrovA Release → Run workflow**).

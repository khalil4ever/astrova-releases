## AstrovA v1.0.5 (Build 6)

### What's New
- **Fixed In-App Chat APK & File Downloads:** Tapping any APK or file link in the chat—including authenticated links with session cookies, `blob:` URLs, `data:` URLs, and `target="_blank"` links—now streams and downloads cleanly.
- **Scoped Storage Downloads & Integrity Verification:** Saves directly to your device's **Downloads** folder (`MediaStore.Downloads` on Android 10–15) with `.apk` extension and `application/vnd.android.package-archive` MIME type, verifying completeness and valid APK headers before saving.
- **Live Progress, Open & Auto-Install Flow:** Displays a clean status banner when downloads start, finish (with exact file size and an **Open** button), or fail (with a **Retry** button). Automatically launches the Android installer for APKs and resumes installation right after you allow "Install unknown apps".

## AstrovA v1.0.3 (Build 4)

### Bug Fixes & Stability
- **Fixed Force Close After Loading Screen:** Guarded `AstrovaApplication.onCreate()` strictly to the main app process so GeckoView child processes (`:tab0`, `:gpu`, `:socket`, `:media`, `:utility`) never recursively boot a second `GeckoRuntime` or collide with DataStore.
- **Lazy GeckoView Initialization & TextureView Backend:** `GeckoRuntime` now initializes lazily in the main process once the intro finishes, and `GeckoView` uses `BACKEND_TEXTURE_VIEW` with `ActivityContextDelegate` for smooth Compose layering and Google Passkey/WebAuthn support.
- **Smaller, More Compatible APK (190 MB → 102 MB):** Enabled `jniLibs.useLegacyPackaging = true` (`android:extractNativeLibs="true"`) for clean native-library loading across all Android OEMs.
- **Zero Chrome Custom Tabs:** Full Antigravity Remote + Google Sign-In stay 100% inside AstrovA with persistent sessions and auto-closing in-app login popups.

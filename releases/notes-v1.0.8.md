## AstrovA v1.0.8 (Build 9)

### Critical Fix
- **Fixed `"Error: Permission denied to access object"` when opening projects or starting agent conversations:** Removed the GeckoView WebExtension `window.wrappedJSObject.history` (`pushState`/`replaceState`) monkey-patch introduced in v1.0.7, which caused SpiderMonkey's cross-compartment Xray wrapper to block SPA router transitions.
- **Native SPA Route Observation:** SPA route changes (`pushState`, `replaceState`, `popstate`) are now tracked cleanly via GeckoView's native `NavigationDelegate.onLocationChange` + read-only `popstate`/`hashchange` listeners with zero mutation of page JS objects.
- **Debug Diagnostics & Bypass Switch:** Added debug-build `AstrovaDiag` logging and a debug-only **Bypass All Injections (Debug)** switch in AstrovA Studio for fast issue isolation (hidden in release builds).
- **Everything Else Preserved:** Google AI Pro subscription gate, no-flash loading cover, branded welcome screen, persistent login, and one-tap APK downloads all remain intact.

## AstrovA v1.0.7 (Build 8)

### What's New
- **Google AI Pro Subscription Gate:** Completely covers the no-subscription Remote Control Instances screen with a dark glassmorphic AstrovA overlay between the status bar and bottom navigation bar, locking underlying page interaction natively and via DOM `inert` / `pointer-events: none`.
- **No-Flash Branded Loading Cover:** Displays a pulsing AstrovA Crown cover (1.5s max) while `/remote` runs text-based subscription detection (with `MutationObserver` and SPA `pushState`/`replaceState`/`popstate` hooks) so the old screen never flashes.
- **Upgrade & Recheck Flow:** Includes **Get Google AI Pro** (opens Google AI plans in the external browser) and **Check again** (reloads and re-runs detection cleanly).
- **Zero Sign-In Interference:** Never appears on Google Sign-In pages or the logged-out branded welcome screen; persistent login and bottom navigation remain unchanged.

## 2026-01-31 - Accessibility Verification for Invisible Attributes
**Learning:** Visual verification of invisible attributes like `aria-label` is difficult with standard screenshots. However, injecting CSS pseudo-elements (e.g., `button[aria-label]::after { content: attr(aria-label); ... }`) allows these attributes to be visualized in screenshots, providing a robust verification method for accessibility work.
**Action:** Use CSS injection in Playwright scripts to visualize `aria-label` and other invisible attributes when verifying accessibility improvements.

## 2026-01-31 - Memory vs. Reality in Localization
**Learning:** The memory trace suggested that the localization dictionary contained certain keys (`mute`, `unmute`), but the actual codebase (`wwwroot/js/app.js`) did not.
**Action:** Always verify the existence of keys or code structures using `grep` or `read_file` before relying on memory or assumptions, and update the codebase to match requirements if they are missing.

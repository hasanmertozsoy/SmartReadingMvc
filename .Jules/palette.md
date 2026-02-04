## 2025-02-04 - Visual Verification of ARIA Labels
**Learning:** To verify accessibility attributes like `aria-label` in a visual screenshot (which are normally invisible), inject CSS that uses a pseudo-element (`::after`) with `content: attr(aria-label)` to display the value directly on the component.
**Action:** Use this CSS injection technique in Playwright verification scripts when adding accessibility features to confirm they are correctly applied and localized.

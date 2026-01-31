## 2026-01-31 - [Accessibility] Icon-only buttons pattern
**Learning:** The application uses icon-only buttons extensively (Lucide icons) but consistently lacks `aria-label` attributes. The localization is handled via a `translate` function with a hardcoded dictionary in `app.js`.
**Action:** When adding or modifying icon-only buttons, always add a corresponding key to the `dictionary` object in `app.js` and use `aria-label={translate(lang, key)}` on the button element.

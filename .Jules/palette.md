## 2024-05-23 - Accessibility Verification in No-Build React
**Learning:** Verifying `aria-label` attributes in a no-build React environment (using Babel Standalone) requires a browser-based test harness because static analysis cannot reliably detect props spread onto dynamically imported components.
**Action:** Create a `verification.html` that replicates the `Index.cshtml` script stack (Babel, Tailwind, etc.) and use Playwright to assert accessibility attributes on the live DOM.

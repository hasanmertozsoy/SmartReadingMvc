## 2026-02-05 - Accessibility Verification in No-Build React
**Learning:** This repo uses a no-build React setup where verifying "invisible" attributes like `aria-label` requires injecting CSS in Playwright to make them visible for screenshots (`button[aria-label]::after { content: attr(aria-label); ... }`).
**Action:** Use this CSS injection technique for all future accessibility verification screenshots to confirm attributes are applied correctly without needing to inspect the DOM manually.

## 2024-05-23 - [Accessibility Gap: Icon-Only Buttons]
**Learning:** The application heavily relies on icon-only buttons for critical actions (Settings, Focus, Edit, etc.) without any `aria-label` attributes, making them inaccessible to screen readers.
**Action:** Always verify icon-only buttons during code review and enforce `aria-label` or `title` attributes using a linter or manual check.

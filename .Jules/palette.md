## 2026-01-30 - Standardizing Icon Button Accessibility
**Learning:** In icon-heavy interfaces like this reader, missing `aria-label`s create a significant barrier for screen reader users, who hear only "button" or "unlabeled button". Adding dynamic labels (e.g., toggling between "Mute" and "Unmute") is crucial for stateful buttons.
**Action:** When auditing React apps, always check `lucide-react` or similar icon usages inside buttons and ensure `aria-label` is present and localized.

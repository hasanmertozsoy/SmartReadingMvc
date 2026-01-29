## 2026-01-29 - Dynamic Aria Labels for Toggles
**Learning:** Toggle buttons (e.g., Mute/Unmute, Maximize/Minimize) require dynamic `aria-label` values that reflect the current state (e.g., `isMuted ? 'Unmute' : 'Mute'`) for accessibility. Static labels like "Toggle Mute" are insufficient for screen reader users to know the current state or the action that will be performed.
**Action:** When adding accessibility to toggle buttons, always use ternary operators in `aria-label` to provide precise action descriptions based on state.

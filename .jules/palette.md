## 2025-02-28 - Adding semantic states for visual toggles
**Learning:** Visual state toggles (`class:active`) were used for navigation links and filter buttons, but screen readers couldn't perceive these states.
**Action:** Paired `class:active` with `aria-pressed`, `aria-current="page"`, and grouped filters with `role="group"` to expose semantic state. Added `aria-expanded` to buttons that toggle panels.

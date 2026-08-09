## 2025-02-19 - Semantic State for Visual Toggles
**Learning:** Visual state classes like `class:active` are heavily used for nav links and filter chips in this app, but they don't automatically convey state to screen readers.
**Action:** Always pair `class:active` visual toggles with semantic attributes like `aria-current="page"` for navigation and `aria-pressed` within `role="group"` containers for filter buttons.

## 2024-05-15 - Pairing Visual State with Semantic ARIA
**Learning:** In Svelte frontends, visual state toggles (like `class:active`) on navigation links and filter groups often leave screen readers unaware of the current state or structure, creating an accessibility gap.
**Action:** Always explicitly pair `class:active` with corresponding semantic accessibility attributes: use `aria-current="page"` for active navigation links, and use `aria-pressed` on toggle buttons grouped within a `role="group"` container.

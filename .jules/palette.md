## 2024-07-30 - Pair visual states with ARIA attributes
**Learning:** Visual state toggles in Svelte components (e.g., `class:active`) must always be paired with corresponding semantic accessibility attributes (like `aria-pressed`, `aria-expanded`, `aria-current="page"` for nav links, and `role="group"` for containers) to ensure screen readers receive the same state information as visual users.
**Action:** Always add semantic ARIA attributes alongside visual state toggles.

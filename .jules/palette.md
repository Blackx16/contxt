## 2026-07-31 - Svelte State Toggles Need Semantic ARIA Counterparts
**Learning:** When using visual state toggles (e.g., `class:active`) in Svelte components, they do not inherently provide semantic state information to assistive technologies.
**Action:** Always explicitly pair visual state toggles with their corresponding semantic accessibility attributes (e.g., `aria-pressed`, `aria-expanded`, `aria-current="page"`, and `role="group"` for containers) to ensure screen readers receive the same state context as visual users.

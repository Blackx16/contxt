## 2024-07-28 - Add semantic ARIA states for visual active states
**Learning:** Svelte `class:active` visual toggles in components (like nav links, toggle buttons, and filters) were not paired with semantic ARIA attributes.
**Action:** Always add semantic ARIA states (`aria-current="page"`, `aria-expanded`, `aria-pressed`) to accompany visual `class:active` states.

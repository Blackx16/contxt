## 2024-08-03 - Pair visual state with ARIA attributes
**Learning:** In Svelte components, visual state toggles (e.g., class:active) must be explicitly paired with corresponding semantic accessibility attributes (like aria-pressed, aria-expanded, aria-current="page" for nav links, and role="group" for containers).
**Action:** Ensure screen readers receive the same state information as visual users by pairing aria attributes with class states.

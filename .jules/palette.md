## 2024-07-25 - ARIA attributes for visual state toggles
**Learning:** In Svelte frontend components, visual state toggles (e.g. `class:active`) need explicit pairing with corresponding semantic accessibility attributes (`aria-pressed`, `aria-current="page"`, `role="group"`) to ensure screen readers receive the same state information as visual users.
**Action:** Consistently pair `class:active` or similar state classes with appropriate ARIA attributes for all interactive elements like tabs and filters.

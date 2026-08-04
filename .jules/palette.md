## 2024-08-04 - Semantic State Toggles
**Learning:** Found a common a11y pattern where visual states (like `class:active`) on navigation links and filter buttons lacked corresponding semantic ARIA attributes, making them inaccessible to screen readers.
**Action:** Always ensure that interactive elements that use CSS classes to communicate state visually are paired with their semantic equivalents (`aria-current="page"` for nav links, `aria-pressed` for toggle buttons, `aria-expanded` for disclosure widgets, and `role="group"` for button containers).

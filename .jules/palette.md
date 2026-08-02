## 2024-05-24 - Semantic Accessibility for Visual Toggles
**Learning:** Found a pattern where visual state toggles (`class:active`) were used on filter chips and expand/collapse buttons without corresponding `aria-pressed`, `aria-expanded` attributes, and `role="group"` for their containers, preventing screen readers from understanding the state.
**Action:** Always explicitly pair visual state toggles (`class:active`, `class:on`) with semantic ARIA attributes (`aria-pressed`, `aria-expanded`, `role="group"`) to ensure the accessibility tree matches the visual state.

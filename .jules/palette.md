## 2024-05-20 - Adding semantic accessibility to visual toggles
**Learning:** Visual state toggles (`class:active`) on buttons and filters in Svelte components require corresponding semantic attributes like `aria-pressed`, `aria-expanded`, and container roles (`role="group"`) to ensure screen readers convey the same interactive state as the visual UI.
**Action:** Always pair `class:active` (or similar visual states) with the appropriate ARIA state attribute (`aria-expanded` for toggles, `aria-pressed` for filters) and use container grouping attributes when creating custom UI controls.

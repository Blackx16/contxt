## 2024-08-07 - Button aria-labels and focus visible
**Learning:** Found several buttons across the app without focus visible states, and some without aria-labels.
**Action:** Adding `focus-visible` styling to app.css and updating key icon-only buttons with `aria-label`.
## 2024-08-07 - Semantic state attributes with visual toggles
**Learning:** In Svelte, visual state toggles (like class:active) in UI components often lack their semantic pairings (like aria-pressed or aria-current).
**Action:** Always ensure that conditionally applied visual state classes are paired with their corresponding ARIA state attributes to provide equivalent information to screen readers.

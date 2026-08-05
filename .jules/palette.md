## 2024-05-15 - Pairing Visual State with Semantic Attributes
**Learning:** Visual state toggles (e.g. class:active) in Svelte components need corresponding semantic accessibility attributes (like aria-pressed, aria-expanded, aria-current="page") for screen readers. Grouped buttons should use role="group".
**Action:** Always add proper ARIA states and roles when applying visual highlighting for selected/active states.

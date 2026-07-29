## 2026-07-29 - Regex Substring Fast-Path
**Learning:** In python, doing a substring check (e.g. `kw in text.lower()`) before evaluating regex (e.g. `re.search(...)`) yields a substantial speedup when negative cases dominate.
**Action:** Always prepend a fast-path substring check before running regex searches in loops to bypass overhead for negative cases.

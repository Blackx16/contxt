## 2024-05-24 - Exact-word regex fast-path optimization
**Learning:** When looping to search for exact-word matches using regex in Python (e.g., evaluating keyword guardrails), the regex engine overhead for negative cases can be significant.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

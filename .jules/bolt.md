## 2024-05-18 - Fast-path substring check for exact-word regex
**Learning:** When looping to search for exact-word matches using regex in Python (e.g., evaluating keyword guardrails), the regex engine overhead can be significant for negative cases.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for non-matching cases.

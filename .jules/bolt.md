## 2024-05-23 - Fast-path substring check for negative regex performance

**Learning:** When looping to search for exact-word matches using regex in Python, evaluating negative cases (which is the majority) is computationally expensive due to regex engine overhead. A simple substring check is significantly faster.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

## 2025-02-20 - Fast-path substring check before regex search
**Learning:** When looping to search for exact-word matches using regex in Python, evaluating the regex directly incurs significant overhead for negative cases.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

## 2024-05-15 - Fast-path substring check before regex
**Learning:** In Python, when looping to search for exact-word matches using regex, the regex engine overhead can be significant for negative cases.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex overhead for negative cases.

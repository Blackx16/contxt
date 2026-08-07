## 2024-08-07 - Fast-path substring check before regex
**Learning:** Regex word boundary searches inside loops can be a performance bottleneck when most keywords are not present.
**Action:** When looping to search for exact-word matches using regex, prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

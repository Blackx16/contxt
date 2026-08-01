## 2024-05-18 - Fast-path substring check before regex
**Learning:** Regex engine overhead for negative cases is high, especially inside loops. Prepending a fast-path substring check bypassing regex significantly speeds up execution.
**Action:** When looping to search for exact-word matches using regex, always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search`.

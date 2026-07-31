## 2024-07-31 - Fast-path substring check before regex
**Learning:** In Python, calling `re.search` inside a loop for exact-word matches is expensive, especially for negative cases where the word is not in the text.
**Action:** When looping to search for exact-word matches using regex, always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

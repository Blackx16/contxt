## 2024-05-23 - Fast-path Substring Check for Regex
**Learning:** Regex word-boundary searches (`re.search(r"\b...\b")`) are computationally expensive in python, especially when looping over many keywords on long texts where most keywords won't be found.
**Action:** Always prepend a fast-path substring check (`if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

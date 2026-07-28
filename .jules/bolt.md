## 2024-05-24 - Fast-path Substring Check Before Regex
**Learning:** In the Crown-Jewels Gateway (`gateway/rules.py`), executing `re.search` for exact-word matches inside a loop is computationally expensive, especially for negative cases where the keyword doesn't exist at all.
**Action:** Always prepend a fast-path substring check (e.g., `if k in text_lower:`) before calling `re.search` to bypass regex engine overhead for negative cases.

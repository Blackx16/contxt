## 2024-05-24 - Fast-path Substring Checks for Regex
**Learning:** When looping to search for exact-word matches using regex in Python, checking for substring presence first (`if kw in text_lower`) bypasses regex engine overhead for negative cases.
**Action:** Always prepend a fast-path substring check before calling `re.search` for exact-word loops.

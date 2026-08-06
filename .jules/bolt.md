## 2024-05-24 - Fast-path Substring Checks for Regex Overhead
**Learning:** Using regex (`re.search`) for exact word matches in loops incurs significant overhead on negative cases.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead when the substring is absent.
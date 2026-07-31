## 2024-05-24 - Fast-path Substring Search Before Regex
**Learning:** When evaluating keyword guardrails with regex in Python loops, checking for an exact-word match using regex on every iteration is slow, especially for negative cases.
**Action:** Always prepend a fast-path substring check (`if kw in text_lower`) before calling `re.search` to quickly bypass regex engine overhead for negative cases.

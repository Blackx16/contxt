## 2024-06-25 - Fast-path Substring Check for Regex
**Learning:** When evaluating keyword guardrails with regex in a loop, running a full case-insensitive regex search on long text is slow, especially for negative cases.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower:`) before calling `re.search` to bypass regex engine overhead for negative cases.

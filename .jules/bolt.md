## 2024-05-20 - Fast-path Substring Checks for Regex

**Learning:** The codebase evaluates dynamic keyword guardrails using regex word-boundary searches. When processing long texts without the keyword, the regex engine incurs significant overhead evaluating every word.
**Action:** When looping to search for exact-word matches using regex in Python, always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

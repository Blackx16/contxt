## 2025-02-27 - Fast-path Substring Checks for Regex Guardrails
**Learning:** In this codebase, evaluating keyword guardrails loops over many keywords using regex word-boundary searches (`re.search`). This is a bottleneck when most keywords don't appear in the text.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

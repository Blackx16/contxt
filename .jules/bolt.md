## 2024-05-24 - Fast-path Substring Regex Optimization
**Learning:** In the Python backend, using `re.search` repeatedly for keyword matching in loops has significant overhead for negative matches.
**Action:** When evaluating exact-word keyword guardrails against large texts, always prepend a fast-path string inclusion check (`if k in text_lower:`) to bypass the regex engine for the majority of non-matching cases.

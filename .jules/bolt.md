## 2025-02-23 - Python Regex Loop Optimization Pattern
**Learning:** In the backend `gateway/rules.py`, looping through keywords and evaluating each against a large string using `re.search` is significantly bottlenecked by the regex engine for negative cases.
**Action:** When evaluating keyword guardrails or doing repeated exact-word matching in a loop, always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search`. This bypasses regex engine overhead for negative cases and yielded a ~97% performance improvement in microbenchmarks.

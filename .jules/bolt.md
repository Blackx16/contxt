## 2024-07-25 - Python Regex Fast-Path Optimization
**Learning:** Codebase performance pattern: When looping to search for exact-word matches using regex in Python (e.g., evaluating keyword guardrails), the regex engine overhead for negative cases is a bottleneck.
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex overhead for negative cases.

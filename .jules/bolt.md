## 2024-08-07 - Python Regex Guardrail Optimization
**Learning:** Looping to search for exact-word matches using regex in Python (e.g., evaluating keyword guardrails) is extremely slow when the keywords are absent (the common case).
**Action:** Always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

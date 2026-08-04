## 2024-05-18 - Regex Fast-Path Check
**Learning:** Python's `re.search` has significant overhead when called in a loop for negative cases.
**Action:** When evaluating exact-word matches using regex, prepend a fast-path substring check (`if kw in text_lower`) before calling the regex engine.

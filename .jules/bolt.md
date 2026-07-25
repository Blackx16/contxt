## 2024-05-30 - Regex Word Boundary Overhead
**Learning:** Checking for whole words case-insensitively using `re.search(r"\b" + re.escape(k) + r"\b", text, re.I)` incurs significant engine overhead for words that don't even exist in the text.
**Action:** When looping over negative text matches, always prepend a fast-path substring check (e.g., `k.lower() in text.lower()`) before invoking the regex engine.

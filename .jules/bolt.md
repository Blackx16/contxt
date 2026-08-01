## 2026-08-01 - Fast-path substring check before regex
**Learning:** The regex engine adds unnecessary overhead for negative matches when evaluating keyword guardrails in loops.
**Action:** Always prepend a fast-path substring check (`if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

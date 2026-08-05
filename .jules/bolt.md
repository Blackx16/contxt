## 2024-05-18 - [Regex fast-path optimization]
**Learning:** The keyword guardrail rules evaluator loops through many keywords and uses regex (`re.search`) for exact word boundary matches. For texts that don't contain the keyword at all, the regex engine overhead adds up significantly, especially when multiplied by the number of keywords and texts.
**Action:** When looping to search for exact-word matches using regex in Python, always prepend a fast-path substring check (e.g., `if kw in text_lower`) before calling `re.search` to bypass regex engine overhead for negative cases.

## 2024-05-15 - Fast-path substring check for Regex search
**Learning:** When looping to search for exact-word matches using regex in Python, calling re.search for every keyword introduces significant overhead, especially for negative cases where the keyword doesn't exist in the text.
**Action:** Always prepend a fast-path substring check (e.g., if k in text_lower) before calling re.search to bypass regex engine overhead for negative cases.

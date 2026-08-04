## 2024-08-04 - Regex engine overhead in keyword matching
**Learning:** Calling `re.search` repeatedly in a loop for keyword matching introduces significant overhead, especially for negative cases where the keyword is not present at all.
**Action:** When looping to search for exact-word matches using regex, always prepend a fast-path substring check (e.g., `if keyword in text_lower`) to bypass the regex engine overhead when the word is completely absent.

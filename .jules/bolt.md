## 2025-02-28 - Fast-path Substring Search
**Learning:** When evaluating negative hits for multiple regex patterns (e.g. guardrails looping over keywords), regex engine parsing and processing are extremely slow when finding no matches.
**Action:** When a deterministic regex needs to check for a full-word existence in text in a loop, first convert the string to lower case outside the loop, then do a quick string `in` check before launching the expensive `re.search` engine check.

## 2026-08-08 - Optimize regex loops with fast-path substring checks
**Learning:** In the gateway rules, looping over keywords and directly compiling/evaluating regex for each keyword on long strings is a major performance bottleneck. Adding a quick `if kw in text_lower:` check before regex evaluation drastically reduces the time spent on negative matches.
**Action:** When evaluating a list of keyword guardrails via exact-word regex, always prepend a fast-path substring check using the lowercase text to bypass regex engine overhead for negative cases.

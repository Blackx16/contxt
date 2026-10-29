## 2024-05-18 - Prevent DOM-based XSS in Extension Badge
**Vulnerability:** Unsanitized error messages injected via `.innerHTML` in the browser extension's content script.
**Learning:** Even internal API responses (like bridge errors) must be sanitized before being used in DOM manipulation, as upstream data might be compromised.
**Prevention:** Always use an HTML escaping function (like `esc()`) before inserting dynamic variables into `.innerHTML` templates.

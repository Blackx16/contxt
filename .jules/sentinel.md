## 2024-08-09 - Missing sanitization in DOM injection
**Vulnerability:** XSS vulnerability in extension/content.js. Unsanitized strings were being injected directly into the DOM using .innerHTML.
**Learning:** Even internal API responses or derived metrics can lead to DOM-based XSS if the upstream data is compromised. It's crucial to always sanitize dynamic variables before assigning them via .innerHTML.
**Prevention:** Use an HTML escaping function (like esc) to sanitize any dynamic input before it's passed into an HTML context.

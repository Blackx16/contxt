## 2024-05-24 - DOM-based XSS in Vanilla JS Extensions
**Vulnerability:** Unsanitized dynamic variables (like `meta.error` or API responses) were injected directly into the DOM using `.innerHTML` in the content script (`extension/content.js`).
**Learning:** Even internal API responses or derived metrics can lead to XSS if compromised upstream data is directly rendered without escaping in vanilla JS.
**Prevention:** Always use an HTML escaping function (e.g., `esc()`) to sanitize all dynamic variables before concatenating them into an `.innerHTML` string.

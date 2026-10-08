## 2024-05-30 - DOM-based XSS in Content Script
**Vulnerability:** The browser extension's content script (`extension/content.js`) injects unescaped error messages (`meta.error`) directly into the DOM using `innerHTML` within a Shadow DOM.
**Learning:** Even internal API responses or derived metrics must be sanitized when rendering via `.innerHTML` in vanilla JS, as compromised upstream data can lead to DOM-based XSS.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before using them in `.innerHTML` template literals.

## 2026-08-01 - DOM XSS in extension content script
**Vulnerability:** Unescaped error messages in the browser extension's content script (`extension/content.js`) when setting `innerHTML`.
**Learning:** External API responses or error strings can be manipulated to introduce malicious HTML, leading to DOM-based XSS when injected directly into the DOM via `.innerHTML`.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before using them in `.innerHTML` template literals.

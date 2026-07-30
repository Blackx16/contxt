## 2024-07-30 - DOM-based XSS via unescaped API responses
**Vulnerability:** DOM-based XSS in browser extension content script via `.innerHTML`.
**Learning:** Unsanitized internal API responses or derived metrics can lead to DOM-based XSS when inserted directly into the DOM using `.innerHTML`.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function before manipulating DOM elements via `.innerHTML`.

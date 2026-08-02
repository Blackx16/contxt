## 2024-08-02 - Fix DOM-based XSS in Extension Content Script
**Vulnerability:** Unescaped dynamic variables (like API errors) used in `.innerHTML` assignments in `extension/content.js`.
**Learning:** Even internal API responses or derived metrics can lead to DOM-based XSS if the upstream data is compromised and rendered directly into the DOM without sanitization.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function before interpolating them into `.innerHTML` templates.

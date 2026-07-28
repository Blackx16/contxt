## 2024-07-28 - DOM-based XSS via innerHTML in Content Script
**Vulnerability:** DOM-based XSS vulnerability found in `extension/content.js` where `meta.error`, `shared`, and `priv` were interpolated into an `.innerHTML` template without sanitization.
**Learning:** Internal API responses or derived metrics can lead to DOM-based XSS if compromised upstream data is not sanitized before DOM manipulation.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) when manipulating DOM elements via `.innerHTML` in vanilla JavaScript.

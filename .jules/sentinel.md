## 2024-05-24 - DOM-Based XSS via Unsanitized Internal API Errors
**Vulnerability:** Unescaped error messages (`meta.error`) from the internal API bridge were directly interpolated into `.innerHTML` in the browser extension content script.
**Learning:** Compromised or malicious upstream data in internal API responses can lead to DOM-based XSS when manipulating DOM elements via `.innerHTML` in vanilla JavaScript.
**Prevention:** Always sanitize dynamic variables, including internal API responses or derived metrics, using an HTML escaping function (like `esc`) before injecting them into the DOM.

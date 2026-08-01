## 2025-05-24 - DOM-based XSS in Extension Content Script
**Vulnerability:** Unescaped dynamic variables used in `innerHTML` injection within `extension/content.js`.
**Learning:** Using `.innerHTML` in vanilla JavaScript extensions requires strict sanitization. Compromised upstream data can lead to DOM-based XSS.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) when manipulating DOM elements via `.innerHTML`.

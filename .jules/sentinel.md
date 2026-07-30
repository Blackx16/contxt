## 2024-07-30 - DOM-based XSS in Extension Content Script
**Vulnerability:** Missing HTML sanitization on `.innerHTML` assignment using `meta.error` variable in `extension/content.js`.
**Learning:** Variables interpolated into `.innerHTML` template strings can lead to DOM-based XSS if the data (even from internal/local APIs) is compromised.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before inserting into DOM via `.innerHTML` in vanilla JavaScript.

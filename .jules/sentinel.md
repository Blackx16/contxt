## 2024-08-06 - DOM-based XSS in Extension Content Script
**Vulnerability:** The browser extension injected unsanitized dynamic variables (`meta.error`, `HOST.label`, `src`, etc.) directly into the DOM via `.innerHTML` in `content.js`.
**Learning:** Using `.innerHTML` to insert data sourced from an API or derived metrics creates a risk of Cross-Site Scripting (XSS) if the upstream data is compromised or malformed.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before interpolating them into HTML strings for `.innerHTML`.

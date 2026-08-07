## 2025-05-15 - Prevent DOM XSS in Content Script Badge
**Vulnerability:** DOM-based Cross-Site Scripting (XSS) in `extension/content.js` via unsanitized `meta.error` injection.
**Learning:** Upstream API responses/errors must always be sanitized before being injected into the DOM via `.innerHTML`, even if the error text is truncated, as a compromised upstream API could lead to XSS on host pages.
**Prevention:** Always use an HTML escaping function (like `esc`) when using `.innerHTML` with dynamic variables in vanilla JavaScript.

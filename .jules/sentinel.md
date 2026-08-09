## 2025-05-15 - Prevent DOM XSS in Content Script
**Vulnerability:** Unsanitized dynamic variables (e.g., error messages) injected directly into DOM via innerHTML in extension/content.js.
**Learning:** Compromised upstream data or API responses can lead to DOM-based XSS when not sanitized before rendering in vanilla JS extensions.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function before injecting them into innerHTML.

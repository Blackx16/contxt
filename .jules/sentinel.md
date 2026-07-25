## 2026-07-25 - Prevent DOM-based XSS in Extension Content Script
**Vulnerability:** DOM-based XSS via unsanitized variables injected into .innerHTML in extension/content.js.
**Learning:** Dynamic variables from upstream (like API errors or derived metrics) can contain malicious payloads and cause XSS when injected directly into the DOM using .innerHTML.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function before injecting them into the DOM via .innerHTML.

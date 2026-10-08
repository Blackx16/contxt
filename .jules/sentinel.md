## 2025-02-14 - Prevent DOM-based XSS in Extension Badge
**Vulnerability:** Unsanitized internal API response (`meta.error`) and derived metrics were directly injected into `root.innerHTML` in the browser extension's content script.
**Learning:** Even if data originates from a local background worker or derived metrics, if it's injected into the DOM via `.innerHTML` without sanitization, it poses an XSS risk. Compromised upstream data can be exploited.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) when manipulating DOM elements via `.innerHTML` in vanilla JavaScript.

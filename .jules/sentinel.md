## 2024-08-02 - Fix XSS in browser extension badge
**Vulnerability:** DOM-based XSS when assigning dynamic properties to `innerHTML` in the browser extension content script.
**Learning:** Even internal API responses or derived metrics must be sanitized in browser extension content scripts to prevent DOM-based XSS from compromised upstream data.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function before injecting them via `.innerHTML`.

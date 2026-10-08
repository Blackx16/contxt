## 2024-08-08 - DOM-based XSS in Error Banner
**Vulnerability:** DOM-based XSS vulnerability when injecting error messages in `extension/content.js`.
**Learning:** Upstream API responses can be compromised or spoofed, leading to DOM-based XSS when error messages are injected dynamically using `.innerHTML`.
**Prevention:** Always sanitize dynamic variables, including internal API responses or derived metrics, using an HTML escaping function (like `esc`) before injecting into the DOM via `.innerHTML`.

## 2024-05-24 - DOM-based XSS in Extension Content Script
**Vulnerability:** Unsanitized dynamic variables (`meta.error`, `HOST.label`) were injected into the DOM using `.innerHTML` in `extension/content.js`.
**Learning:** Even internal API responses or derived metrics can lead to DOM-based XSS if upstream data is compromised or unexpected.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before interpolating them into `.innerHTML` strings.

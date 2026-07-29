## 2024-07-29 - DOM XSS in Content Script Badge
**Vulnerability:** Unsanitized variables (`meta.error`, `HOST.label`) were directly interpolated into `.innerHTML` in the browser extension's content script (`extension/content.js`), potentially allowing DOM-based Cross-Site Scripting (XSS) if upstream data (like the bridge response) is compromised.
**Learning:** Even internal API responses or derived metrics must be treated as untrusted when constructing DOM nodes, as they bridge trust boundaries.
**Prevention:** Always use an HTML escaping function (like `esc`) when manipulating DOM elements via `.innerHTML` in vanilla JavaScript, or use safer alternatives like `.textContent` where appropriate.

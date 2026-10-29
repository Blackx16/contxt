## 2024-07-29 - DOM-based XSS in Browser Extension Badge
**Vulnerability:** The extension badge inserted upstream data (like error messages and host labels) directly into the DOM via `innerHTML` without HTML escaping in `renderBadge`.
**Learning:** Even internal API responses or derived metrics can lead to DOM-based XSS if the upstream data is compromised or contains unescaped malicious payloads.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) when manipulating DOM elements via `.innerHTML` in vanilla JavaScript.
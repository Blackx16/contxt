## 2024-05-24 - DOM-based XSS in Extension Content Script
**Vulnerability:** Unsanitized dynamic variables injected directly into the DOM via `.innerHTML` in `extension/content.js`.
**Learning:** Even internal API responses or derived metrics can lead to DOM-based XSS if compromised upstream data is not properly escaped before being rendered.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before manipulating DOM elements via `.innerHTML` in vanilla JavaScript.

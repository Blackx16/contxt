## 2023-10-26 - Prevent DOM-based XSS in Content Script
**Vulnerability:** Dynamic variables like `meta.error` were being injected into the DOM via `.innerHTML` without HTML escaping in `extension/content.js`.
**Learning:** Even internal API responses or error messages must be sanitized because compromised upstream data or unexpected inputs can lead to Cross-Site Scripting (XSS).
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before passing them to `.innerHTML`, or use `.textContent` instead.

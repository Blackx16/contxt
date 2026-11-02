## 2026-08-07 - DOM-based XSS via unsanitized error message in extension content script
**Vulnerability:** The `extension/content.js` file injects a badge into the host page's DOM via `.innerHTML`. When displaying an error state, it interpolates `meta.error` without any HTML escaping: `<div class="err">Couldn't reach Contxt (${clip(meta.error, 60)}).</div>`.
**Learning:** Even internal API responses or derived metrics must be sanitized before being injected into the DOM using `.innerHTML`, as compromised upstream data or unexpected input can lead to DOM-based Cross-Site Scripting (XSS).
**Prevention:** Always use an HTML escaping function (like the `esc` function found in `popup.js`) to sanitize dynamic variables before inserting them into HTML templates rendered with `.innerHTML`.

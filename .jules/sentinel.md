## 2024-05-24 - DOM-based XSS via innerHTML
**Vulnerability:** DOM-based XSS in browser extension via unsanitized variables (`meta.error`, `HOST.label`, `src`) being injected into `innerHTML`.
**Learning:** Upstream API responses or extension errors can contain malicious or unescaped characters, leading to XSS when directly inserted into the DOM via `innerHTML`.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before interpolating them into `innerHTML` in vanilla JavaScript.

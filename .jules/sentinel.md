## 2025-02-14 - XSS in Browser Extension via `clip` escaping

**Vulnerability:** XSS vulnerability in `extension/content.js`. The `clip()` function doesn't escape HTML. When it injects untrusted strings (like `meta.error`, `HOST.label`, `src`) into `root.innerHTML` via template literal interpolation, it's vulnerable to DOM-based XSS if the data (like `meta.error`) contains unescaped HTML characters.

**Learning:** `innerHTML` used with dynamic variables requires escaping for safe DOM manipulation, especially for error messages or data that originates outside the direct control of the extension.

**Prevention:** Introduce and use an HTML escaping function `esc()` (e.g. replacing `&`, `<`, `>`, `"`, `'`) for all dynamic values concatenated into `innerHTML`.

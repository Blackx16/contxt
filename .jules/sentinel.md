## 2025-02-13 - Prevent DOM XSS in Content Scripts
**Vulnerability:** Extension content scripts (e.g., `extension/content.js`) constructed DOM fragments using `.innerHTML` with unsanitized dynamic variables (`meta.error`, `shared`, `priv`, `HOST.label`, `src`), creating potential vectors for DOM-based XSS attacks even if data originates from internal APIs.
**Learning:** Browser extension content scripts must treat all interpolated data—even internal metrics or API responses—as untrusted when manipulating `.innerHTML`. Compromised upstream data can be injected as malicious payload.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (e.g., `esc()`) before interpolating them into `.innerHTML` assignments in vanilla JavaScript extension files.

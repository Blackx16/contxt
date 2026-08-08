## 2024-05-14 - Unescaped HTML in Content Script UI
**Vulnerability:** XSS vulnerability in extension/content.js via unescaped `meta.error` inside `.innerHTML`.
**Learning:** When generating UI components via template strings and `.innerHTML` in vanilla JS content scripts, dynamic data from messages must be explicitly escaped. A compromised bridge or spoofed message could inject arbitrary HTML/JS into the host AI page context.
**Prevention:** Always use an HTML escaping function (like `esc`) on all dynamic data interpolated into `.innerHTML` strings, even error messages.

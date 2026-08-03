## 2025-02-14 - DOM-Based XSS via unescaped string interpolation
**Vulnerability:** Found unescaped interpolation of `meta.error` and `HOST.label` inside `extension/content.js` when constructing `root.innerHTML = \`...\``.
**Learning:** Data fetched from local bridges or extensions can still introduce XSS vectors into the content scripts that manipulate the DOM directly.
**Prevention:** Always define and use an HTML escaping function `esc(str)` before interpolating dynamically derived or remote strings into `innerHTML`.

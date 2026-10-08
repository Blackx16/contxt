## 2024-08-09 - [Prevent DOM XSS in Content Script]
**Vulnerability:** XSS vulnerability in `extension/content.js` due to unescaped string interpolation of `meta.error` inside `.innerHTML` assignment.
**Learning:** Even though the injected UI resides in a Shadow DOM, untrusted string variables interpolated into an `innerHTML` template literal can still execute malicious payloads if they contain script tags. The `esc` function was present in `popup.js` but missing from `content.js`.
**Prevention:** Always sanitize dynamic variables using an HTML escaping function (like `esc`) before interpolating them into strings that will be rendered as HTML via `.innerHTML`, even within a Shadow DOM.

## 2024-07-31 - Fix DOM-based XSS in Browser Extension Badge
**Vulnerability:** DOM-based XSS via unsanitized error messages (`meta.error`) and dynamic labels (`HOST.label`) injected into `innerHTML`.
**Learning:** Even internal API responses or structured data can be vectors for XSS if compromised upstream data is directly inserted into the DOM.
**Prevention:** Always use an HTML escaping function (like `esc`) when using template literals with `.innerHTML` in vanilla JavaScript, regardless of the data's apparent origin.

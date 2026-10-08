## 2024-05-30 - Fix DOM XSS in Content Script Badge Rendering
**Vulnerability:** DOM-based XSS via unsanitized variables injected into `innerHTML` inside the browser extension content script.
**Learning:** Even internal API responses or configuration constants should not be trusted implicitly, as compromised upstream data can lead to arbitrary JavaScript execution in the context of the host page.
**Prevention:** Always sanitize dynamic text before injecting it into DOM using `innerHTML`, by using an escaping function.

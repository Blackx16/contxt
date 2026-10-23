## 2025-02-14 - Fix XSS in browser extension error badge
**Vulnerability:** The browser extension injected error messages directly into a Shadow DOM element via `.innerHTML` without escaping, creating a potential DOM-based XSS vulnerability if upstream error data was compromised.
**Learning:** Even internal API responses or derived metrics must be treated as untrusted input when updating the DOM, as a compromised backend could leverage error responses to execute scripts in the extension context.
**Prevention:** Always use an HTML escaping function (like `esc`) when interpolating dynamic variables into template literals that will be assigned to `.innerHTML`.

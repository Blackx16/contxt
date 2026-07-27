## 2024-05-18 - DOM-based XSS in Extension Badge
**Vulnerability:** Unsanitized dynamic data (`meta.error`, `HOST.label`) injected directly into Shadow DOM using `innerHTML` in `extension/content.js`.
**Learning:** Even internal API responses or derived metrics can be a vector for XSS if compromised upstream data is not escaped before DOM insertion.
**Prevention:** Always use a fast HTML escaping utility (like `esc`) when building HTML strings manually for `innerHTML`, even for supposedly "safe" internal data.

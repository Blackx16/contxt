## 2024-08-01 - DOM-based XSS via innerHTML in Extension
**Vulnerability:** Unsanitized internal API error responses (`meta.error`) were directly injected into the DOM via `.innerHTML` in `extension/content.js`.
**Learning:** Even internal or derived metrics (like error messages from the background service) can carry malicious payloads if the upstream source is compromised.
**Prevention:** Always define and use an HTML escaping function (like `esc`) when passing dynamic variables to `.innerHTML` in vanilla JavaScript.

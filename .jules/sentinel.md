## 2024-07-26 - DOM-based XSS in Extension Content Script
**Vulnerability:** The browser extension's content script injected dynamic variables (`meta.error`, `priv`, etc.) directly into a Shadow DOM element via `.innerHTML` without sanitization.
**Learning:** Internal API responses or metrics fetched via the background script can be manipulated if the upstream API or local network is compromised. Injecting these into `.innerHTML` on host AI surfaces (like Claude or ChatGPT) creates a DOM-based XSS risk.
**Prevention:** Always use an HTML escaping function (like `esc`) when interpolating variables into an HTML string assigned to `.innerHTML`, even if the data originates from seemingly safe internal processes.

## 2024-05-18 - DOM XSS in Content Script Badges
**Vulnerability:** DOM-based Cross-Site Scripting (XSS) in `extension/content.js` where unescaped error messages and external data were injected into the page using `innerHTML`.
**Learning:** Extension content scripts run in the context of host pages. Injecting unescaped data from APIs (even our own) via `innerHTML` can execute arbitrary code on sensitive domains.
**Prevention:** Always use an HTML escaping function (like `esc()`) or prefer `textContent`/`innerText` when dealing with dynamic text data, even if it comes from an internal API.

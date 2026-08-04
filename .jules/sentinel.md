## 2024-08-04 - DOM XSS via API Response in Content Script
**Vulnerability:** Unescaped error messages and derived API metrics were injected directly into `.innerHTML` in the content script.
**Learning:** Even derived metrics (like counts) or error strings from local/API responses can be manipulated if the upstream API is compromised.
**Prevention:** Always use an HTML escape function (`esc`) before injecting dynamic values into `.innerHTML`, even for internal API responses.

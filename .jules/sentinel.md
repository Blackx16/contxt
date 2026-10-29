## 2025-02-12 - Prevent Malicious Extension Access to Bridge
**Vulnerability:** The HTTP bridge used a permissive CORS origin check (`parsed.scheme in ("chrome-extension", "moz-extension")`), allowing ANY browser extension to interact with the local context cards API.
**Learning:** Pattern-matching on extension URI schemes is insufficient for security. Any installed malicious extension could spoof requests to the bridge and exfiltrate shared context cards.
**Prevention:** Always use explicit whitelisting of trusted extension IDs (via environment variables or config) when handling CORS for browser extensions.

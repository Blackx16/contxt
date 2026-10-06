# Contributing to Contxt

Thank you for your interest in contributing to **Contxt**! We welcome contributions to our on-device classifier, MCP server, web application, and browser extension.

## Code of Conduct

This project is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Getting Started

1. **Fork the repository** on GitHub.
2. **Clone your fork**:
   ```bash
   git clone https://github.com/<your-username>/contxt.git
   cd contxt
   ```
3. **Create a branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Workflow

### Extension (`extension/`)
- Chrome MV3 extension with Svelte popup and offscreen WebGPU runtime.
- Load unpacked in Chrome via `chrome://extensions` (Developer Mode → Load unpacked → select `./extension`).

### Web App (`web/`)
- SvelteKit 2 + Svelte 5 static application:
  ```bash
  cd web
  npm install
  npm run dev
  ```

### Server & MCP (`server/`)
- Local HTTP bridge and MCP server:
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  pip install -r requirements.txt  # or install server dependencies
  python3 server/http_bridge.py
  ```
- Run tests:
  ```bash
  pytest tests/
  ```

## Submitting Pull Requests

1. Ensure existing tests pass:
   ```bash
   python3 server/verify_cha26.py
   python3 server/verify_cha22.py
   ```
2. Follow clean code and formatting standards.
3. Keep PRs focused on a single change.
4. Fill out the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md).

## Reporting Bugs & Suggesting Features

Please use GitHub Issues to report bugs or request features using our issue templates:
- [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md)
- [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md)

## License

By contributing to Contxt, you agree that your contributions will be licensed under the [GNU Affero General Public License v3.0](LICENSE).

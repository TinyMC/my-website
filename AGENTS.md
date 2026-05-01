# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML prototype for "Kuston 供速通" — a cross-border supply chain logistics financial management platform. There is no build system, no package manager, and no backend.

### Running the application

Serve the HTML files with any static HTTP server:

```bash
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/index.html` in a browser. All 7 HTML files are self-contained (inline CSS/JS, hardcoded mock data) and require no compilation or bundling.

### Key files

- `index.html` — latest/main version of the prototype
- `index0422_pm01.html` through `index0414.html` — earlier design iterations (newest to oldest)

### Testing / Lint / Build

- **No automated tests, linters, or build steps exist** in this codebase.
- Validation is done visually in the browser — verify that the UI renders correctly and interactive elements (search, reset, audit modals, import dialogs, pagination) function as expected.
- Since all files are vanilla HTML/CSS/JS with no dependencies, there is nothing to install or build.

### Notes for future agents

- The pages use Chinese fonts (Microsoft YaHei, PingFang SC) — these render fine in Chrome on the VM even without explicit installation.
- All JavaScript is inline within each HTML file; there are no external `.js` or `.css` files.
- Mock data is hardcoded in `<script>` tags — editing data requires modifying the HTML files directly.

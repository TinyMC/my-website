# AGENTS.md

## Cursor Cloud specific instructions

This is a zero-dependency static HTML prototype project (Kuston 供速通 — supply chain logistics finance platform). There is no build step, no package manager, no linting, and no automated tests.

### Running the application

Serve the HTML files with any static HTTP server:

```bash
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/index.html` in a browser.

### Project structure

- `index.html` — latest/main version of the UI prototype
- `index0422_pm01.html` — most feature-complete iteration (April 22)
- `index0416_pm01.html`, `index0415_pm02.html`, `index0414_pm03.html`, `index0414_pm02.html`, `index0414.html` — earlier iterations

All files are self-contained (inline CSS and JS, no external dependencies). They can also be opened directly via `file://` protocol.

### Notes for development

- No linting or formatting tools are configured.
- No automated tests exist.
- Changes to one HTML file do not affect others — they are independent iterations of the same page.
- The UI is in Chinese (Simplified) and uses "Microsoft YaHei" / "PingFang SC" fonts.

# AGENTS.md

## Cursor Cloud specific instructions

This repository contains static HTML UI prototypes for **Kuston 供速通** — a Chinese supply chain logistics financial management platform. The files are self-contained HTML pages with inline CSS and JavaScript; there are no external dependencies, build steps, or backend services.

### Running the application

Serve the files with any static HTTP server:

```bash
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/index0422_pm01.html` (the latest iteration) in a browser.

### Key facts

- **No package manager, no dependencies, no build system.** The HTML files are standalone.
- **No backend or database.** All data is hardcoded as JavaScript arrays inside each HTML file.
- **No tests or linting configured.** Validation is purely visual/manual in the browser.
- The files are iterative versions of the same "Other Head/Tail Route Fee Import" module; `index0422_pm01.html` is the most recent.
- The UI is entirely in Chinese (Simplified). Font loading depends on the system having "Microsoft YaHei" or "PingFang SC"; otherwise a fallback sans-serif is used.

# AGENTS.md

## Cursor Cloud specific instructions

This repository is a minimal single-file JavaScript demo (`pic.html`) that demonstrates cross-origin image downloading via Canvas API. There is no build system, no package manager, no tests, and no linting configuration.

### Running the application

Serve the repo root with any static HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/pic.html` in Chrome.

### Notes

- The page loads jQuery from a CDN (`https://wechat.muji.com.cn/static/jquery.min.js`) and an image from `http://pic.c-ctrip.com`. Both require network access.
- There are no automated tests, no linter, and no build step.
- The HTML references `xmlns:th="http://www.thymeleaf.org"` but does not use Thymeleaf; this is a leftover and can be ignored.

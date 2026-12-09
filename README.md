# Dawood — Portfolio

A responsive, static portfolio built with HTML, CSS and JavaScript. No build step or backend is required.

## Local review

The DDEV project serves the repository root at https://portfolio.ddev.site/.

```bash
ddev start
```

Alternatively, serve this folder using a local static server.

## Content and files

- `index.html`: portfolio content, project contributions, experience and contact links.
- `styles.css`: responsive layout, colours and typography.
- `script.js`: footer year.
- `dist/`: matching static files for hosts that use an output directory. Keep these in sync after edits.

Project contributions and recent experience are based on the supplied 2026 CV. The CV itself and phone number are not included in the website.

## Publish with GitHub Pages

Only publish after local review. For branch-based Pages, select the intended branch and `/ (root)` in **Settings → Pages**. Styles and scripts use relative paths so the site works under `/Portfolio/`.

Google Fonts is used for typography, with local sans-serif fallbacks. Contact buttons open the visitor’s email application; there is no contact-form service.

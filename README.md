# missing-bracket-checker
Zero-backend browser checker and plain-English guide for catching unfilled brackets, merge tags, and placeholders before publishing.

## What It Includes
- **Checker Tab:** Scans pasted copy, Markdown, or HTML for square brackets (`[TBD]`), curly-brace merge tags (`{{first_name}}`), draft markers (`TODO`, `FIXME`, `Lorem ipsum`), and empty `href`/`src` attributes.
- **Inline Highlighting:** Displays flagged items in context so editors can verify whether a match is an actual placeholder or intentional syntax.
- **Plain-English Guide Tab:** Explains common template traps with before/after examples and a five-step pre-publish checklist for non-technical writers.

## Quick Start (Local)
1. Download or clone `index.html`.
2. Open `index.html` in any modern browser (Chrome, Edge, Safari, Firefox). No build step or server required.

## Deploy on GitHub Pages
1. Push `index.html` to the `main` branch of a public repository.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Wait for the deployment check to pass, then open your Pages URL.

## Privacy & Limitations
- All scanning runs locally in the browser; pasted drafts are not uploaded to a server.
- Static GitHub Pages hosting cannot directly fetch arbitrary external URLs due to browser cross-origin restrictions, so users should paste draft text or page source directly.

## Roadmap Ideas
- Custom regex/rule presets for email platforms and CMS exports
- Exportable audit summary (copyable report or JSON)
- Optional CLI / GitHub Action check for Markdown and HTML files in pull requests

## Credit
Copyright © 2026 KMCreative Brand.


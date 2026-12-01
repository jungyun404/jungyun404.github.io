# jungyun404.github.io

Personal homepage of Yunji Jung, deployed with GitHub Pages at **https://jungyun404.github.io**.

Written from scratch in plain HTML and CSS (no template, no build step).

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole homepage: About, Education, Projects, Experience, Contact |
| `style.css` | Styles, including dark mode and mobile layout |
| `404.html` | Page shown for unknown URLs |
| `favicon.svg` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll |

## Run locally

No installation is needed. Either open `index.html` in a browser, or start a local server
so that absolute paths (used in `404.html`) work:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Edit

- Text content lives in `index.html`; each section is a `<section id="...">` block.
- Colors are CSS variables at the top of `style.css` (`--accent`, etc.).

## Deploy

Pushing to `main` triggers the **pages build and deployment** workflow
(Settings → Pages → Source: *Deploy from a branch*, `main` / `root`).
Check the Actions tab for a green check.

## Contributing

Issues and pull requests that improve how the site works or looks are welcome.
Please open an issue (not a PR) for changes to personal content.

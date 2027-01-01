# Laplacian AI Solutions — website

Static site built with [Zola](https://www.getzola.org) (a single Rust binary). Output is plain HTML with inlined CSS and no JavaScript.

- Preview locally: `zola serve` → http://127.0.0.1:1111
- Build: `zola build` (writes `public/`)
- Deploy: push to `main`; `.github/workflows/deploy.yml` builds and publishes to GitHub Pages.

Content lives in `content/services/*.md` (one file per service; front matter drives the cards and detail pages). Styles are in `static/style.css`, icons in `[extra.icons]` in `config.toml`.

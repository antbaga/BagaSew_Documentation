# BagaSew documentation

User documentation for BagaSew, a Blender add-on to draw, sew and simulate sewing patterns. MkDocs + Read the Docs theme, published with GitHub Pages.

Site: https://antbaga.github.io/BagaSew_Documentation/

## Edit locally

Edit the Markdown files in `docs/`. Navigation is in `mkdocs.yml`.

```powershell
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Open http://127.0.0.1:8000. Changes reload automatically.

## Publish

Push to `main`. GitHub Actions builds the site and publishes it to the `gh-pages` branch. In the repository's **Settings > Pages**, the source is **Deploy from a branch**, branch **gh-pages**, folder **/ (root)**.

Do not edit generated files in `site/` or on `gh-pages`.

## Content

Document what the add-on does, checked against its code (repository antbaga/BagaSew), not proposed features. GIFs: see `GIF-SOURCES.md`.

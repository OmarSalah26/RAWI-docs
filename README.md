# Rawi documentation (راوي)

Source for the documentation site of [Rawi](https://github.com/OmarSalah26/RAWI), the local
runtime for Arabic speech models. Built with [MkDocs](https://www.mkdocs.org/) and
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

**Live site:** https://omarsalah26.github.io/RAWI-docs/

```bash
pip install -r requirements.txt
mkdocs serve            # live preview at http://127.0.0.1:8000
mkdocs build --strict   # static HTML in site/
```

- Pages live in `docs/`; the navigation is the `nav:` list in `mkdocs.yml`.
- Arabic pages are under `docs/ar/` and wrap their content in
  `<div dir="rtl" markdown>` so they render right to left.
- Facts about models come from Rawi's `src/rawi/registry/models.yaml`; commands come from
  `src/rawi/cli.py`. When either changes in Rawi, update the matching page here.
- `docs/hub.md` (the model hub) is generated. Don't edit it by hand: CI regenerates it from
  Rawi's registry on every build and once a day. To regenerate it locally from a Rawi checkout:

  ```bash
  uv run --project ../RAWI python ../RAWI/hub/build.py --out /tmp/rawi-hub --docs-page docs/hub.md
  ```

Pushes to `main` deploy to GitHub Pages through `.github/workflows/pages.yml`.

The history of this repository up to its move was carried over from `website/` in the Rawi
repository.

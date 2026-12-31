# jacobrhall.github.io

Source for <https://jacobrhall.github.io>. GitHub Pages builds and publishes the
site automatically whenever the `master` branch is pushed.

## Where things are

| To change…                         | Edit…                    |
| ---------------------------------- | ------------------------ |
| Papers, abstracts, section order   | `_data/research.yml`     |
| Bio text and the top image         | `index.html`             |
| CV / Email / social links          | `_config.yml` (`links:`) |
| Colours, fonts, spacing            | `assets/css/site.css`    |
| Page `<head>` (analytics, metadata) | `_layouts/default.html`  |
| CV and paper PDFs                  | `assets/documents/`      |

`plutarch/` is a separate, self-contained set of pages. `_pages/` holds small
redirects so the old `/research/`, `/teaching/`, `/asrg/` and `/links/`
addresses still lead to the home page.

## Previewing locally

```bash
LANG=en_US.UTF-8 bundle exec jekyll serve --livereload --port 4000
```

Then open <http://localhost:4000>. Restart the command after editing
`_config.yml`.

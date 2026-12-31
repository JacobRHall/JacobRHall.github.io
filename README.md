# jacobrhall.github.io

Source for <https://jacobrhall.github.io>. GitHub Pages rebuilds and publishes
the site automatically, a minute or two after the `master` branch is pushed.

## What to edit

| To change…                          | Edit…                 |
| ----------------------------------- | --------------------- |
| The bio                             | `index.md`            |
| The links under the bio (CV, Email…) | `_data/links.yml`     |
| Papers, abstracts, section order    | `_data/research.yml`  |
| The painting at the top             | `_data/painting.yml`  |
| The CV and paper PDFs               | `assets/documents/`   |

Each of those files starts with a short note explaining its format.

## Common jobs

**Update the CV.** Replace `assets/documents/Hall_CV.pdf` with the new file,
keeping the same name. Nothing else needs to change, and links to the CV from
other websites keep working.

**Add or update a paper's PDF.** Put the PDF in `assets/documents/`. In
`_data/research.yml`, point the paper's `url:` (or one of its `links:`) at
`/assets/documents/Your_File.pdf`. To update a PDF that is already linked,
replace the file and keep its name.

**Add a paper.** In `_data/research.yml`, copy an existing entry, paste it where
it should appear, and change the text. Keep the indentation lined up with the
entries around it.

**Add or change a link under the bio.** Edit `_data/links.yml`.

**Swap the painting.** Put the new picture in `assets/images/` and update
`_data/painting.yml`.

## Everything else

You should rarely need these.

| File or folder          | What it is                                                          |
| ----------------------- | ------------------------------------------------------------------- |
| `_layouts/home.html`    | How the home page is assembled from the files above                 |
| `_layouts/default.html` | The page `<head>`: fonts, analytics, metadata for search and sharing |
| `assets/css/site.css`   | Colours, fonts and spacing                                          |
| `_config.yml`           | Site title, description, analytics ID                               |
| `_pages/`               | Redirects so the old `/research/`, `/teaching/`, `/asrg/` and `/links/` addresses still lead to the home page |
| `404.html`              | The "Page not found" page                                           |
| `favicon.*`, `apple-touch-icon.png` | The "JRH" icon shown in browser tabs                    |
| `google17efa59f93690e0f.html` | Proves ownership of the site to Google Search Console; leave it |
| `plutarch/`             | A separate, self-contained set of pages at `/plutarch/`             |
| `Gemfile`               | Lists the software used for the local preview                       |

## Previewing locally

```bash
LANG=en_US.UTF-8 bundle exec jekyll serve --livereload --port 4000
```

Then open <http://localhost:4000>. Edits show up when the page reloads, except
edits to `_config.yml`, which need the command stopped and started again.

## Publishing

Commit the changes and push the `master` branch (for example with GitHub
Desktop). Work on another branch if you want to try things without publishing.

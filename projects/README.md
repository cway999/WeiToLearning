# WeiToLearning Projects — 16 notebooks / 7 learning tracks

This directory **replaces the old 12-project directory**. It contains one `index.qmd`, sixteen dedicated `project.qmd` pages, and the matching Jupyter notebooks with all saved plots and execution outputs.

## Install in the existing WeiToLearning repository

1. Back up the old `projects/` directory **outside the repository** (e.g. your Desktop). Do **not** merge the new folder into the old one; merging leaves obsolete 12-project pages and may create duplicate URLs.
2. Remove the old `projects/` directory from the repository, then copy this new `projects/` folder into the same location.
3. Keep the existing root `_quarto.yml`, `styles.css`, `typography.css`, and `site-layout.css` without changes. The new pages keep the `page-layout: custom` structure from your current Projects site.
4. Run `quarto render` and then `quarto preview` from the repository root. **Quarto renders `.ipynb` by default as well as `.qmd`**; if you want to render only the website pages, use the optional `project.render` configuration described below.
5. Browse `http://localhost:<port>/projects/`: select one of the seven categories on the left, click a title, view code and plots on the project subpage, and use the left navigation to switch categories.
6. If your GitHub Pages source is `main` / `docs`, commit both new `projects/` sources and rendered `docs/projects/` outputs. Delete obsolete pages in `docs/projects/` if old HTML was not removed by Quarto.

## Updating a notebook

After rerunning and saving the `.ipynb` in VS Code or Jupyter:

```bash
python -m pip install -r projects/tools/requirements-build.txt
python projects/tools/rebuild_projects_pages.py
quarto render
```

The generator exports already saved Markdown, Python code, outputs and charts. **It does not re-execute the training cells.**

## Optional: prevent Quarto from separately rendering all 16 `.ipynb`

Quarto renders valid `.qmd` and `.ipynb` by default. The website's intended reader pages are `projects/index.qmd` and `projects/*/project.qmd`. In your existing root `_quarto.yml`, inside the existing `project:` section, you can add a `render:` list tailored to your own files, for example:

```yaml
project:
  type: website
  output-dir: docs
  render:
    - "**/*.qmd"
    - "!projects/**/*.ipynb"
```

**Important:** Only use this pattern if all other site pages to be rendered are `.qmd`; retain or add additional explicit patterns for any `.md`, `.Rmd` or `.ipynb` you intentionally publish. Do not replace your entire `_quarto.yml` with the snippet.

All 16 project `project.qmd` files declare `index.ipynb` as a **resource** to be copied for the download link, even if the notebook is not an independently rendered page.

## Data accuracy and provenance

- The supplied notebooks and their saved model outputs are used as the content source. No training was rerun for site creation.
- For Projects 03, 04 and 05, the **first notebook Markdown H1** was renumbered to match the upload order. No code or saved outputs were changed.
- On the site, visitors can read rendered code and results, but cannot run Python in the browser. They can download the original-format notebook.
- Project labels follow the requested grouping even when a technique, e.g. K-Means, is often taught in another subject area.

# Quarto Site Conversion Validation

The uploaded notebooks were inspected and converted into Quarto-compatible `.qmd` pages without rerunning the models.

- **16 notebooks**, **7 categories**, **16 project subpages**.
- 16/16 detail pages and the index passed a Pandoc HTML-structure parse.
- 16/16 original code-cell sources and all saved notebook outputs were verified unchanged.
- Only Project 03, 04 and 05 first Markdown headings were renumbered for this new organization.
- 426 Python code cells and 78 saved PNG plots carried into project subpages.
- Standalone HTML browser tests passed at viewports 1560, 1120, 720 and 390 pixels, including category switches and representative detail pages (7 of 16).
- **Quarto CLI was unavailable in this environment**, so a full Quarto render has not been tested. Run `quarto render` and `quarto preview` locally before publishing.

| # | Learning track | Notebook code cells | Saved PNG figures | Pandoc |
|---|---|---:|---:|---|
| 01 | Machine Learning | 23 | 3 | Passed |
| 02 | Machine Learning | 36 | 1 | Passed |
| 03 | Machine Learning | 19 | 5 | Passed |
| 04 | Deep Learning | 26 | 7 | Passed |
| 05 | Deep Learning | 45 | 4 | Passed |
| 06 | Deep Learning | 27 | 4 | Passed |
| 07 | Transformers | 25 | 5 | Passed |
| 08 | Transformers | 25 | 2 | Passed |
| 09 | Transformers | 20 | 2 | Passed |
| 10 | LLM & AI Systems | 25 | 3 | Passed |
| 11 | LLM & AI Systems | 19 | 1 | Passed |
| 12 | Experimentation | 25 | 8 | Passed |
| 13 | Experimentation | 29 | 8 | Passed |
| 14 | Causal Inference | 25 | 8 | Passed |
| 15 | Causal Inference | 29 | 6 | Passed |
| 16 | Time Series | 28 | 11 | Passed |

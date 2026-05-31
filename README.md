# literate-markdown

Notebooks exploring the intersection of literate programming and modern markdown dialects, with a focus on [MyST Markdown](https://mystmd.org/) in JupyterLab.

## Notebooks

| Notebook | Description |
|----------|-------------|
| `myst_markdown_reference.ipynb` | Feature tour: standards landscape, scholarly features, structural directives, math, inline evaluation, cross-notebook embedding, CSV tables, and cross-referencing |
| `myst_literate_programming.ipynb` | MyST + nbdev patterns for literate module development with admonitions, glossaries, proofs, code annotations, and worked examples |
| `myst_glue_test.ipynb` | Tests for `{eval}` inline expressions, the live alternative to build-time-only `{glue:text}` |
| `survey_analysis.ipynb` | Faculty digital tool adoption survey, used as a cross-notebook data source |

## Setup

```bash
pip install jupyterlab jupyterlab-myst
```

Or with [uv](https://docs.astral.sh/uv/):

```bash
uv add jupyter jupyterlab-myst
```

Then launch JupyterLab and open any notebook. MyST directives render live in the editor. For `{eval}` inline expressions, run the code cells first, then Shift+Enter the markdown cells.

## What renders where

Most MyST features render live in JupyterLab via `jupyterlab-myst`. A few require a build pipeline (Sphinx, Jupyter Book, or `myst build`):

| Feature | Live in JupyterLab | Build pipeline |
|---------|-------------------|----------------|
| Admonitions, tabs, dropdowns | Yes | Yes |
| `{eval}` inline expressions | Yes | No |
| `{ref}`, `{numref}`, `{eq}` | Yes | Yes |
| `{csv-table}` (inline body) | Yes | Yes |
| `{csv-table}` (`:file:`) | Not yet | Not yet |
| `{cite}` citations | Renders, can't resolve | Yes |
| Inline footnotes (`^[...]`) | Not yet | Not yet |
| `{glue:text}` | No | Yes |

The notebooks document these boundaries with notes and issue links as they come up.

## License

MIT

## Author

Daniel Shown

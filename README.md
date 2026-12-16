# Personal website

Source of [ianchen3.github.io](https://ianchen3.github.io): blog posts, notes, talks, teaching and publications.

The site is built with [Quarto](https://quarto.org).
Formatting, in particular mathematics, is written using the [latex-styles](https://github.com/IanChenUIUC/latex-styles) repository.
Namely, Quarto filters translate many macros into MathJax, or if MathJax cannot draw them, inlines the LaTeX generated figures as SVG.

## Layout

```
.
├── index.qmd       # home page
├── blog            # each section has its pages, and their listing in index.qmd
├── notes
├── talks
├── teaching
├── publications    # also refs.bib, the BibTeX of every paper
├── news            # news.yml, one item per line of news
├── files           # PDFs, images and scripts, by section
├── filters         # Quarto filters and shortcodes used only by this site
├── _extensions     # third-party Quarto extensions
├── _quarto.yml     # site configuration
├── styles.scss     # styling on top of the light and dark themes
└── sty             # submodule: latex-styles
```

## Building

```sh
git submodule update --init
quarto preview      # serve locally
quarto render       # render into _site/
```

Needs Quarto, and `latex` and `dvisvgm` for the SVGs.

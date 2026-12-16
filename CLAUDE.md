# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal website, built with Quarto. `README.md` has the layout and build commands.
This file is how to add or change content, by type. Each type has the information to start from (ask for what is
missing), the steps, and a template.

An entry is one `.qmd` in its section folder, and its path is its URL. Listings are built from front matter, so
adding an entry never means editing a list. In a template, `<slug>` is the file name without `.qmd`.

For example, "add a SIGma talk, Drawing Graphs and Tutte's Theorem, 2026-11-09, slides at ~/tutte.pdf" is
[Talks](#talks), in a group:

1. The latest entry in `talks/sigma/` gives the `subtitle`, where files live and the link lines.
2. Copy the PDF to `files/talks/sigma/2026-11-09-tutte/slides.pdf`.
3. Create `talks/sigma/2026-11-09-tutte.qmd` from the template.
4. The request has no abstract, so ask for the `description`.
5. Render, and check that the talk is on the SIGma page and not on the main Talks page.

## Talks

Given: title, date, group or venue, files (slides, paper), links (video, notebook).

### Standalone

1. Copy the files to `files/talks/<slug>/`, named `slides.pdf` and `paper.pdf`.
2. Create `talks/<slug>.qmd`, where `<slug>` is `<YYYY-MM-DD>-<short-name>`. Keep only the links that exist.

```markdown
---
title: "<title>"
subtitle: "Presentation · <venue> · <City, State, Country>"
date: <YYYY-MM-DD>
description: "<abstract, or one sentence>"
---

[Paper](/files/talks/<slug>/paper.pdf) · [Slides](/files/talks/<slug>/slides.pdf) · [Video](<url>)
```

### In a group

Groups are the subfolders of `talks/`. As for a standalone talk, but in the group's folder: open the group's latest
entry and copy its `subtitle` exactly, where its files live, and what its `description` covers.

### New group

See [New groups](#new-groups).

## News

Given: the text, and what it links to. The date is today unless given.

Add an item at the top of `news/news.yml`. The title is Markdown. Links to pages on the site are root paths to the
`.qmd`. The home page shows the latest three.

```yaml
- date: <YYYY-MM-DD>
  title: "<text with a [link](/talks/<group>/<slug>.qmd)>"
```

## Notes

Given: title, date, group or course, and either a PDF or the text of the page.

### Standalone

1. Copy any files to `files/notes/<slug>/`; a PDF of the notes is `notes.pdf`.
2. Create `notes/<slug>.qmd`. For a course, `<slug>` is `<term><yy>-<course>`, e.g. `fa24-phys213`.

```markdown
---
title: "<title>"
subtitle: "<kind, e.g. Undergraduate course> · <institution> · <City, State, Country>"
date: <YYYY-MM-DD>
description: "<one sentence>"
---

[Notes](/files/notes/<slug>/notes.pdf)
```

For notes written as a page, the text replaces the link; see [Writing pages](#writing-pages).

### In a group

Groups are the subfolders of `notes/`, one per course or series. Open the group's latest entry and copy its
`subtitle` exactly, its front matter fields, and where its files live.

### New group

See [New groups](#new-groups).

## Blog

Given: title, date, text, categories.

### Standalone

1. Copy images and scripts to `files/blog/<slug>/`.
2. Create `blog/<slug>.qmd`. Reuse categories from existing posts where they fit.

```markdown
---
title: "<title>"
description: "<one sentence, without math>"
date: <YYYY-MM-DD>
categories: [<category>]
---

<text>
```

Without a `description`, the listing shows an excerpt that can cut a formula and leave raw TeX.
`draft: true` in the front matter leaves a post off the listing and builds its page empty. See [Writing pages](#writing-pages).

### In a group

Groups are the subfolders of `blog/`. As for a standalone post, with the `subtitle`, file name and files folder
following the group's latest entry.

### New group

See [New groups](#new-groups).

## Publications

### New paper

Given: BibTeX, PDF, abstract, status (published, to appear, preprint), DOI or arXiv link.

The slug is the BibTeX key.

1. Add the BibTeX to `publications/refs.bib`, without the fields used only by the CV (`author+an`, `keywords`,
   `tldr`, `abstract`).
2. Copy the PDF to `files/publications/<key>/paper.pdf`. The listing always links to it.
3. Create `publications/<key>.qmd`. The categories are the listings in `publications/index.qmd`. `nocite` appends
   the BibTeX to the page.

```markdown
---
title: "<title>"
subtitle: "<journal or proceedings, or To appear in <venue>>"
date: <YYYY-MM-01>
category: "<category>"
description: "<authors in order, full names, comma-separated>"
nocite: "@<key>"
---

[PDF](/files/publications/<key>/paper.pdf){.btn .btn-outline-secondary .btn-sm} [DOI](https://doi.org/<doi>){.btn .btn-outline-secondary .btn-sm}

## Abstract

<abstract>
```

A paper on arXiv has an `[arXiv](https://arxiv.org/abs/<id>)` button with the same classes.

### Status change

Given: the new status, and any new PDF, DOI or BibTeX.

Update `subtitle`, `category` and the buttons in `publications/<key>.qmd`, the entry in `refs.bib`, and the PDF.
Keep the key, since it is the page's URL.

## Teaching

Given: course, role, terms.

For a course already listed, add the term to its `description`. Otherwise create
`teaching/<YYYY>-<term>-teaching.qmd`, with no body:

```markdown
---
title: "<course number and name>"
subtitle: "<level> course · <institution, department> · <City, State, Country>"
date: <YYYY-MM-DD, start of the term>
description: "<role> in <terms>."
---
```

## Home page and CV

The bio, research and other sections are text in `index.qmd`. To update the CV, replace `files/personal/cv.pdf`.

## New groups

The same for `talks/`, `notes/` and `blog/`. Given: the group's title and description.

1. Choose the `subtitle` its entries will share, e.g. `SIGma`.
2. Add that string to `exclude` in `<section>/index.qmd`. The section listing includes subfolders, so an entry whose
   `subtitle` does not match exactly also shows up there.
3. Create `<section>/<group>/index.qmd`, which is the group's entry in the section listing. Its own `subtitle`
   must not be the shared one.
4. Add entries in `<section>/<group>/`, with files in `files/<section>/<group>/<slug>/`.

```markdown
---
title: "<group title>"
subtitle: "<kind> · <organization> · <City, State, Country>"
date: <YYYY-MM-DD>
description: "<one sentence>"
listing:
  contents: "*.qmd"
  sort: "date desc"
  fields: [date, title, description]
---
```

For a blog group, add `categories` to the front matter and to `fields`.
Other sections do not render subfolders; `render` in `_quarto.yml` lists what does.

## Writing pages

- Math is `$…$` and `$$…$$`, with the macros of `sty/math.sty` and `sty/stat.sty`.
- Theorem environments are divs, with the names in `sty/math.sty`: `::: {.thrm title="<name>"}` … `:::`.
- Inference rules and grammars are written in LaTeX, as in `notes/fa26-cs421/12-03.qmd`.
- A ```` ```{.ocaml .live} ```` block is an OCaml editor that runs in the browser.
- To cite, set `bibliography: refs.bib` in the front matter, with the file beside the page.
- `sty/` is the latex-styles submodule; use the `latex-styles` skill for anything under it.

## Moving or renaming a page

Search for its old path, in particular in `news/news.yml`, and update the links.

## Checking and deploying

Run `quarto render`, then check in `_site/` that the page exists, its file links resolve, and it is on the right
listing and no other. `quarto preview` needs a restart after a change to a listing, a filter or `_quarto.yml`.

Then tell the user what to look at themselves in `quarto preview`: for each page that changed, its path and what
should be there. Include the new page, each listing it appears on, the home page if there is a news item, and each
file to open. Point out anything that was a judgement call, such as wording or which file was used.

`quarto publish gh-pages` deploys the site. It pushes to GitHub, so leave it to the user.

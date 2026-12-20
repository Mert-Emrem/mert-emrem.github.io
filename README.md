# mert-emrem.github.io

Personal website, built by GitHub Pages with Jekyll on every push to `main`.

## Where the content lives

- `index.md`: the Background tab (the intro paragraph; the rest is filled in from `_data`).
- `work.md`: the Work tab (the research text; publications and projects come from `_data`).
- `_data/experience.yml`, `education.yml`, `skills.yml`, `publications.yml`, `projects.yml`: one entry per item.
  Bullets and notes accept Markdown, for example `[link text](/files/report.pdf)`.
- `files/`: PDFs and images linked from the pages.
- `_config.yml`: site title, description and contact links.

## Look

- `_layouts/default.html`: the page frame (header, tabs, footer).
- `_includes/orbits.svg`: the orbit drawing behind the header.
- `assets/css/style.css`: all styling; colors are at the top.

## Preview locally

```
jekyll serve
```

then open http://localhost:4000.

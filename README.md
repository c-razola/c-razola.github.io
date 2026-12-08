# Carmen Razola: academic website

Personal academic website of María del Carmen Razola Díaz, built with Jekyll on the AcademicPages theme and published with GitHub Pages at https://c-razola.github.io.

## Editing the content

* `_config.yml`: site title, author details, links to academic profiles.
* `_pages/`: About, CV, and listing pages.
* `_publications/`, `_talks/`, `_teaching/`, `_portfolio/`: one Markdown file per item.
* `markdown_generator/`: scripts that generate publication and talk pages from `publications.tsv` and `talks.tsv`. Run them from inside `markdown_generator/`, with `PYTHONUTF8=1` set on Windows.
* `talkmap/org-locations.js`: coordinates for the talk map.
* `files/`: PDFs linked from the site.

Changes pushed to `master` are built and deployed by `.github/workflows/jekyll.yml`.

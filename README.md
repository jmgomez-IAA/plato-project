# plato-project-web

Static one-page site for the IAA-CSIC PLATO Project (replacement for the old Drupal site at https://plato-project.iaa.es/).

- `index.html` + `assets/` — plain HTML and CSS: no JavaScript, no external fonts, no build step.
- `_originals/` — full-size source images (logos, ESA patch, spacecraft render). Not needed on the server.
- Palette taken from the ESA PLATO mission patch: navy `#002f44`, red `#d01d3a`, coral `#f1666a`, maroon `#970236`.

## Deploy

Published with GitHub Pages from `main` (root): https://jmgomez-iaa.github.io/plato-project/

Every push to `main` republishes the site within a minute or two. `.nojekyll` makes Pages serve the files as they are.

## Preview locally

Open `index.html` in a browser.

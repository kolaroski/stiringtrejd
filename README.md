# Stiring Trejd home page

A single static page: the brands the company distributes, each linked to the
manufacturer's official site, plus contact details.

- `index.html` holds the page, its styles and the МК/EN switch.
- `assets/` holds the company logo and the brand logos.

There is no build step. To preview locally:

    python3 -m http.server 8999

To publish with GitHub Pages: push to GitHub, then in the repository open
Settings, Pages, and choose "Deploy from a branch" with the main branch and
the `/ (root)` folder.

# DS 115 — Lecture 5: Building Your BYU Experience

Lecture 5 of 6 in **DS 115: Exploring Data Science**.

- **Course home (site):** https://DS-115.github.io/ds115/
- **This site (once published):** https://DS-115.github.io/ds115-lecture-5/

## What's in this repository

- `index.qmd` — landing page for the lecture, with links to explore further.
- `day5-slides.qmd` — the lecture slides (Quarto / Reveal.js), with presenter notes (`S` in the deck opens notes).
- `site.css` and `slides.css` — the site and deck styling.
- `README-original.md` — the original package notes for this lecture.

## View it locally

Install [Quarto](https://quarto.org), then from this directory:

```sh
quarto render
```

Open `docs/index.html` in a browser, or use `quarto preview` to watch changes.

## How it's published

The GitHub Actions workflow in `.github/workflows/quarto-github.yml` renders the site on every push to `main` and deploys the output to the `gh-pages` branch. In the repository's GitHub Pages settings, choose **Deploy from a branch** → `gh-pages` → `/`.

## Course navigation

- [DS 115 course home](https://DS-115.github.io/ds115/)
- Previous: [Lecture 4 — Academic Pathways](https://DS-115.github.io/ds115-lecture-4/)
- Next: [Lecture 6 — Where Can Data Science Take Me?](https://DS-115.github.io/ds115-lecture-6/)

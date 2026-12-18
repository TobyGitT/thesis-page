# thesis-page

The public page of my Master's thesis, *Language-Conditioned Goal Generation for World Models*, served by GitHub Pages
at https://tobygitt.github.io/thesis-page/.

## Editing

- All text is in `index.html`. Each section starts with a comment, e.g. `<!-- 2 · The answer ... -->`: the question, the
  answer, how it works, key findings, future work, links and the appendix.
- The numbers are the thesis's final results. The chart in "The answer" is plain HTML: each bar's `--v` is its length in
  percent, and its `data-tip` the line shown on hover. When something changes, update the date in the line below the
  title and in the colophon at the end.
- Styles are in `style.css`, images and clips in `assets/`, fonts in `fonts/` (SIL Open Font License, see the
  `OFL-*.txt` files).

## Preview

Run `python3 -m http.server 8000` in this folder and open http://localhost:8000 (VS Code forwards the port).

## Publishing

Commit and push to `main`. With Pages on (Settings → Pages → Deploy from a branch → `main`, `/ (root)`), the site
updates about a minute later.

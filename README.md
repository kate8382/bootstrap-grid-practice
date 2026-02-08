# bootstrap-grid-practice — Responsive Grid Layout Practice

This project is a final student assignment demonstrating responsive layouts using CSS Grid, Bootstrap's grid, and adaptive techniques (media queries, picture sources). It contains a multi-section landing page built with hand-written CSS plus `bootstrap-grid.min.css` and is intended as a portfolio / learning example.

## Live preview

- Open the file [index.html](index.html) in a browser.
- For a simple local server (recommended), run:

```powershell
python -m http.server 8000

# then open http://localhost:8000 in your browser
```

## Key features

- **Responsive layout:** combinations of `col-` classes from Bootstrap grid and custom media queries in `css/media.css`.
- **Adaptive images:** `picture` element and `source` breakpoints for different viewports.
- **Semantic structure:** separated sections (`hero`, `about-us`, `instructors`, `courses`, `footer`) and accessible image alt-text.
- **Pixel-aware styling:** structured styles in `css/style.css` and resets in `css/normalize.css`.
- **Learning reinforcement:** consolidation of material on BEM naming conventions and screen-reader accessibility checks.

## Technologies

- HTML5
- CSS3 (Flexbox, Grid where used, media queries)
- Bootstrap grid (file: `css/bootstrap-grid.min.css`)

## Screenshots

The `screenshots/` folder contains reference images showing layout and pixel-perfect checks. Examples:

![Hero section](screenshots/hero.png)

![Grid example 1](screenshots/grid-1.png)

![Grid example 2](screenshots/grid-2.png)

![Pixel-perfect check](screenshots/pixel-perfect.png)

## Project structure (important files)

- [index.html](index.html) — main page
- css/ — styles, includes `bootstrap-grid.min.css`, `style.css`, `media.css`
- screenshots/ — example renderings used in this README
- [LICENSE](LICENSE) — project license (MIT)

## License

This project is released under the terms in [LICENSE](LICENSE) (MIT License).

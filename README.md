# yigit-8.github.io

Personal CV and portfolio page — [yigit-8.github.io](https://yigit-8.github.io)

A single, dependency-free HTML page: no build step, no framework, no external requests. Everything
(styles, favicon, structured data) is inline, so the page is one round trip plus the portrait.

## Contents

| File | Purpose |
|---|---|
| `index.html` | The whole page: markup, CSS, JSON-LD structured data, inline SVG favicon |
| `photo.jpg` | Portrait used in the header and as the social-preview image |

## Features

- **Responsive** single-column layout, breaking to a stacked header below 540px
- **Light and dark themes** driven by `prefers-color-scheme`, with matching `theme-color`
- **Print stylesheet** — prints as a clean CV, with link targets expanded after each link
- **SEO** — canonical URL, Open Graph and Twitter card tags, `schema.org/Person` JSON-LD
- **Accessibility** — skip link, landmark regions, labelled sections, visible focus rings,
  `prefers-reduced-motion` honoured

## Local preview

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment

GitHub Pages serves `main` from the repository root. Pushing to `main` publishes the page.

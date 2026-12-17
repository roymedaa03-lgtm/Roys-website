# WM Group website

Static site for Waleed Medaa Group, hosted on GitHub Pages (`wmgroup.build`). There's no build step.

## Structure

- `index.html`: page markup
- `assets/css/site.css`: all styles (dark theme, EN/AR with RTL)
- `assets/js/build.js`: the scroll-driven "blueprint → structure → complete" hero. Each chapter image is turned into linework in the browser (Sobel edge detection), so a new image uploaded in the CMS works without any extra files.
- `assets/js/site.js`: renders all content from `content/site.json`, and runs the language toggle, smooth scrolling (Lenis), scroll animations (GSAP ScrollTrigger), the gallery and the lightbox.
- `content/site.json`: all editable content.
- `CLAUDE.md`: instructions for editing the site with Claude.

## Editing content

Ask Claude (claude.ai/code, connected to this repo) for the change you want, e.g. "update the Dubai phone number" or "add this project with these photos". Claude edits `content/site.json`, and the change is live a minute after it's pushed to `main`. See `CLAUDE.md` for details.

## Running locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

The page loads `content/site.json` with `fetch`, so it has to be served over HTTP. Opening the file directly won't work.

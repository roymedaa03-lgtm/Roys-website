# WM Group website — guide for Claude

Website for Waleed Medaa Group (architecture, engineering, design-build; Damascus and Dubai).
Live at https://wmgroup.build, served by GitHub Pages straight from the `main` branch.
**Anything pushed to `main` is live about a minute later.** There is no build step.

The owner, Roy, is not a developer. Explain changes in plain language, and show him what
changed (describe it, or give the page section) rather than code.

## Where things live

- `content/site.json`: **all text, images and contact details.** Most requests are edits here.
  Every piece of text has an English and an Arabic version: `{ "en": "...", "ar": "..." }`.
  Always fill in both. If Roy only gives one language, write the other, and tell him so
  he can check it.
- `index.html`: page structure (section order, fixed labels).
- `assets/js/site.js`: renders `site.json` into the page, plus language switching, animations,
  the lightbox, and fixed UI wording in both languages (the `I18N` object at the top).
- `assets/js/build.js`: the scroll-driven intro (line drawing → grey structure → colour).
  It generates the line drawing from the `chapters` image automatically.
- `assets/css/site.css`: all styling. Arabic switches the page to right-to-left (`dir="rtl"`).
- `assets/uploads/`: images. `assets/uploads/portfolio/` holds the main images (about 2000px wide);
  `portfolio/sm/` holds 1000px copies with the same file name, which phones load instead.
- `CNAME`: the custom domain. Do not change or delete it, or the site goes offline at wmgroup.build.

## site.json sections

- `brand`: name, logo, tagline, year founded.
- `chapters`: the scroll intro at the top. Keep it to **one** wide, sharp image (2000px+).
- `intro.statement`, `about.p1`, `about.p2`, `stats`: the About section.
- `services`: four service cards (title, text, bullet points, image).
- `designBuilt`: "Designed. Then delivered." (a 3D render next to a photo of the built result).
- `projects`: project cards (title, meta line, description, 1–3 images). Keep it to about 4–6
  projects so the page stays short.
- `gallery`: grid of images with optional captions. Around 8 images looks best.
- `partner`: contact section: title, text, background image, and `contact` (phones in E.164
  format like `+963932022000`, email, WhatsApp, Instagram, office addresses with map links).

## Adding images

1. Use sharp images, at least ~1600px wide. Small or blurry images make the site look cheap.
   Say so if Roy sends one.
2. Save a ~2000px-wide JPEG in `assets/uploads/portfolio/` with a lowercase, hyphenated name,
   plus a 1000px copy with the same name in `assets/uploads/portfolio/sm/`.
   With ffmpeg:
   `ffmpeg -i in.jpg -vf "scale='min(2000,iw)':-2" -q:v 3 portfolio/name.jpg`
   and `ffmpeg -i in.jpg -vf scale=1000:-2 -q:v 4 portfolio/sm/name.jpg`
3. Reference it in `site.json` as `assets/uploads/portfolio/name.jpg`.

## Before pushing

- `site.json` must still be valid JSON (`node -e "JSON.parse(require('fs').readFileSync('content/site.json','utf8'))"`).
- Every image path in `site.json` must exist.
- For bigger changes, preview locally (`python3 -m http.server 8000`), check both English and
  Arabic, and check a phone-width screen.
- Write short, clear commit messages.

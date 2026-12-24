# Bwalya Kaunda — The Modern Bushmen (virtual gallery)

A one-page, static website: a virtual gallery of 13 oil paintings by the Zambian artist Bwalya Kaunda, styled like a museum collection site. It is in English, French and Spanish, and has no prices. It needs no framework, server or database: plain HTML, CSS and a small amount of JavaScript.

Contact on the site: bwalya1105@gmail.com · Instagram @themodernbushmen

## Folder layout

```
site/                  ← the finished website (deploy this folder as-is)
  index.html           ← the whole site: markup, CSS and JS in one file
  img/                 ← painting photos (≤1600 px) + bwalya-kaunda.jpg (B&W portrait)
  img/rooms/           ← installation views, 3 per work:
                          <slug>-0.jpg  frontal view (shown large)
                          <slug>-2.jpg  corner view with the next work in the series
                          <slug>-3.jpg  room view with neighbouring works
src/                   ← source used to generate site/index.html
  build.py             ← generator (Python 3, standard library only)
  template.html        ← page template: all CSS, layout and JavaScript
  content.py           ← works data: titles, inscriptions, dates, EN/FR texts, series
  es_data.py           ← Spanish texts and titles
  dims.json            ← dimensions per work, [height, width] in cm
  parts.json           ← hero, statement, artist bio, contact block and hero animation script
```

## How the site works

- **Single page with hash routing.** `#collection`, `#artist`, `#contact` and each work slug (e.g. `#before-invasion`) show the matching section; the home view is hidden while a page is open.
- **Languages.** `<html data-l="en|fr|es">` sets the language; CSS hides every `[lang]` element that does not match. The EN/FR/ES buttons switch it.
- **Work pages (MoMA-style).** Artist, title, medium, dimensions (inches and cm), date, inscription, series, availability; then "About the work", "Installation views" and "Explore more".
- **Lightbox.** A `<dialog>` that reads image lists from the `LB` JSON object near the end of `index.html`.
- **Hero.** A canvas brushstroke flow-field animation (script in `parts.json` → `flow`).
- **Series.** The Modern Bushmen (8 works, Room 1), The Vision & the World (2 works, sub-series of The Modern Bushmen) and The World Isn't Liveable without Flowers (3 works). Filter chips on the collection grid use `data-s` / `data-f`.

## Editing

Two options:

1. **Edit the source and rebuild (recommended).** Change texts in `src/content.py` or `src/es_data.py`, sizes in `src/dims.json`, design and scripts in `src/template.html`, then run:

   ```
   python3 src/build.py
   ```

   This rewrites `site/index.html`. Placeholders such as `%%PAGES%%` in the template are filled by `build.py`.

2. **Edit `site/index.html` directly.** This is fine for one-off changes, but they will be overwritten the next time someone runs `build.py`.

To add a work: add its photo as `site/img/<slug>.jpg` and its three views as `site/img/rooms/<slug>-0/2/3.jpg`; add an entry in `content.py` (in the right series list), the Spanish text in `es_data.py`, and its size in `dims.json`; then rebuild.

## Deploying

Upload the contents of `site/` to any static host (Cloudflare Pages, Netlify, GitHub Pages, or a normal web server). No build step is needed on the host.

## Notes

- The installation views are AI-generated visualisations made with Higgsfield and Google Flow from photos of the real paintings. Hanging sizes are true to scale, but the canvases in these images are AI re-paintings, so small details and handwritten inscriptions can differ from the originals. The main photo on each work page is the real painting.
- Dimensions were estimated from the canvases and the artist's Instagram, and are shown as approximate studio sizes.
- Fonts load from Google Fonts; everything else is local.

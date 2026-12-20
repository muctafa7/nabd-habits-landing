# Nabd — Daily Habit Tracker (Landing Page)

Project 1 of the SEF Academy Full-Stack course (HTML & CSS phase).
مشروع ١ — كورس SEF Academy (Full-Stack)، مرحلة HTML و CSS.

A public, demo-only landing page for **Nabd**, a calm daily habit tracker. Everything on
the page is sample content: no real data, no accounts, no backend.

## What's in it

- **12 sections**, in the same order as the course's reference project: header, hero,
  welcome, featured works, what we offer, why choose us, stats, pricing, testimonials,
  team, news, footer.
- **HTML + plain CSS only**, using exactly the techniques the project requires:
  - `float` for the layout (cards, columns, footer),
  - `position` (fixed header, absolute dropdown menu, absolute image overlays),
  - `:hover` states and `transition` for every animated effect (nav underline, dropdown
    reveal, image zoom, card fill, button lift, icon swap).
- **Desktop only**: a fixed 1366px layout, no flexbox, no CSS grid, no responsive
  breakpoints (as the course requires).
- Icons: Font Awesome (bundled locally in this repo). Images: Pexels photos plus
  original illustrations; per-file credits are in `CREDITS.txt`.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page (12 sections) |
| `style.css` | All styling: layout, hover states, transitions |
| `font-awesome.min.css`, `fontawesome-webfont.woff2` | Icons |
| `*.jpg`, `*.png`, `*.svg` | Section images, avatars, team/news pictures, logos |
| `CREDITS.txt` | Where each image comes from |

## Course

SEF Academy — Full-Stack course. Project 1 (HTML/CSS), submitted as a GitHub link.

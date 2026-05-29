# Rituparna De — Portfolio

Single-page personal portfolio. Static HTML + CSS + a small amount of JS using GSAP (animations) and Lenis (smooth scroll), both loaded from CDN.

## Local development

```bash
npx http-server . -p 5173 -c-1 --silent
```

Then open <http://localhost:5173>.

Any static file server works (`python -m http.server`, `serve`, etc.) — there is no build step.

## Deploying to Vercel

1. Push this folder to a GitHub repo.
2. In Vercel: **New Project → Import from GitHub → pick the repo**.
3. Framework preset: **Other** (no build settings required).
4. Deploy. Vercel serves `index.html` from the repo root automatically.

## Structure

```
index.html              All markup, styles, and scripts (single file).
assets/
  portrait.png          Hero portrait used in the About section.
  bento/                SVG artwork for the Whimsy bento composition.
    Bento_bg.svg
    Rice2_*.svg
    Egg+Chicken_*.svg
    Salad_*.svg
    Veggies_*.svg
    Fruits+Chocolate_*.svg
```

## Analytics

Microsoft Clarity is wired in via a snippet in `<head>` (Project ID `wvi04iyfi3`). Sessions and heatmaps appear at <https://clarity.microsoft.com>.

## Tech notes

- Fonts: Instrument Serif, Instrument Sans, JetBrains Mono — loaded from Google Fonts.
- No framework, no bundler. Edit `index.html` directly; the `<style>` block at the top is the single source for all CSS.
- GSAP + ScrollTrigger + Lenis are loaded via CDN at the bottom of `<body>`.

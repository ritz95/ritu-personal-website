# Rituparna De: portfolio

The source for [rituparnade.com](https://rituparnade.com), my personal site. I'm a product manager working where physical operations meet digital technology. The site covers my background, my writing on building software for factories, and a bento box of side interests.

It's a single static page: HTML, CSS and JavaScript in one file, with no framework and no build step.

## Run it locally

```bash
npx http-server . -p 5177 -c-1
```

Then open <http://localhost:5177>. Any static file server works. Opening `index.html` directly also loads the page, but Chrome blocks the masked logo images that way.

## Structure

```
index.html      All markup, styles and scripts
favicon.ico     Fallback icon for older browsers
assets/
  bento/        Artwork for the Whimsy bento box
  essay-*       Thumbnails for the Work cards
  portrait.*    About photo (WebP, with a PNG fallback)
  rd-logo.png   "rd" monogram used in the nav, intro and footer
  favicon*, apple-touch-icon.png
```

## Deployment

Netlify deploys the `main` branch to rituparnade.com. There is no build command, and the publish directory is the repo root.

## Built with

- [GSAP and ScrollTrigger](https://gsap.com) for animation, and [Lenis](https://github.com/darkroomengineering/lenis) for smooth scrolling, both loaded from a CDN
- Fraunces, Instrument Sans, Caveat and JetBrains Mono, from Google Fonts
- Microsoft Clarity for analytics

Animations are reduced for visitors who have reduced motion turned on.

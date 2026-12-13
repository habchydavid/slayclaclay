# Slay Cla

Landing page for **Slay Cla**: handmade clay lighter cases. Made with love, styled to slay.
Live site: https://habchydavid.github.io/slayclaclay/ · Instagram: [@slayclaclay](https://www.instagram.com/slayclaclay/)

A single static page: `index.html` with Tailwind (Play CDN) and plain JavaScript. There is no build step.

## Run locally

```sh
python -m http.server 8801
```

Then open http://127.0.0.1:8801.

## What's on the page

- Hero with the brand reel (`assets/reel.mp4`, cover frame `assets/reel-poster.jpg`)
- Shop menu, cart drawer and a 3-step 15% sign-up pop-up (code `SLAY15`)
- Signature Cases and Initial Cases sections, Best Sellers grid, About, footer and chat button
- Motion layer: scroll reveals, embers, fly-to-cart and more. All of it turns off for visitors who use reduced motion.

## Before launch

- **Products:** the names and prices in the `PRODUCTS` list (first script in `index.html`) are samples.
- **Not built yet:**
  - The checkout.
  - The chat.
  - The sign-up form's connection to a mailing list (search for `TODO`).
- **Tailwind:** for production, build Tailwind instead of using the Play CDN.

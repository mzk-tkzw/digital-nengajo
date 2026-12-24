# Digital Nengajo — Animated New Year's Greeting Card

A cute, playful, hand-drawn style 2D animated New Year's card in a single
`index.html` (no build step, no images — everything is drawn on a canvas).

**Live demo:** https://digital-nengajo.family-takizawa.workers.dev

## The animation

1. **2026** — A cute horse runs in place across a snowy meadow while the
   landscape scrolls right-to-left (treadmill camera), with gentle snowfall.
2. **Tap anywhere** — The world eases to a stop; a fluffy sheep trots in and
   the horse passes it the golden New Year baton across a wide, clear gap.
3. **Goodbye wave** — Both animals wave to each other, hearts floating.
4. **2027** — The year rolls from 2026 → 2027 with sparkles and confetti,
   "Happy New Year!" appears, and the camera locks onto the sheep as it runs
   happily into the new year — the horse waving behind it exits frame with
   the scrolling background until only the sheep remains.

## Personalized greetings

- Open the plain URL to get the **sender view**: type a recipient's name,
  click **Generate Personal Link**, then **Copy Link**.
- The generated URL carries the name as a parameter, e.g. `?name=Alice`.
- Opening that URL shows **only the card** (no editing controls), with
  **"Dear Alice,"** displayed above "Happy New Year!" in the finale.
- Names are URL-encoded (spaces/unicode safe) and stored nowhere — no
  database or backend required.

## Run locally

Open `index.html` in any modern browser, or serve the folder with any static
server, e.g.:

```sh
npx serve .
```

## Deploy (Cloudflare Workers static assets)

```sh
npx wrangler deploy
```

Configuration lives in `wrangler.jsonc`; `.assetsignore` keeps config files
out of the public assets.

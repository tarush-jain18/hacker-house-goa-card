# HH Goa 2026 — Builder ID Card Generator

Make your own **HackHouse Goa 2026 Builder ID** in the browser: upload a photo, frame it, add your name, stack and a builder title, then download the card or share it on X/Twitter.

## Features

- **Photo upload** with drag-and-drop
- **Photo editor** — zoom slider, rotate left/right, reposition, reset
- **Card fields** — name, stack/role, builder title (e.g. *Bug Whisperer*)
- **Title suggestion** — a "generate" button asks Claude for a fun builder title; if the request fails (no API access from the browser), it falls back to a default title
- **Live canvas preview** on the official card frame
- **Download** the card as a full-resolution PNG
- **Share to X/Twitter** with a pre-written post (`#FrameInGoa #HHGoa2026`)
- **About Us** modal

Everything runs client-side in a single HTML file — your photo never leaves your device (only the title-suggestion request is sent out).

## Run it

No build step.

```bash
git clone https://github.com/tarush-jain18/hacker-house-goa-card.git
cd hacker-house-goa-card
open index.html                 # or: python3 -m http.server 8000
```

Deploy by uploading the folder to any static host (GitHub Pages, Netlify, Vercel).

## Structure

```
├── index.html                  # app: HTML + CSS + JS
└── assets/images/
    ├── card-frame.png          # Builder ID frame
    └── hh-goa-poster.png
```

## Tech

HTML · CSS · vanilla JavaScript · Canvas 2D API

## Authors

- [Tarush Jain](https://github.com/tarush-jain18)
- [Tanishka Singh](https://github.com/Tanscode24)

Built for HackHouse Goa 2026.

## License

Code: [MIT](LICENSE). The HackHouse Goa artwork in `assets/images/` belongs to HackHouse Goa and is not covered by the MIT license.

# Smaguide homepage

Static marketing homepage for smaguide.ai, in English, Arabic (RTL) and Chinese.

## Files
- `index.html`: the page (markup, copy for all three languages, motion)
- `support.js`: runtime the page needs (loads React 18 from unpkg)
- `assets/smaguide-logo-white.png`: logo
- `Dockerfile`: optional; serves the site with nginx on port 80

## Deploy
**Static hosting** (CranL static, Netlify, Vercel, GitHub Pages, S3): publish the repo root as-is. There is no build step.

**CranL from GitHub:** create the app from this repo with build = dockerfile and port = 80.

## Language
Choose the language with `?lang=en`, `?lang=ar` or `?lang=zh`. Without it, the page uses the visitor's last choice, then their browser language.

## Before launch
Replace the placeholder links (#login, #start, #signup, #demo, #pricing, #privacy, #terms, #whatsapp, #email) in index.html with the real URLs.

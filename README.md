# Opinodo Insurance Lab (prototype)

Prototype for Opinodo's Build Challenge, December 2026.

**Idea:** sell some of our US traffic to US insurance companies (through an insurance exchange) instead of only to Google AdSense. Test first on our own US traffic (Step 0), then a small paid test.

## Pages
- `index.html` – what a US visitor sees
- `quote.html` – 5-question quote form (demo)
- `results.html` – fictional insurer offers; explains how a click earns money
- `how.html` – money flow, plan, evidence, green and red flags, sources
- `calculator.html` – what one US visit is worth (Step 0 and paid test)
- `story.html` – how I got there (how AI was used)

## Demo only
- Static HTML, CSS and JavaScript. No backend, no keys, no tracking.
- Form answers stay in the browser tab (sessionStorage) and are never sent.
- All insurers are fictional. Nothing here is an insurance offer or advice.

## Deploy
Cloudflare Pages: connect this repo, no build command, output directory `/`.

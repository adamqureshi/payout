# PAYOUT — Static MVP (Trustap pitch demo)

This is a static, presentation‑ready MVP to demo **PAYOUT** (escrow‑style checkout for private vehicle sales). It’s intentionally **HTML + CSS only** with **near‑zero JS**, optimized for quick deploy on **Vercel** and for pitching/partner reviews.

## Pages
- `index.html` — Hero + value props
- `payout.html` — How it works, launch pricing, FAQ
- `start.html` — Mock “Create Secure Pay Link” form (GET to `success.html`)
- `success.html` — Shows a mock checkout URL (built client‑side)

## Why static?
- You said this is a proposal / validation asset. This avoids backend/SDK complexity and keeps performance high.

## Deploy on Vercel
1. Create a new GitHub repo and upload these files.
2. In Vercel, import the repo as a **Static Site**.
3. After deploy, you’ll have clean URLs like:
   - `/index.html` (or `/`)
   - `/payout.html`
   - `/start.html`
   - `/success.html`

## Notes
- Messaging: “escrow‑style checkout powered by Trustap; not a licensed escrow company.”
- Pricing placeholders: “Verify & Protect from **$49** + **~0.75%** platform fee (cap **$199**).”
- Minimal JS only used on `success.html` to render a mock checkout URL from query params.
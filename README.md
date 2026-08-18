# The PDC Social — Netlify Deploy

## What's in here
Static, dependency-free HTML pages (no build step) ready to drag-and-drop onto Netlify:
- index.html (Home)
- events.html
- blog.html
- about.html
- blog-7-rooftop-bars.html
- blog-spin-and-tonics.html
- uploads/ (photos referenced by the pages)
- robots.txt, sitemap.xml — basic SEO
- netlify.toml — cache headers (long-cache for images, no-cache for HTML so edits go live immediately)

## Deploy (drag-and-drop, easiest)
1. Go to app.netlify.com → "Add new site" → "Deploy manually"
2. Drag this whole folder onto the upload area
3. Netlify gives you a live URL immediately — then go to Site settings → Domain management → add thepdcsocial.com and follow the DNS instructions (point your registrar's DNS to Netlify, or add the two DNS records Netlify shows you)

## Deploy (Git-based, recommended long-term)
Push this folder to a GitHub repo, then in Netlify: "Add new site" → "Import from Git" → pick the repo. Build command: none. Publish directory: the repo root ("."). Every future git push auto-deploys.

## Before you go live
- Update the canonical/OG domain in each page's <head> if your final domain differs from thepdcsocial.com
- Swap the "photo:" striped placeholders (search for class="ph") for real images — event/blog cards that don't yet have a real photo
- Consider compressing the JPG/PNGs in uploads/ further (e.g. via Squoosh or TinyPNG) — large source photos are the single biggest thing slowing first load on mobile
- Double check event dates/RSVP links before publishing — Events/RSVP buttons currently link to "#"

## Performance & mobile notes already applied
- Single <meta viewport> tag, all layouts use flex/grid with wrapping — no fixed-width breakouts on iPhone widths
- Fonts load via Google Fonts with font-display: swap (text renders immediately in a fallback font, swaps in Fraunces/Manrope when ready — no invisible-text flash)
- Every non-hero image is loading="lazy" + decoding="async" so only what's on-screen downloads first; each page's lead image is fetchpriority="high" for a fast LCP
- No JS framework, no build step, no render-blocking scripts — just HTML + inline CSS, the fastest possible payload

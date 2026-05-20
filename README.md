# Raavi Synapse — Official Website

Production website for Raavi Synapse — a software consultancy and product company.

**Live:** https://www.raavisynapse.com

## Stack

- Single static HTML page (zero build step)
- Fraunces + Manrope + JetBrains Mono (Google Fonts)
- Deployed via Cloudflare Pages
- HTTPS, HSTS, CSP enforced

## Deploy

Push to `main` → Cloudflare Pages auto-deploys in ~30 seconds.

## Files

- `index.html` — the site
- `_headers` — security headers (CSP, HSTS, X-Frame-Options)
- `_redirects` — apex→www canonical redirect
- `robots.txt` + `sitemap.xml` — SEO

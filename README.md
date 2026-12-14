# yukiterasolution-site

Single-page B2B landing for Yuki Tera Solution (PT Yuki Tera Akselerasi), built as a static site and served by GitHub Pages.

- `index.html`: the whole page (inline CSS, no build step, no framework)
- `assets/`: brand logo and images (WebP)
- `robots.txt`, `sitemap.xml`, `llms.txt`: search and AI-assistant discovery
- JSON-LD in `index.html`: Organization, ProfessionalService, WebSite, FAQPage

Canonical URL is https://www.yukiterasolution.com/. To serve this site on that domain, add a `CNAME` file containing `www.yukiterasolution.com` and point the DNS record at GitHub Pages.

This repository is also the demo target for an AI "website admin" agent: the agent edits files here through a pull request, a human approves, and GitHub Pages publishes.

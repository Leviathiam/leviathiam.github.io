# wordgetsaroundreviews.com

Static site for Word Gets Around, hosted on GitHub Pages with the custom
domain in `CNAME`. Plain HTML, no build step — pushing to `main` publishes.

- Customer-facing links always use https://wordgetsaroundreviews.com —
  never the github.io address.
- `audit-*.html` pages are per-shop audit pages, deliberately left out of
  `sitemap.xml` and disallowed in `robots.txt`.
- `404.html` routes dead links back to the free audit and free tools.
- Email open tracking uses a GoatCounter pixel, disclosed in `privacy.html`.
- Before quoting any price from these pages, run the pitch gate
  (`pitch_gate.py`) — prices on the site must match the verified offer.

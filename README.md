# McNair Insurance Group reporting site

Static client reporting site. No build step.

## Layout

- `index.html`: hub page that links to every report
- `reports/`: one self-contained HTML file per report (logos and styles are inline)
- `vercel.json`: clean URLs and noindex headers
- `robots.txt`: blocks all crawlers

## Reports

| Report | File | Period |
|---|---|---|
| Campaign Overview | `reports/campaign-overview-2026-12-17.html` | Oct 19 to Dec 17, 2026 |
| Auto Campaign | `reports/auto-campaign-2026-12-17.html` | Oct 19 to Dec 17, 2026 |
| Home Campaign | `reports/home-campaign-2026-12-17.html` | Oct 19 to Dec 17, 2026 |
| Geographic Performance | `reports/geographic-performance-2026-12-17.html` | Oct 19 to Dec 17, 2026 |
| Inbound Call Performance | `reports/inbound-call-performance-2026-12-17.html` | Through Dec 17, 2026 |

## Deploy

Import the repo in Vercel with Framework Preset "Other", no build command, and the output directory left at the repo root. Production deploys from `main`.

## Adding a report

Add the HTML file to `reports/` as `<slug>-<yyyy-mm-dd>.html`, add a card for it in `index.html`, and push to `main`.

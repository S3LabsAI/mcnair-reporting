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
| Campaign Overview | `reports/campaign-overview-last-60-days.html` | Oct 31 to Dec 29 and Nov 30 to Dec 29, 2026 |
| Auto Campaign | `reports/auto-campaign-last-60-days.html` | Oct 31 to Dec 29 and Nov 30 to Dec 29, 2026 |
| Home Campaign | `reports/home-campaign-last-60-days.html` | Oct 31 to Dec 29 and Nov 30 to Dec 29, 2026 |
| Geographic Performance | `reports/geographic-performance-last-60-days.html` | Oct 31 to Dec 29 and Nov 30 to Dec 29, 2026 |
| Inbound Call Performance | `reports/inbound-call-performance-last-60-days.html` | Oct 31 to Dec 29 and Nov 30 to Dec 29, 2026 |
| Commercial Campaign Configuration | `reports/commercial-campaign-configuration.html` | Proposed setup, Dec 29, 2026 |

## Deploy

Import the repo in Vercel with Framework Preset "Other", no build command, and the output directory left at the repo root. Production deploys from `main`.

## Adding a report

Each report has a last 60 days section and a last 30 days section. At each review, replace the files in `reports/` and `index.html`, update the periods above, and push to `main`. Only the current reports stay on the site. The Commercial Campaign Configuration page and its Campaign Plans card in `index.html` are a setup document, not a review report: carry them over when the reports are replaced.

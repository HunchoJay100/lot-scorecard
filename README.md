# Lot Buildability Scorecard — Flynn Development

Single-file lead-magnet scorecard for Flynn Development custom-home land buyers.
Live at **land.moderndevelopment.co** (GitHub Pages + custom subdomain).

- `index.html` — the scorecard (Flynn Dev estimate-packet look, Cormorant Garamond + Inter)
- Scores a raw Tennessee parcel's buildability (0-100) and estimates hidden site costs
- Lead modal POSTs to a GoHighLevel inbound webhook (`GHL_WEBHOOK_URL` const in index.html), tagged source: Lot Scorecard
- Site-cost model is editable CONFIG at top of the script block, calibrated to real 2026 Middle/East TN site work

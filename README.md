# concert.zip — 2026 Concert Replay

A Y2K-style year-end recap maker for concert fans. Pick a year (2024, 2025 or 2026), fill a 12-month template with the shows you went to (dates and venues for 2026 K-pop and pop tours are built in), add your photos, and save one recap picture.

- `index.html` — the whole app (no build step)
- `data/<year>/kpop.txt` — K-pop tours: Soompi's tour masterlists for 2025 and 2026; Wikipedia tour pages for 2024
- `data/<year>/global.txt` — US/UK and other tours from Wikipedia tour pages (2024, 2025, 2026)

Data line format: `Artist¦Tour»MMDD,MMDD@City#Venue;MMDD@City#Venue`

Photos stay in the visitor's browser; nothing is uploaded.

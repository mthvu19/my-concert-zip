# concert.zip — 2026 Concert Replay

A Y2K-style year-end recap maker for concert fans. Fill a 12-month template with the shows you went to (dates and venues for 2026 K-pop and pop tours are built in), add your photos, and save one recap picture.

- `index.html` — the whole app (no build step)
- `data/kpop.txt` — 2026 K-pop tours (from Soompi's 2026 K-pop tour masterlist, updated Nov 5)
- `data/global.txt` — 2026 US/UK and global tours (from Wikipedia tour pages)

Data line format: `Artist¦Tour»MMDD,MMDD@City#Venue;MMDD@City#Venue`

Photos stay in the visitor's browser; nothing is uploaded.

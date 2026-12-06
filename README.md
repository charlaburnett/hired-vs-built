# Hired vs Built

A live scoreboard of one job search: how many roles found, applied to and answered, set against the things built while waiting. It shows counts only; no company, person or posting is named.

**How the numbers get here.** The tracker is a private Google Sheet. One tab, *Public counts*, holds only formulas that count the private tab (statuses, dates) and the *Built* list. That one tab is published to the web as CSV, and `index.html` reads it. Until the link is set in `SHEET_CSV`, the page shows `data/snapshot.csv`, a saved copy of the same counts.

**To connect it:** in the sheet, File → Share → Publish to web → *Public counts* (not "Entire document") → *Comma-separated values (.csv)* → Publish. Paste the link into `SHEET_CSV` at the top of the script in `index.html`.

One page, no build step: plain HTML, CSS and JavaScript, served by GitHub Pages. Series colours were checked for colour-blind separation and contrast in light and dark mode.

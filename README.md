# Hired vs Built

A live scoreboard of one job search: how many roles found, applied to and answered, set against the things built while waiting. It shows counts only; no company, person or posting is named.

**How the numbers get here.**

- **Hired, and the job search:** the tracker is a private Google Sheet. One tab, *Public counts*, holds only formulas that count the private tab (statuses and dates). That one tab is published to the web as CSV, and `index.html` reads it. Until the link is set in `SHEET_CSV`, the page shows `data/snapshot.csv`, a saved copy of the same counts.
- **Built:** every ticket finished by my AI build crew, counted per week. A scheduled job (`.github/workflows/built.yml`) reads the count every six hours from the address in the repository secret `BUILT_URL` and saves it to `data/built.json`. Only the counts are kept.

**To connect it:** in the sheet, File → Share → Publish to web → *Public counts* (not "Entire document") → *Comma-separated values (.csv)* → Publish. Paste the link into `SHEET_CSV` at the top of the script in `index.html`.

One page, no build step: plain HTML, CSS and JavaScript, served by GitHub Pages. Series colours were checked for colour-blind separation and contrast in light and dark mode.

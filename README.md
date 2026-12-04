# Meridian repo report

A weekly report about this repository's own automation: how many workflow runs fired, how many compute minutes they used, what that costs at list price, how long issues stay open and how fast pull requests merge.

- `report.py` reads the GitHub REST API and writes `docs/data/report.json`.
- `.github/workflows/report.yml` runs it on a schedule and on demand, commits the result and publishes `docs/` to GitHub Pages.
- The dashboard is `docs/index.html`, served at the Pages URL.

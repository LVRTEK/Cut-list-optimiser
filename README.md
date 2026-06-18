# Cutting List Optimiser

A self-contained browser-based cutting list calculator for steel linear stock, built around the Territory Steel catalogue.

**No installation. No dependencies. No server required.** Open `index.html` in any browser and it works — including offline.

## Features

- **Territory Steel catalogue built in** — pick a category and size from the dropdown; stock lengths and kg/m fill in automatically
- **Multi-material jobs** — add as many materials as the job needs; each gets its own buy list and cutting plan, all rolled up into a single job summary with total weight
- **Optimised cut plans** — runs multiple packing strategies and picks the one that wastes the least material (or costs the least, if you enter prices)
- **Saw kerf** — accounts for blade width per cut so you never under-order
- **Weight totals** — per material and across the whole job, in kg (and tonnes for larger jobs)
- **Bar-by-bar layout** — colour-coded visual cutting plan for every length you buy
- **Custom materials** — manual entry for anything not in the catalogue
- **Job name field** — names the browser tab so multiple jobs are easy to tell apart
- **Catalogue editor** — view, edit, add, or remove items via the Steel Catalogue tab; export your edited catalogue as JSON and import it back next session

## Hosting on GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select your main branch and the root folder (`/`)
4. Save — GitHub will give you a URL like `https://yourusername.github.io/your-repo-name/`

The calculator will be live at that URL within a minute or two.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire application — HTML, CSS, JS, and the Territory Steel catalogue all in one file |
| `README.md` | This file |

## Catalogue edits

The catalogue is embedded directly in `index.html`. To make permanent changes:

1. Open the app in a browser
2. Click **Steel catalogue** tab
3. Edit items, add rows, rename categories as needed
4. Click **Export catalogue** to download your edited `steel-catalogue.json`
5. Replace the catalogue data in `index.html` (search for the `var CATALOG =` line) with the exported JSON, or re-import it each session via the Import button

## Notes

- Stock lengths and weights come from the Territory Steel catalogue; weights are `kg/m × total length bought` and do not include the 2.5% rolling tolerance some price books add
- Kerf is applied as one blade-width per cut; a piece that lands exactly flush with the end of a bar gets no trailing kerf added
- Everything runs locally in the browser — no data is sent anywhere

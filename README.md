# Pocket — Student Expense Tracker

A browser-based expense tracker for students, built with HTML, CSS and JavaScript.

## Features

- Add expenses with amount, description, category and date
- Delete entries with confirmation
- Set separate monthly budgets and view remaining funds
- See monthly totals, daily average and category breakdown
- Search descriptions and filter categories
- Choose a display currency
- Export monthly expenses to CSV
- Keep expenses and budgets saved in the browser

## Run locally

Clone or download the repository, then open `index.html` in a modern browser. For a consistent local origin, run:

```sh
python -m http.server 8000
```

Visit http://localhost:8000. No build or dependencies are required.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Dashboard structure, forms and dialogs |
| `style.css` | Layout, typography and responsive styles |
| `app.js` | Expense handling, summaries, local storage and export |

## Data and calculations

Amounts are stored as integer cents. The current month daily average uses elapsed calendar days; other months use the full calendar month. Currency settings change labels without converting amounts. Data stays in this browser and does not sync between devices. Clearing browser storage removes it. Export regularly; CSV import is not included.

## Project period

**June 1–14, 2026 · Two weeks**

| Period | Focus |
| --- | --- |
| June 1–3 | Project setup, dashboard and responsive styles |
| June 4–7 | Expense state, entry, monthly views and filters |
| June 8–11 | Budgets, currency settings and CSV export |
| June 12–14 | Storage feedback, documentation and verification |

The 18-commit history was reconstructed from the completed app using the requested June dates. These timestamps represent the project timeline rather than contemporaneous development records.

## Built with

HTML5, CSS3 and vanilla JavaScript. Browser APIs: localStorage, Intl.NumberFormat, crypto.randomUUID, Blob and URL.createObjectURL. Google Fonts supplies DM Sans and Manrope, with local fallback fonts.

## Possible extensions

CSV import, editable entries, recurring expenses and optional cross-device sync.

# S5 ICT Learning Portal

Content and data behind my HKDSE ICT revision site, live at **https://wujiyan09.ct.ws/ict/**, and the daily practice papers used by the [Prism](https://github.com/wujiyan09/prism-ios) iPad app.

## What's here

| Path | Contents |
|---|---|
| `index` / `app.js` / `style.css` | The web portal (static, no build step) |
| `data/` | Chapter data for each ICT textbook book/module, a catalog, and DSE past-paper sets |
| `daily/` | One practice paper per day (`YYYY-MM-DD.json`), an index, and question figures |
| `daily/SCHEMA.md` | The daily paper format (MC + written questions, LaTeX, sources, marking) |
| `web/`, `site/`, `pages/` | Site pages and assets |

## Daily papers

Each day has a 20–30 minute paper rotating through ICT, Maths Core, M2, Physics and Chemistry, about half drawn from real HKDSE questions (source noted per question). Prism downloads them from `raw.githubusercontent.com`.

## Running locally

```bash
python3 -m http.server 8000
```

## Status

Updated daily during S5 (2026/27).

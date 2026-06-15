# Client Financial KPI Dashboard (Evidence.dev)

Client-facing financial reporting dashboard built on [Evidence](https://evidence.dev).
Markdown + SQL → a polished, deployable static site. Free/OSS. No per-seat SaaS fee.

## Pages
- **/** — Overview: KPI tiles (Revenue, Net Income, Net Margin, Cash) with MoM deltas + sparklines, revenue/profit trend, revenue by service line, service mix, AR aging, OpEx breakdown.
- **/profit-and-loss** — Margins over time + monthly P&L table.

## Run locally
```bash
npm install        # .npmrc pins legacy-peer-deps=true so this is clean
npm run sources    # builds the data layer from sources/
npm run dev        # http://localhost:3000
```
> First `npm run sources` downloads DuckDB's parquet extension from extensions.duckdb.org — allow that host if you're behind a strict egress proxy.

## Build / deploy
```bash
npm run build      # static site -> ./build
```
- **Vercel**: framework preset "Evidence" (or static), build `npm run build`, output `build`.
- **Cloudflare Pages**: build `npm run build`, output dir `build`.
- **VPS**: serve `./build` behind nginx/Caddy.

## Swap in real data (two options)
**A. Keep CSVs** — replace the files in `sources/client_data/*.csv` with the client's exports (same column names), then `npm run sources`.

Expected columns:
- `monthly.csv`: month, revenue, cogs, operating_expenses, net_income, cash_balance
- `revenue_streams.csv`: month, service_line, revenue
- `expenses.csv`: category, amount, prior_amount
- `ar_aging.csv`: bucket, sort, amount

**B. Point at Postgres** — see `docs/postgres_connection.example.yaml`. Replace `connection.yaml` with a postgres connection and add `.sql` query files (one table per file). Credentials via env vars. (The example lives in `docs/` rather than `sources/` so Evidence's source loader doesn't try to parse it as a live connection.)

## Pages
- **/** — Financial Performance Overview: executive summary, KPI tiles (Revenue, Net Income, Net Margin, Cash) with MoM deltas + sparklines, revenue/profit trend, revenue by service line, service mix, AR aging, OpEx breakdown.
- **/profit-and-loss** — TTM margin tiles, margins-over-time chart, monthly P&L statement.
- **/cash-and-liquidity** — liquidity tiles, cash balance trend, monthly cash movement, receivables aging detail.

## Customize / re-brand
- **Firm name & logo**: edit `static/logo.svg` (light) and `static/logo-dark.svg` (dark) — currently "Meridian Financial Advisors", a placeholder. Favicon is `static/favicon.svg`. The logos are wired into the sidebar/header via `pages/+layout.svelte`.
- **Report header text** (e.g. "Prepared by …"): the `<div class="report-meta">` block at the top of each page in `pages/*.md`; its styling lives in `pages/+layout.svelte`.
- **Colors**: `evidence.config.yaml` (theme.colors, colorPalettes).
- **Add pages**: drop a new `.md` in `pages/` — nav is auto-generated.
- **Per-client deploys**: one repo, swap the `sources/` data per client, or parameterize.

## Notes
- Datasources trimmed to CSV + DuckDB + Postgres. Re-add others (Snowflake, BigQuery, etc.) in `package.json` + `evidence.config.yaml` if needed.
- `sqlite3` was removed (native build, not needed for this stack).

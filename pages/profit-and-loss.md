---
title: Profit & Loss Detail
description: Margin trends and the monthly profit-and-loss statement.
---

```sql latest
select max(month)::date as month from client_data.monthly
```

```sql period_start
select min(month)::date as month from client_data.monthly
```

<div class="report-meta">
  <span class="report-meta__label">Meridian Financial Advisors · P&amp;L</span>
  <span class="report-meta__period">Reporting period: <Value data={period_start} column=month fmt="mmm yyyy"/> – <Value data={latest} column=month fmt="mmm yyyy"/></span>
</div>

```sql ttm_margins
select
  sum(revenue) as revenue_ttm,
  sum(revenue - cogs) as gross_profit_ttm,
  sum(revenue - cogs)::double / nullif(sum(revenue),0) as gross_margin_ttm,
  sum(operating_expenses) as opex_ttm,
  sum(net_income)::double / nullif(sum(revenue),0) as net_margin_ttm
from client_data.monthly
where month >= (select max(month) from client_data.monthly) - interval 11 month
```

## Trailing twelve months

<Grid cols=4>
  <BigValue data={ttm_margins} value=revenue_ttm fmt=usd0 title="Revenue (TTM)"/>
  <BigValue data={ttm_margins} value=gross_profit_ttm fmt=usd0 title="Gross Profit (TTM)"/>
  <BigValue data={ttm_margins} value=gross_margin_ttm fmt=pct1 title="Gross Margin (TTM)"/>
  <BigValue data={ttm_margins} value=net_margin_ttm fmt=pct1 title="Net Margin (TTM)"/>
</Grid>

```sql pnl
select
  month::date as month,
  revenue,
  cogs,
  revenue - cogs as gross_profit,
  (revenue - cogs)::double / nullif(revenue,0) as gross_margin,
  operating_expenses,
  net_income,
  net_income::double / nullif(revenue,0) as net_margin
from client_data.monthly
order by month desc
```

```sql gross
select
  month::date as month,
  (revenue - cogs)::double / nullif(revenue,0) as gross_margin,
  net_income::double / nullif(revenue,0) as net_margin
from client_data.monthly
order by month
```

## Margins over time

Gross margin reflects production efficiency; net margin captures profitability after operating expenses. The gap between the two lines is the share of revenue consumed by overhead.

<LineChart data={gross} x=month y={['gross_margin','net_margin']} yFmt=pct0/>

## Monthly P&amp;L statement

<DataTable data={pnl} rows=12 search=true>
  <Column id=month title="Month" fmt="mmm yyyy"/>
  <Column id=revenue title="Revenue" fmt=usd0/>
  <Column id=cogs title="COGS" fmt=usd0/>
  <Column id=gross_profit title="Gross Profit" fmt=usd0/>
  <Column id=gross_margin title="GM%" fmt=pct0 contentType=colorscale/>
  <Column id=operating_expenses title="OpEx" fmt=usd0/>
  <Column id=net_income title="Net Income" fmt=usd0/>
  <Column id=net_margin title="NM%" fmt=pct0 contentType=colorscale/>
</DataTable>

Showing the 12 most recent months — use search to filter. Full history is available in the underlying source.

<LastRefreshed/>

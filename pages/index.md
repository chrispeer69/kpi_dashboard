---
title: Financial Performance Overview
description: Executive summary of revenue, profitability, cash, and receivables.
---

```sql latest
select max(month)::date as month from client_data.monthly
```

```sql period_start
select min(month)::date as month from client_data.monthly
```

<div class="report-meta">
  <span class="report-meta__label">Prepared by Hinerman Accounting</span>
  <span class="report-meta__period">Reporting period: <Value data={period_start} column=month fmt="mmm yyyy"/> – <Value data={latest} column=month fmt="mmm yyyy"/></span>
</div>

```sql monthly_metrics
with base as (
  select
    month::date as month,
    revenue, cogs, operating_expenses, net_income, cash_balance,
    net_income::double / nullif(revenue,0) as net_margin
  from client_data.monthly
)
select
  *,
  (revenue - lag(revenue) over (order by month)) / nullif(lag(revenue) over (order by month),0) as revenue_mom_pct,
  (net_income - lag(net_income) over (order by month)) / nullif(lag(net_income) over (order by month),0) as net_income_mom_pct,
  net_margin - lag(net_margin) over (order by month) as net_margin_delta,
  (cash_balance - lag(cash_balance) over (order by month)) / nullif(lag(cash_balance) over (order by month),0) as cash_mom_pct
from base
order by month
```

```sql ttm
select
  sum(revenue) as revenue_ttm,
  sum(net_income) as net_income_ttm,
  sum(net_income)::double / nullif(sum(revenue),0) as net_margin_ttm
from client_data.monthly
where month >= (select max(month) from client_data.monthly) - interval 11 month
```

```sql yoy
select
  (cur.revenue - prior.revenue)::double / nullif(prior.revenue,0) as revenue_yoy,
  (cur.net_income - prior.net_income)::double / nullif(prior.net_income,0) as net_income_yoy
from
  (select revenue, net_income from client_data.monthly where month = (select max(month) from client_data.monthly)) cur,
  (select revenue, net_income from client_data.monthly where month = (select max(month) from client_data.monthly) - interval 12 month) prior
```

```sql top_service
select service_line, revenue
from client_data.revenue_streams
where month = (select max(month) from client_data.revenue_streams)
order by revenue desc
limit 1
```

```sql current
select revenue, net_income, cash_balance,
  net_income::double / nullif(revenue,0) as net_margin
from client_data.monthly
where month = (select max(month) from client_data.monthly)
```

<Note>

**Executive summary** — Over the trailing twelve months the business generated **<Value data={ttm} column=revenue_ttm fmt=usd0/>** in revenue at a **<Value data={ttm} column=net_margin_ttm fmt=pct1/>** net margin, delivering **<Value data={ttm} column=net_income_ttm fmt=usd0/>** of net income. Revenue is **<Value data={yoy} column=revenue_yoy fmt=pct1/>** higher year-over-year, with **<Value data={top_service} column=service_line/>** remaining the largest revenue contributor. Cash reserves closed the period at **<Value data={current} column=cash_balance fmt=usd0/>**.

</Note>

## Performance at a glance

<Grid cols=4>
  <BigValue data={monthly_metrics} value=revenue sparkline=month fmt=usd0 comparison=revenue_mom_pct comparisonFmt=pct1 comparisonTitle="vs. prior month"/>
  <BigValue data={monthly_metrics} value=net_income sparkline=month fmt=usd0 comparison=net_income_mom_pct comparisonFmt=pct1 comparisonTitle="vs. prior month"/>
  <BigValue data={monthly_metrics} value=net_margin sparkline=month fmt=pct1 comparison=net_margin_delta comparisonFmt=pct1 comparisonTitle="vs. prior month"/>
  <BigValue data={monthly_metrics} value=cash_balance sparkline=month fmt=usd0 comparison=cash_mom_pct comparisonFmt=pct1 comparisonTitle="vs. prior month"/>
</Grid>

## Revenue & profitability trend

The shaded band marks the most recent quarter. Net income is tracked against the zero line to keep profitability in clear view.

<LineChart data={monthly_metrics} x=month y={['revenue','net_income']} yFmt=usd0 labels=false>
</LineChart>

## Revenue by service line

<AreaChart data={revenue_by_service} x=month y=revenue series=service_line yFmt=usd0/>

```sql revenue_by_service
select month::date as month, service_line, revenue
from client_data.revenue_streams
order by month
```

<Grid cols=2>

<div>

### Service mix — current month

```sql service_mix_latest
select service_line, revenue
from client_data.revenue_streams
where month = (select max(month) from client_data.revenue_streams)
order by revenue desc
```

<BarChart data={service_mix_latest} x=service_line y=revenue swapXY=true yFmt=usd0 labels=true/>

</div>

<div>

### Accounts receivable aging

```sql ar
select bucket, amount from client_data.ar_aging order by sort
```

```sql ar_total
select sum(amount) as total from client_data.ar_aging
```

<BarChart data={ar} x=bucket y=amount yFmt=usd0 labels=true/>

Total outstanding: **<Value data={ar_total} column=total fmt=usd0/>**

</div>

</Grid>

## Operating expense breakdown

```sql expenses
select category, amount, prior_amount,
  (amount - prior_amount)::double / nullif(prior_amount,0) as change_pct
from client_data.expenses
order by amount desc
```

<DataTable data={expenses} totalRow=true rows=all>
  <Column id=category title="Category"/>
  <Column id=amount title="This Month" fmt=usd0/>
  <Column id=prior_amount title="Prior Month" fmt=usd0/>
  <Column id=change_pct title="Change" fmt=pct1 contentType=delta/>
</DataTable>

<Details title="About this report">

Prepared by Hinerman Accounting for client review. Questions? Contact Danielle at [Danielle@HinermanAccounting.com](mailto:Danielle@HinermanAccounting.com). Figures shown are illustrative sample data — point the `client_data` source at the client's actuals to go live. All values are in USD unless noted. See the **Profit & Loss** and **Cash & Liquidity** pages for detail.

</Details>

<LastRefreshed/>

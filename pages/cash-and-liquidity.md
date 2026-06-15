---
title: Cash & Liquidity
description: Cash position, monthly cash movement, and receivables health.
---

```sql latest
select max(month)::date as month from client_data.monthly
```

```sql period_start
select min(month)::date as month from client_data.monthly
```

<div class="report-meta">
  <span class="report-meta__label">Meridian Financial Advisors · Cash</span>
  <span class="report-meta__period">Reporting period: <Value data={period_start} column=month fmt="mmm yyyy"/> – <Value data={latest} column=month fmt="mmm yyyy"/></span>
</div>

```sql cash
select
  month::date as month,
  cash_balance,
  cash_balance - lag(cash_balance) over (order by month) as net_cash_change,
  net_income
from client_data.monthly
order by month
```

```sql cash_summary
with c as (
  select month::date as month, cash_balance,
    cash_balance - lag(cash_balance) over (order by month) as net_cash_change
  from client_data.monthly
)
select
  (select cash_balance from c order by month desc limit 1) as ending_cash,
  avg(net_cash_change) as avg_monthly_change,
  (select avg(net_cash_change) from c where month >= (select max(month) from c) - interval 5 month) as avg_change_6mo
from c
```

```sql ar_summary
select
  sum(amount) as total_ar,
  sum(case when sort >= 2 then amount else 0 end) as past_due,
  sum(case when sort >= 2 then amount else 0 end)::double / nullif(sum(amount),0) as past_due_pct
from client_data.ar_aging
```

## Liquidity at a glance

<Grid cols=3>
  <BigValue data={cash_summary} value=ending_cash fmt=usd0 title="Ending cash balance"/>
  <BigValue data={cash_summary} value=avg_change_6mo fmt=usd0 title="Avg. monthly cash change (6 mo.)"/>
  <BigValue data={ar_summary} value=total_ar fmt=usd0 title="Accounts receivable outstanding"/>
</Grid>

<Note>

Cash has grown by an average of **<Value data={cash_summary} column=avg_change_6mo fmt=usd0/>** per month over the last six months. Of **<Value data={ar_summary} column=total_ar fmt=usd0/>** in outstanding receivables, **<Value data={ar_summary} column=past_due_pct fmt=pct1/>** is past due (31+ days) — a useful early indicator of collection risk.

</Note>

## Cash balance trend

<LineChart data={cash} x=month y=cash_balance yFmt=usd0 labels=false/>

## Monthly cash movement

Bars show the net change in cash each month. Positive bars build reserves; negative bars draw them down.

<BarChart data={cash} x=month y=net_cash_change yFmt=usd0>
</BarChart>

## Receivables aging detail

```sql ar_detail
select bucket, amount,
  amount::double / nullif(sum(amount) over (),0) as share
from client_data.ar_aging
order by sort
```

<DataTable data={ar_detail} totalRow=true>
  <Column id=bucket title="Aging Bucket"/>
  <Column id=amount title="Amount" fmt=usd0/>
  <Column id=share title="Share of AR" fmt=pct1 contentType=bar/>
</DataTable>

<LastRefreshed/>

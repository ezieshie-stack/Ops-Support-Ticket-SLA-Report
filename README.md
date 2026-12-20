# Operations Support Ticket and SLA Report (Power BI)

A three-page Power BI report for an application support desk with L1, L2 and L3 analysts. It answers three questions:
are we meeting our response and resolution targets, what is driving the ticket volume, and where should we act?
Practice project on simulated data: 6,963 tickets from January to November 2026.

![SLA Overview page](docs/sla-overview.png)

**Report file:** [Ops_Support_SLA.pbix](Ops_Support_SLA.pbix). Open it in Power BI Desktop (free). There is no online
version; a [PDF export](Ops_Support_SLA.pdf) shows all three pages. The file opens with the data already loaded. To
refresh it, set the `DataFolder` parameter (Transform data, Manage Parameters) to the folder holding the four CSV
files from [data/](data/).

| Tickets | Resolution SLA met | Response SLA met | Median time to resolve | Still open |
|---|---|---|---|---|
| 6,963 | 81.9% of resolved tickets | 93.8% | 16.1 hours | 17 |

## The problem

A support desk takes tickets from business teams (fund accounting, custody, client service and others) about the
systems they use: a fund accounting platform, a reconciliation tool, client reporting, data feeds. L1 analysts take
every ticket first, L2 handles harder problems and L3 the deepest technical ones. Each priority has a target time to
respond and to resolve. The manager needs to know whether the desk meets those targets, what drives the volume, and
where training, self-service or a fix at the source would help most.

## What I did

1. **Cleaned the data in Power Query.**
   - Split the priority field ("3 - Medium") and rebuilt it as "P3", so it matches the SLA targets table.
   - Trimmed trailing spaces from 60 category values, which would otherwise split one category into two.
   - Removed 9 duplicate tickets (6,972 to 6,963).
   - Unpivoted the satisfaction file, which had one column per month, into one row per team per month.
   - Added plain date columns for opened and resolved, so both can link to the date table.
2. **Built the model.** A DAX date table marked as the date table, plus SLA targets, staff and satisfaction tables.
   Tickets link to the date table twice: by opened date (active) and by resolved date (inactive). A measure switches
   the second one on with USERELATIONSHIP, so the report can compare tickets opened and closed each month.
3. **Wrote the logic in DAX.** Calculated columns work out each ticket's hours to respond and resolve, fetch its
   targets with RELATED, and flag whether each target was met. Measures give the SLA rates, median and average
   resolve time, reopen rate and L1 resolution rate.
4. **Built three pages.**
   - **SLA Overview:** headline cards, resolution SLA by month against an 85% line, and tickets opened vs
     resolved each month. The 85% line is an illustrative benchmark typed into the chart, not a contracted target;
     the targets the SLA rates are measured against are the per-priority hours in sla_targets.csv.
   - **Drivers:** a heat map of SLA by application and priority, resolution SLA by support level, tickets by
     category, how long tickets take, and satisfaction by team.
   - **Application detail:** a drill-through page. Right-click any application to see its analysts, its open
     tickets, its categories and its resolve times.

![Drivers page](docs/drivers.png)

## The result

| Finding | Evidence |
|---|---|
| Responding is fast; finishing is where the desk slips | 93.8% of tickets got a first response on time, but 81.9% of resolved tickets met the resolution target |
| June was the worst month by far | Resolution SLA fell to 69.9% (81% to 86% in every other month). 442 tickets arrived from 15 to 26 June, mostly application errors (117), batch job failures (110) and data feed delays (91). Reopens were 5.9% in June, against 4.6% across the other ten months combined, though February was as high at 6.0%. Satisfaction dropped for all three teams |
| P2 is the weak spot, not P1 | P2 (high) met its target 67.5% of the time, against 78.6% for P1, 80.4% for P3 and 86.5% for P4 |
| Escalated tickets miss the target most | Tickets resolved at L1 met it 95.0% of the time, at L2 72.8%, at L3 42.2% |
| One in five tickets is a how-to question | 1,363 of 6,963 (19.6%), the largest category |
| The desk keeps up overall | Each month roughly as many tickets are resolved as are opened, so there is no growing backlog |

A June pattern like this is what a desk might see after a platform upgrade. What I would suggest: extra cover
(hypercare) after releases, a knowledge base and short guides for the how-to questions, and a review of why L3
tickets take so long, starting with the hand-off from L2.

![Application detail page, drilled to Fund Accounting Platform](docs/application-detail.png)

## Data

Simulated with a Python script. All applications, teams, analysts and figures are fictional.

| File | One row is | Rows |
|---|---|---|
| tickets.csv | One ticket: opened, first response and resolved times, priority, category, application, requesting team, channel, level that resolved it, analyst, reopened, status | 6,972 raw, 6,963 after cleaning |
| sla_targets.csv | One priority with its response and resolve targets (P1 0.5 h / 4 h, P2 1 h / 8 h, P3 4 h / 24 h, P4 8 h / 72 h) | 4 |
| staff.csv | One analyst and their support level | 12 |
| csat_monthly_wide.csv | One team, with a satisfaction score (out of 5) for each month | 3 |

SLA hours are calendar hours. Many desks count business hours only; that would change the rates.

## My role

I built the whole report myself in Power BI Desktop: the Power Query cleaning, the model, the DAX and the pages. I
checked every headline number against the source data.

## Technical detail

- **Power Query:** split column, add prefix, trim, remove duplicates, unpivot, change type with locale, date-only
  columns.
- **Model:** date table (DAX CALENDAR with ADDCOLUMNS), 5 relationships, one of them inactive (role-playing date).
- **Calculated columns (7):** Resolve Hours, Response Hours, Resolve Target, Response Target, Resolve SLA Met,
  Response SLA Met, Age Band.
- **Measures (13):** Tickets, Resolved Tickets, Open Tickets, Resolution SLA %, Response SLA %, Avg Resolve Hours,
  Median Resolve Hours, Reopen Rate, L1 Resolution Rate, Avg CSAT, Resolved (by resolved date), Analyst Rank, and
  Tickets (card), a display measure that formats the ticket count for the card.
- **Report features:** constant target line, conditional-format heat map, drill-through with a back button.

Two examples:

```
Resolution SLA % = DIVIDE ( SUM ( tickets[Resolve SLA Met] ), [Resolved Tickets] )

Resolved (by resolved date) =
CALCULATE ( [Resolved Tickets], USERELATIONSHIP ( 'Date'[Date], tickets[ResolvedDate] ) )
```

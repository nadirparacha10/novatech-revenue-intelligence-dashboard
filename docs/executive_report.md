---
title: "Revenue Intelligence Dashboard: Findings and Recommendations"
---

**To:** Sarah Chen, VP of Revenue, NovaTech Solutions  
**From:** Nadir Paracha, BI Analyst  
**Date:** December 5, 2026  
**Dashboard:** NovaTech Revenue Intelligence Dashboard (Nadir), in Amazon Quick

## The short version

You now have one dashboard instead of three tools. It connects marketing, sales and support through `account_id`, so you can follow an account from campaign to deal to support ticket. Three findings need action:

1. **None of the six campaigns pays for itself.** We spent $12.36M and attributed $1.13M in revenue (ROI −90.9%).
2. **Lost deals are a qualification problem, not a price problem.** "No Decision Made" and "Poor Product Fit" cause 47% of losses. Budget accounts for only 17%.
3. **Our biggest customer is also our noisiest.** YieldMax Software filed 334 tickets (63 negative) and holds $40,722 in won revenue. Critical tickets are fixed no faster than low-priority ones.

## How I built it (data strategy)

- **Checked the data before charting it.** I loaded the three files into SPICE (499 deals, 2,240 leads, 3,000 tickets), fixed the data types (dates, timestamps, 0/1 flags) and confirmed six baseline counts against the raw files. All six matched (see the verification log). I also logged four data quality issues: 3 reused deal IDs, 4 reused ticket IDs, 59 blank sentiment values the data dictionary does not mention, and 204 tickets from accounts that are not in the CRM.
- **Added the calculations you asked about:** days to close, campaign ROI, resolution days, win rate, response rate and average won deal size.
- **Joined the data with support as the anchor table.** The unified dataset is Support LEFT JOIN Marketing LEFT JOIN CRM on `account_id`, so every ticket is kept, including tickets for accounts with no deal. A join like this repeats each ticket once per lead and per deal, so I count unique tickets and divide deal value by that repetition. The account table therefore shows the true figures (YieldMax: 334 tickets, $40,722).

## Design choices

- **One sheet per question you asked:** Marketing Funnel, Sales Pipeline and Customer Health. Each opens with KPI cards, then charts that explain them.
- **Filters on every sheet** match your brief: channel, segment, campaign and date for marketing; region, manager and product for sales; priority and product area for support.
- **One-click drill-down:** clicking a bar in Leads by Channel filters the whole Marketing sheet.
- **Navigation:** right-click an at-risk account and choose "Go to Sales Pipeline" to see its deals.
- **Customer Health KPIs use the support data directly.** Only the at-risk table uses the joined data, so the joined rows do not inflate the headline numbers.
- **Five annotations** state the number, what it means and what to do.

## Insights and recommended actions

| Finding | What it means | Recommended action |
|---|---|---|
| Campaign ROI is −90.9%. NovaEdge Awareness returns 2 cents per dollar (−97.7%); NovaPulse Launch is the least bad (−83.7%). | Marketing spend is not being recovered, at least not in attributed revenue. | Pause NovaEdge Awareness, cap the other five campaigns, and move budget toward the channels with the best response rates. First, check whether attribution misses deals that close later in the CRM. |
| Direct Mail responds at 53% and Paid Social at 40%; Email is lowest at 8.7%. Partner Referral is our largest channel (807 leads, 34%). | Email gets a lot of leads but little engagement. | Rework Email targeting and content before the next send. Test shifting part of that budget to Direct Mail. |
| Win rate is 63% (315 of 499, $707,201 won). Central wins 70%; East and West about 58–59%. Of 184 losses, 43 are "No Decision Made" and 43 "Poor Product Fit". | Too many unqualified or undecided deals reach the proposal stage. | Add a product-fit check before proposals and a 30-day follow-up plan for stalled deals. Share Central's practices with East and West. |
| The top 10 accounts by tickets file 50% of all tickets but hold only 22% of won revenue. YieldMax leads both. 23% of all tickets are negative. | Support load is concentrated, and some of our best accounts are at risk. | Assign a named customer success owner to the top 5 accounts this month and review their open issues weekly. |
| Critical tickets take 2.34 days on average, low-priority 2.45 days. | Priority is not changing how fast we respond. | Set a same-day target for critical tickets and route them to an escalation queue. |

## What the Topic changed in Quick's answers

I asked Quick the same questions before and after creating a Topic. The Topic includes a business glossary, table relationships on `account_id`, and a note that money fields are in USD.

- **Before:** Quick had to guess what "conversion" meant. It averaged deal size over all deals, including Lost deals stored as $0 (Enterprise $1,589), and it wasn't sure whether values were in dollars or thousands.
- **After:** Quick used our definitions and said so. It reported conversion as `campaign_response`, average deal size over Won deals (Enterprise $2,515, consistent with the $2,245 KPI), and joined support and CRM correctly for the top-10 accounts question.
- **A lesson from my own mistake:** my first definition of resolution time ("days between dates") made Quick count whole days (1.79 vs. 1.97). After I pointed it to the exact `resolution_days` field, it matched the dashboard (2.34 vs. 2.45). Definitions need to be precise.

## Where AI agreed and disagreed with the dashboard

- **Agreed** on all five exploration questions once the Topic was final: best channel, deal size by tier, resolution by priority, top 10 accounts with revenue, and campaigns losing money.
- **Disagreed** only when the definition was vague: conversion and deal size before the Topic, and resolution time under my first wording.
- **My recommendation:** use the dashboard as the source of record for Monday meetings. Use Quick for follow-up questions, and check new kinds of questions against the dashboard the first time.

*Caveat:* small groups (50 critical tickets; under 30 won deals each for Small and Medium companies) make some averages less reliable.

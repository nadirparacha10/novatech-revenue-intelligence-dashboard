# NovaTech Q Exploration Log

**Student Name:** Nadir Paracha
**Date:** December 5, 2026
**Tool:** Amazon Quick Chat, scoped to the Topic **NovaTech Revenue Intelligence (Nadir)** (3 datasets: marketing, CRM, support; linked on `account_id`)

All answers were cross-checked against the published dashboard **NovaTech Revenue Intelligence Dashboard (Nadir)** and against my own pandas recount of the raw CSVs. Screenshots are in [`screenshots/04_quick_chat_topic/`](../screenshots/04_quick_chat_topic/).

## Q Exploration Questions

| # | Question Asked | Q's Answer (summarize) | Dashboard Visual Used to Cross-Check | Dashboard Shows | Match? | Notes |
|---|---|---|---|---|---|---|
| 1 | Which campaign channel has the highest conversion rate? | Direct Mail, 53.0% (79 of 149 leads responded). Then Paid Social 40.3%, Partner Referral 34.3%, Organic Search 14.5%, Email 8.7%. | Marketing Funnel: Response Rate by Channel (plus Leads by Channel and Funnel Stage) | Direct Mail ≈ 0.53, Paid Social ≈ 0.40, Partner Referral ≈ 0.34, Organic Search ≈ 0.15, Email ≈ 0.09 | Yes | Before the Topic, Q had to guess what "conversion" meant and showed two definitions. After the Topic it used the glossary definition (`campaign_response = 1`) and said so. Screenshots 01 and 07. |
| 2 | What is the average deal size by company size? | Won deals only: Enterprise $2,515 (127 deals), Small $2,230 (26), Large $2,042 (133), Medium $2,007 (29). | Sales Pipeline: Avg Won Deal Size KPI and Won Revenue by Product and Company Size | KPI $2,245.08 = the weighted average of Q's four tiers (707,201 ÷ 315 won deals). Enterprise has the largest won revenue. | Yes | Before the Topic, Q averaged all 499 deals, including Lost deals stored as $0 (Enterprise $1,589, Large $1,257), and was unsure whether values were in dollars or thousands. The Topic fixed both. Screenshots 02 and 08. |
| 3 | What is the average resolution time for critical vs. low-priority tickets? | Final (Topic v3): critical 2.34 days, low 2.45 days; medium and high 2.40. Critical is only ~2.8 hours faster. | Customer Health: Avg Resolution Days by Priority and the Avg Resolution Time KPI (2.42) | All four priorities between ~2.3 and ~2.5 days; overall 2.42 | Yes (after fix) | Topic v2 made this worse: my glossary said "days between created and resolved date", so Q counted whole calendar days and returned 1.79 vs 1.97. I changed the definition to "use `resolution_days`, fractional days", republished as v3, and Q then matched the dashboard. Screenshots 03, 09, 12. |
| 4 | What are the top 10 accounts by support ticket volume, and what is their total deal revenue? | YieldMax 334 tickets / $40,722; TrueNorth 180 / $16,747; LionGate 176 / $16,275; AlphaCore 171 / $14,874; RedCedar 142 / $15,780; UltraLink 140 / $7,950; MapleCrest 109 / $6,006; HavenCrest 90 / $13,789; PineRidge 89 / $13,592; LakeView 83 / $8,974. | Customer Health: At-Risk Accounts table (unified joined dataset) | Same 10 accounts, same ticket counts and same deal values | Yes | Cross-dataset question. Q joined support and CRM through the Topic relationship and, following the glossary, totalled tickets and deals per account before combining, so nothing was double counted. A naive sum over the joined table would inflate revenue (the fan-out problem I fixed in the dashboard with `Account Deal Value`). Screenshot 10. |
| 5 | Are there any campaigns where we spent more than we earned back? | Yes, all 6. ROI from −83.7% (NovaPulse Launch) to −97.7% (NovaEdge Awareness). Biggest dollar loss: Digital Retarget, −$2.23M. | Marketing Funnel: Campaign Spend vs. Revenue Attributed and ROI by Campaign | Every spend bar is far above its revenue bar; all ROI bars between about −0.84 and −0.98 | Yes | Q also flagged that spend is ~10× revenue everywhere and suggested checking whether attribution misses revenue that closes later in the CRM, a fair caveat I added to the report. Screenshot 11. |

## Reflection

**Where Q agreed with the dashboard.** After the Topic was in place, all five answers matched the dashboard and my pandas recount, including the cross-dataset question (Q4), which is the hardest to get right because of the join fan-out.

**Where Q disagreed or struggled, and why.**
- *Ambiguous business terms.* Without the Topic, "conversion rate" and "deal size" had more than one valid reading, so Q hedged (Q1) or picked the less useful one (Q2 averaged in $0 Lost deals). The glossary in the Topic removed that guesswork.
- *My own Topic instruction caused a regression.* Writing "days between created and resolved date" led Q to count whole calendar days (critical 1.79 vs. dashboard 2.34). The lesson: a semantic layer is only as precise as its definitions. Pointing Q at the exact field (`resolution_days`) fixed it.
- *Units and scope.* Before the Topic, Q could not tell whether `deal_value` was in dollars or thousands. The Topic description states that all money fields are USD.

**When to use Q vs. the dashboard.** The dashboard is the system of record for the KPIs Sarah reviews every week: the definitions are fixed, the numbers are consistent and it is easy to filter. Q is better for one-off follow-up questions the dashboard was not built for (for example "revenue per ticket for the top accounts"), as long as the Topic defines the business terms and someone checks the first answer against the dashboard.

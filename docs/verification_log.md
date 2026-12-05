# NovaTech Data Verification Log

**Student Name:** Nadir Paracha
**Date:** 2026-12-04

## Instructions

Query each pre-indexed knowledge base using Quick Chat. For each question, record the expected answer (from the data dictionary), Q's actual response, and whether they match. Minimum 6 entries (2 per data knowledge base).

## Method

Each question was asked in Quick Chat with the chat scoped to the matching dataset (opened from that dataset's page with the Chat button). No separate knowledge base objects were visible in my workspace under Spaces or More, so the three NovaTech datasets served as the CRM, Marketing and Support knowledge bases. Only the question text was entered, with no expected values in the prompt. Expected answers come from the NovaTech Data Dictionary.

## Verification Log

| # | Knowledge Base | Question Asked | Expected Answer | Q's Actual Answer | Match? | Notes |
|---|----------------|---------------|-----------------|-------------------|--------|-------|
| 1 | NovaTech CRM Deals (novatech_crm_deals.csv) | How many deals are in the CRM deals data? | 499 rows (Data Dictionary); 496 unique opportunity IDs | "496 unique deals, counted by distinct opportunity_id." Also stated the file has 499 rows, so 3 deal IDs appear twice. | Yes | Q headlined the distinct-ID count and also reported the 499 rows. See Finding 1. |
| 2 | NovaTech CRM Deals (novatech_crm_deals.csv) | How many deals were won and how many were lost? | Won: 315, Lost: 184 | "315 deals won and 184 lost." Noted these add up to 499 rows, not 496 unique deals, because 3 IDs (OPP-82512, OPP-44760, OPP-98039) appear once as Won and once as Lost. | Yes | Q's list of three IDs matches the repeated IDs I found in the raw CSV. |
| 3 | NovaTech Marketing Campaigns (novatech_marketing_campaigns.csv) | How many marketing leads are there, and how many responded to a campaign? | 2,240 leads; 609 responded (27.2%) | "2,240 marketing leads. 609 of them responded to a campaign, about 27.2%." A lead counts as responded when campaign_response = 1. | Yes | |
| 4 | NovaTech Marketing Campaigns (novatech_marketing_campaigns.csv) | How many leads have a missing annual income? | 24 leads (1.1%) | "24 leads have no annual income recorded, about 1.1% of the 2,240 leads." Averages should use the other 2,216 leads. | Yes | Known null count from the Data Dictionary. |
| 5 | NovaTech Support Tickets (novatech_support_tickets.csv) | How many support tickets are there, and how many have no resolved date? | 3,000 rows; 59 unresolved | "3,000 support tickets, and 59 of them have no resolved date (about 2%)." Also reported only 2,996 distinct ticket IDs. | Yes | The Is Resolved flag also showed 59 open tickets. See Finding 2. |
| 6 | NovaTech Support Tickets (novatech_support_tickets.csv) | How many tickets are critical priority? | 50 (low 1,500, medium 1,050, high 400, critical 50) | "50 tickets are critical priority, about 1.7% of the 3,000 tickets." Full breakdown: Critical 50, High 400, Medium 1,050, Low 1,500. | Yes | The 50 critical tickets all have distinct IDs, so the repeated ticket IDs do not affect this count. |

## Cross-Check

Pick one fact from above and confirm it independently in the QuickSight dataset preview.

- **Fact verified:** CRM deals row count
- **Chat said:** 499 rows in the file, 496 unique opportunity IDs
- **QuickSight shows:** 499 rows imported (100% success) on the novatech_crm_deals.csv dataset summary page
- **Consistent?** Yes. The row count matches. The 496 figure is a distinct count of opportunity_id, which the raw CSV also confirms.

## Data Quality Findings

These were found by profiling the starter CSV files directly, and they were compared with the Data Dictionary and with Quick Chat's answers.

1. **CRM: 499 rows but only 496 unique opportunity IDs.** Three IDs (OPP-44760, OPP-82512, OPP-98039) each appear twice, on two different accounts, once as Won and once as Lost. These look like ID collisions between separate deals, not one deal marked both Won and Lost. Counting rows gives 499 deals; counting distinct opportunity IDs gives 496. Quick Chat independently listed the same three IDs.
2. **Support: 3,000 rows but only 2,996 unique ticket IDs.** Four IDs (TKT-284055, TKT-634299, TKT-679459, TKT-946331) each appear twice, on different accounts. The Data Dictionary describes `ticket_id` as unique. Quick Chat also reported 2,996 distinct ticket IDs.
3. **Support: `customer_sentiment` has 59 blank values.** The Data Dictionary says this field has no nulls. These 59 rows are different from the 59 tickets with no resolved date; the two groups do not overlap.
4. **Orphan accounts are intentional.** Marketing has 150 rows and Support has 204 rows with account IDs ACCT-101 to ACCT-115, which do not exist in CRM. A join anchored on CRM will drop them.

# NovaTech Revenue Intelligence Dashboard

A Business Intelligence project built with **Amazon Quick** (Amazon QuickSight) as part of the **Udacity Future AWS Agentic AI Business Professional** Nanodegree (AWS AI & ML Scholars program).

**Author:** Nadir Paracha

> **Status:** Complete. Published dashboard (3 sheets), Quick Chat Topic with before/after comparison, Q Exploration Log, and executive report.
>
> **Start here:** [Executive report (PDF)](docs/executive_report.pdf) · [Dashboard, all 3 sheets (PDF)](docs/dashboard_all_sheets.pdf) · [Q Exploration Log](docs/q_exploration_log.md)


## Rubric evidence (quick links for reviewers)

| Rubric item | Where to find it |
|---|---|
| All four datasets (three source + one unified) saved to SPICE | [`02_data_prep/14_all_four_datasets_in_spice_including_unified.png`](screenshots/02_data_prep/14_all_four_datasets_in_spice_including_unified.png), [`15_ingestion_type_spice_all_four_datasets.png`](screenshots/02_data_prep/15_ingestion_type_spice_all_four_datasets.png), [`13_unified_spice_import.png`](screenshots/02_data_prep/13_unified_spice_import.png) (65,448 rows imported to SPICE) |
| Data type corrections, calculated fields, join diagram and configuration, anchor table and join type | [`screenshots/02_data_prep/`](screenshots/02_data_prep/) and the *Join design* section below |
| Verification log (6+ entries, all three datasets) | [`docs/verification_log.md`](docs/verification_log.md), [`screenshots/01_verification/`](screenshots/01_verification/) |
| Dashboard: 3 sheets, KPIs, filters, filter action, navigation action, PDF | [`screenshots/03_dashboard/`](screenshots/03_dashboard/), [`docs/dashboard_all_sheets.pdf`](docs/dashboard_all_sheets.pdf) |
| **Topic setup** | [`screenshots/05_topic_setup/`](screenshots/05_topic_setup/): 11 step-by-step screenshots (create, datasets, custom instructions, relationships, publish, chat scoped to the Topic) |
| Baseline and post-Topic answers (same 3 questions) | [`screenshots/04_quick_chat_topic/`](screenshots/04_quick_chat_topic/) files 01–03 (before) and 07–09, 12 (after) |
| Q Exploration Log (5 entries, incl. cross-dataset) | [`docs/q_exploration_log.md`](docs/q_exploration_log.md) |
| Annotations, executive summary, executive report | [`screenshots/03_dashboard/`](screenshots/03_dashboard/), [`docs/dashboard_executive_summary.md`](docs/dashboard_executive_summary.md), [`docs/executive_report.pdf`](docs/executive_report.pdf) |

---

## The business problem

NovaTech Solutions is a mid-size B2B SaaS company. Its revenue data sits in three systems that don't talk to each other:

- **CRM**: deals, sales reps, products, and win/loss outcomes
- **Marketing platform**: campaigns, channels, spend, and attributed revenue
- **Support system**: tickets, priorities, resolution times, and customer sentiment

Every Monday the revenue team copies numbers from all three tools into a slide deck, and they still can't answer cross-system questions such as *"Are our highest-value customers also the ones filing the most support tickets?"*

The VP of Revenue, Sarah Chen, asked for one interactive dashboard that connects marketing, sales, and support for the same accounts, plus plain-English querying through Quick Chat.

## Approach

1. **Verify the data.** Queried each dataset in Quick Chat and compared the answers with the Data Dictionary.
2. **Prepare the data.** Uploaded the three CSV files to SPICE, corrected data types, and added calculated fields with business logic.
3. **Unify the data.** Joined all three sources on `account_id` into one account-level dataset.
4. **Build the dashboard.** Three sheets: Marketing Funnel, Sales Pipeline, and Customer Health.
5. **Enable natural-language questions.** Configured a Quick Chat Topic and measured how it changed answer quality.
6. **Communicate the findings.** Annotated the dashboard and wrote an executive report for the VP of Revenue.

## Data preparation

| Dataset | Rows | Columns | Notes |
|---|---|---|---|
| CRM Deals | 499 | 21 | 20 source columns + `days_to_close` |
| Marketing Campaigns | 2,240 | 21 | 20 source columns + `campaign_roi` |
| Support Tickets | 3,000 | 21 | 20 source columns + `resolution_days` |
| **NovaTech Unified (Nadir)** | **65,448** | **63** | All three sources joined on `account_id`; saved to **SPICE** (see screenshots 13–15) |

**Data type corrections:** Date fields were converted from text to Date/Datetime (including the timestamp format `yyyy-MM-dd HH:mm:ss` for ticket resolution), and money and count fields were converted to Decimal or Integer. `deal_value`, `campaign_spend`, and `revenue_attributed` were set to Decimal so cents are not lost.

**Calculated fields:**

| Field | Dataset | Business question it answers |
|---|---|---|
| `days_to_close` | CRM | How long does it take to close a deal? |
| `campaign_roi` | Marketing | Is each campaign paying for itself? (revenue minus spend, divided by spend) |
| `resolution_days` | Support | How long do customers wait for a fix? (measured in hours, divided by 24) |

**Join design:**

- **Anchor table:** Support Tickets
- **Join type:** Left join, twice (Support → Marketing, then → CRM), on `account_id`
- **Why:** Anchoring on support keeps all 3,000 tickets, including the 204 tickets from accounts that don't exist in the CRM. Customer health is the view nobody tracks today, so losing tickets would hide risk.
- **Fan-out:** Each ticket repeats once for every marketing lead and deal on the same account, which is why the unified dataset has 65,448 rows. Visuals built on it use distinct counts (for example, distinct `ticket_id`) so totals aren't inflated.

## Dashboard

**NovaTech Revenue Intelligence Dashboard (Nadir)**, published from the analysis *NovaTech Revenue Intelligence (Nadir)*.

| Sheet | KPI cards | Visuals | Filters |
|---|---|---|---|
| Marketing Funnel | Total Leads (2,240), Response Rate (27.19%), Overall Campaign ROI (−90.88%), Total Campaign Spend ($12.36M) | Leads by Channel and Funnel Stage; Response Rate by Channel; Campaign Spend vs. Revenue Attributed; ROI by Campaign | campaign_channel, customer_segment, campaign_name, campaign_date |
| Sales Pipeline | Closed-Won Revenue ($707,201), Win Rate (63.13%), Avg Won Deal Size ($2,245.08), Avg Days to Close (66.76) | Win Rate by Sales Region; Won Revenue by Product and Company Size; Primary Loss Reasons; Avg Days to Close by Month | sales_region, sales_manager, product_category |
| Customer Health | Total Support Tickets (3,000), Avg Resolution Time (2.42 days) | Avg Resolution Days by Priority; Tickets by Product Area and Sentiment; **At-Risk Accounts table built on the unified (joined) dataset** | priority, product_area (also applied across datasets) |

**Interactivity:** one click on a bar in *Leads by Channel and Funnel Stage* filters every visual on the Marketing sheet; right-clicking an account in the At-Risk table offers **Go to Sales Pipeline** (navigation action).

**Analysis calculated fields:** `Campaign ROI (Total)`, `Response Rate`, `Win Rate`, `Avg Won Deal Size`, `Unique Tickets`, `Negative Tickets`, and `Account Deal Value` (deal value per account corrected for join fan-out: `sum(deal_value) / (distinct tickets × distinct leads)`).

**Annotations (5):** each states a number, what it means and an action. Examples: all six campaigns lose money (ROI −90.9%), so pause NovaEdge Awareness; 47% of lost deals are "No Decision" or "Poor Fit", so add a product-fit check; YieldMax files 334 tickets and holds $40,722, so assign a customer success owner.

## Quick Chat Topic

**Setup screenshots:** [`screenshots/05_topic_setup/`](screenshots/05_topic_setup/).

Topic **NovaTech Revenue Intelligence (Nadir)** contains the three source datasets, with relationships on `account_id` (support → CRM, marketing → CRM) and custom instructions that act as a business glossary: what *conversion*, *deal size*, *win rate*, *ROI* and *resolution time* mean, units (USD), and a rule to aggregate per account before combining datasets.

| Question | Before the Topic | After the Topic |
|---|---|---|
| Highest-converting channel | Right answer (Direct Mail 53%), but had to guess the definition and showed two | Uses the glossary definition (`campaign_response`) and says so |
| Average deal size by company size | Averaged all deals including $0 Lost deals (Enterprise $1,589); unsure of units | Won deals only (Enterprise $2,515), consistent with the $2,245 KPI |
| Resolution time, critical vs. low | 2.34 vs. 2.45 days | v2: 1.79 vs. 1.97 (my wording made Q count whole days). v3 fix: 2.34 vs. 2.45, matching the dashboard |

The cross-dataset question (top 10 accounts by tickets with won revenue) matched the dashboard's At-Risk table exactly. See the [Q Exploration Log](docs/q_exploration_log.md).

## Data quality findings

Found by profiling the source files and confirmed with Quick Chat (details in the [verification log](docs/verification_log.md)):

1. **Reused deal IDs.** The CRM has 499 rows but only 496 unique opportunity IDs. Three IDs each appear on two different accounts, once as Won and once as Lost.
2. **Reused ticket IDs.** Support has 3,000 rows but only 2,996 unique ticket IDs.
3. **Undocumented blanks.** `customer_sentiment` has 59 blank values, although the Data Dictionary says it has none.
4. **Orphan accounts.** 150 marketing rows and 204 support rows belong to accounts (ACCT-101 to ACCT-115) that are not in the CRM. This is intentional in the data.

All six verification questions matched the Data Dictionary.

## Repository contents

| Path | What's in it |
|---|---|
| [`docs/executive_report.pdf`](docs/executive_report.pdf) ([source](docs/executive_report.md)) | 2-page executive report for Sarah Chen: data strategy, design, Topic effect, insights and actions |
| [`docs/dashboard_all_sheets.pdf`](docs/dashboard_all_sheets.pdf) | All 3 dashboard sheets, one per page |
| [`docs/dashboard_executive_summary.md`](docs/dashboard_executive_summary.md) | Executive summary auto-generated by Amazon Quick from the published dashboard |
| [`docs/q_exploration_log.md`](docs/q_exploration_log.md) | 5 Quick Chat questions (including a cross-dataset one) checked against the dashboard |
| [`docs/verification_log.md`](docs/verification_log.md) | Data verification log: questions, expected answers, Quick Chat answers, and match results |
| [`screenshots/`](screenshots/) | Screenshots of each step, organized by phase ([index](screenshots/README.md)) |

## Tools

Amazon Quick (QuickSight), SPICE, Quick Chat, Quick data preparation (no-code joins and calculated fields)

## Acknowledgments

Built in Amazon Quick using the Udacity starter data. I used an AI assistant (Claude) to help with data profiling scripts, building steps in Quick, documentation, and drafting the report. I directed the work and reviewed every figure against the source data.

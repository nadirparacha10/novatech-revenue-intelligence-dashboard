# NovaTech Revenue Intelligence Dashboard

A Business Intelligence project built with **Amazon Quick** (Amazon QuickSight) as part of the **Udacity Future AWS Agentic AI Business Professional** Nanodegree (AWS AI & ML Scholars program).

**Author:** Nadir Paracha

> **Status:** Data preparation is complete. The dashboard, Quick Chat Topic, and executive report are in progress, and this README will be updated as each part is finished.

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
4. **Build the dashboard.** Three sheets: Marketing Funnel, Sales Pipeline, and Customer Health. *(in progress)*
5. **Enable natural-language questions.** Configured a Quick Chat Topic and measured how it changed answer quality. *(in progress)*
6. **Communicate the findings.** Annotated the dashboard and wrote an executive report for the VP of Revenue. *(in progress)*

## Data preparation

| Dataset | Rows | Columns | Notes |
|---|---|---|---|
| CRM Deals | 499 | 21 | 20 source columns + `days_to_close` |
| Marketing Campaigns | 2,240 | 21 | 20 source columns + `campaign_roi` |
| Support Tickets | 3,000 | 21 | 20 source columns + `resolution_days` |
| **NovaTech Unified (Nadir)** | **65,448** | **63** | All three sources joined on `account_id` |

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
| [`docs/verification_log.md`](docs/verification_log.md) | Data verification log: questions, expected answers, Quick Chat answers, and match results |
| [`screenshots/`](screenshots/) | Screenshots of each step, organized by phase |

*Coming next: the Q Exploration Log, the dashboard PDF export, the before/after Topic comparison, and the executive report.*

## Tools

Amazon Quick (QuickSight), SPICE, Quick Chat, Quick data preparation (no-code joins and calculated fields)

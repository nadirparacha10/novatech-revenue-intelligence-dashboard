# Screenshots

Screenshots are grouped by project phase. File names start with a number so they sort in the order the work was done.

## 01_verification

Quick Chat answers used in the [verification log](../docs/verification_log.md).

| File | Shows |
|---|---|
| `crm_q1_deal_count.png` | CRM deal count (499 rows, 496 unique IDs) |
| `crm_q2_won_lost.png` | Won/Lost split (315/184) and the three reused IDs |
| `mkt_q3_leads_response.png` | 2,240 leads, 609 responded |
| `mkt_q4_missing_income.png` | 24 leads with missing income |
| `sup_q5_tickets_unresolved.png` | 3,000 tickets, 59 unresolved |
| `sup_q6_critical.png` | 50 critical tickets |

## 02_data_prep

| File | Shows |
|---|---|
| `01_crm_data_type_changes.png` | CRM data type corrections |
| `02_crm_calc_days_to_close.png` | `days_to_close` calculated field |
| `03_crm_spice_import.png` | CRM in SPICE: 499 rows, 21 columns |
| `04_mkt_data_type_changes.png` | Marketing data type corrections |
| `05_mkt_calc_campaign_roi.png` | `campaign_roi` calculated field |
| `06_mkt_spice_import.png` | Marketing in SPICE: 2,240 rows, 21 columns |
| `07_sup_data_type_changes.png` | Support data type corrections |
| `07b_sup_resolved_date_format.png` | Timestamp format `yyyy-MM-dd HH:mm:ss` for `ticket_resolved_date` |
| `08_sup_calc_resolution_days.png` | `resolution_days` calculated field |
| `09_sup_spice_import.png` | Support in SPICE: 3,000 rows, 21 columns |
| `10_my_datasets_list.png` | All datasets in SPICE |
| `11_join1_config_support_marketing.png` | Join 1: Support left join Marketing on `account_id` |
| `12_join2_config_crm.png` | Join diagram and Join 2: left join CRM on `account_id` |
| `13_unified_spice_import.png` | Unified dataset in SPICE: 65,448 rows, 63 columns |

## 03_dashboard

Published dashboard: **NovaTech Revenue Intelligence Dashboard (Nadir)**. Each full-sheet image is stitched from scrolled screenshots, and the annotations (INSIGHT / ACTION text boxes) sit at the bottom of each sheet.

| File | Shows |
|---|---|
| `01_marketing_funnel_full.png` | Marketing Funnel: 4 KPIs, 4 charts, 4 filter controls, 2 annotations |
| `02_sales_pipeline_full.png` | Sales Pipeline: 4 KPIs, 4 charts, 3 filter controls, 1 annotation |
| `03_customer_health_full.png` | Customer Health: 2 KPIs, 2 charts, the at-risk accounts table from the unified (joined) dataset, 2 filter controls, 2 annotations |
| `04_click_to_filter_email_lead.png` | Filter action: one click on the Email / Lead bar filters every visual on the sheet (KPIs drop to 134 leads) |
| `05_filter_control_priority_critical.png` | Filter control: priority = critical gives 50 tickets, and the filter also applies to the joined table |
| `06a_navigation_action_menu.png` | Navigation action: right-click a row in the at-risk table to see "Go to Sales Pipeline" |
| `06b_navigation_action_lands_on_sales_pipeline.png` | Result of the navigation action: the Sales Pipeline sheet |

## Coming next

- `04_quick_chat_topic/`: baseline answers, Topic setup, and answers after the Topic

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

## Coming next

- `03_dashboard/`: each dashboard sheet, filters, click-to-filter, and navigation actions
- `04_quick_chat_topic/`: baseline answers, Topic setup, and answers after the Topic
- `05_annotations/`: annotated dashboard sheets

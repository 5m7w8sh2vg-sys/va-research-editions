# edition-2026-12-10-r11
Previous edition: edition-2026-12-09-r10

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-11-27 to 2026-12-10 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-11-27 to 2026-12-10 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-11-27 to 2026-12-10 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 8, "parsed": 183, "partial": 7, "unsupported": 155}, "unavailable": 170, "versions": 353} |
| usaspending_watch | partial | 2026-09-12 to 2026-12-10 (UTC) | ['VA market (action_date 2026-09-26 to 2026-10-09): page 12: search/spending_by_transaction/ connection or response failed.', 'CONT_AWD_36C24126F0104_3600_36C10X24D0007_3600: awards/CONT_AWD_36C24126F0104_3600_36C10X24D0007_3600/ connection or response failed.', 'CONT_AWD_36C24426N0665_3600_36C10X24D0007_3600: awards/CONT_AWD_36C24426N0665_3600_36C10X24D0007_3600/ connection or response failed.', 'CONT_AWD_36C24424N1169_3600_36C10X24D0008_3600: page 1: transactions/ connection or response failed.', 'CONT_AWD_36C10X26N0212_3600_36C10X25D0017_3600: awards/CONT_AWD_36C10X26N0212_3600_36C10X25D0017_3600/ connection or response failed.'] |
| va_prime | stale | 2026-11-06 to 2026-12-05 (UTC) | Later main run 48587599360 concluded failure |
| bd_workbook | stale | 2026-11-30T21:53:26.472277+00:00 to 2026-11-30T21:53:26.472277+00:00 (UTC) | Later main run 47922556544 concluded failure |
| public_market | stale | 2026-11-29T17:15:57.451373+00:00 to 2026-11-29T17:15:57.451373+00:00 (UTC) | Later main run 47858378609 concluded failure. Reviewed November 27 2026 edition used. Live retrieval unavailable: HTTP Error 403: Forbidden |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-01T16:13:32+00:00 to 2026-12-07T15:46:03+00:00 (UTC) | county-health: HTTP 502; ecec: HTTP 403; historical-vintages: TimeoutError; va-forecast: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-10T18:14:28Z to 2026-12-10T18:14:28Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 62

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 837 | 0 | 0 | 0 | 0 |
| award-relationships | 320 | 0 | 0 | 0 | 0 |
| award-snapshots | 664 | 0 | 0 | 0 | 0 |
| baselines | 1460 | 102 | 102 | 864 | 0 |
| bwt_action_changes | 1 | 1 | 1 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | 0 | 0 | 0 | 0 |
| events | 0 | 0 | 0 | 0 | 0 |
| government-forecast | 174 | 0 | 0 | 0 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| requirement-documents | 353 | -271 | 353 | 0 | 0 |
| requirement-proposals | 3264 | 3256 | 3264 | 0 | 0 |
| sam-attachments | 523 | -224 | 353 | 366 | 0 |
| sam-notices | 1460 | 102 | 102 | 282 | 0 |
| sam-revisions | 169 | -12 | 102 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 68 | 68 | 68 | 0 | 0 |
| vehicle_award_changes | 29 | 29 | 29 | 0 | 0 |
| vehicle_awards | 541 | -4 | 0 | 46 | 0 |
| vehicle_market_rollup | 23 | 0 | 1 | 12 | 0 |
| vocabulary-coverage_patterns | 7 | 0 | 0 | 0 | 0 |
| vocabulary-geography | 3810 | 0 | 0 | 0 | 0 |
| vocabulary-labor_categories | 4 | 0 | 0 | 4 | 0 |
| vocabulary-occupations | 848 | 0 | 0 | 0 | 0 |
| vocabulary-specialties | 2 | 0 | 0 | 0 | 0 |
| wage-determination | 1038 | 0 | 0 | 0 | 0 |
| workforce | 27 | 0 | 0 | 0 | 0 |

| Data file | Rows | Difference in rows |
|---|---:|---:|
| hub-inputs/awards/award-actions.json | 1501 | 0 |
| hub-inputs/awards/award-relationships.json | 320 | 0 |
| hub-inputs/requirements/requirements.json | 3617 | 2985 |
| hub-inputs/sam-changes/baselines.ndjson | 1460 | 102 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-07-1474452441-16068489982/records.ndjson | 1302 | 0 |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-10-1474452441-16420195002/records.ndjson | 2152 | n/a |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 13 | 0 |
| market/government-forecast.csv | 174 | 0 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 1038 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 1 | 1 |
| watch/market_action_changes.csv | 62 | -127 |
| watch/vehicle_action_changes.csv | 68 | 68 |
| watch/vehicle_award_changes.csv | 29 | 29 |
| watch/vehicle_awards.csv | 541 | -4 |
| watch/vehicle_market_rollup.csv | 23 | 0 |

## Largest changes in reported current award value (USD)
CONT_AWD_36C24526N0024_3600_36C10X24D0005_3600: +2,330,104.74 USD
CONT_AWD_36C24726N0011_3600_36C10X24D0004_3600: -1,314,793.26 USD
CONT_AWD_36C25026N0530_3600_36C10X24D0003_3600: +982,223.90 USD

Newly observed VA notices by type: Award Notice: 16, Combined Synopsis/Solicitation: 18, Justification: 2, Presolicitation: 3, Solicitation: 29, Sources Sought: 21, Special Notice: 13

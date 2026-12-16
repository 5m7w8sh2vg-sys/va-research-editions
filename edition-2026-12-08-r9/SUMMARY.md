# edition-2026-12-08-r9
Previous edition: edition-2026-12-07-r8

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-11-25 to 2026-12-08 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-11-25 to 2026-12-08 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-11-25 to 2026-12-08 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 21, "parsed": 238, "partial": 17, "unsupported": 154}, "unavailable": 75, "versions": 430} |
| usaspending_watch | complete | 2026-09-10 to 2026-12-08 (UTC) |  |
| va_prime | stale | 2026-11-06 to 2026-12-05 (UTC) | Later main run 48093550092 concluded failure |
| bd_workbook | stale | 2026-11-30T21:53:26.472277+00:00 to 2026-11-30T21:53:26.472277+00:00 (UTC) | Later main run 47922556544 concluded failure |
| public_market | stale | 2026-11-29T17:15:57.451373+00:00 to 2026-11-29T17:15:57.451373+00:00 (UTC) | Later main run 47858378609 concluded failure. Reviewed November 27 2026 edition used. Live retrieval unavailable: HTTP Error 403: Forbidden |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-01T16:13:32+00:00 to 2026-12-07T15:46:03+00:00 (UTC) | county-health: HTTP 502; ecec: HTTP 403; historical-vintages: TimeoutError; va-forecast: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-08T17:40:09Z to 2026-12-08T17:40:09Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 1, market_action_changes.csv: 1

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 837 | 0 | 0 | 0 | 0 |
| award-relationships | 320 | 0 | 0 | 0 | 0 |
| award-snapshots | 664 | 0 | 0 | 0 | 0 |
| baselines | 1246 | 102 | 102 | 4517 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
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
| requirement-documents | 430 | 395 | 430 | 0 | 0 |
| requirement-proposals | 3173 | 3172 | 3173 | 0 | 0 |
| sam-attachments | 505 | 414 | 431 | 87 | 0 |
| sam-notices | 1246 | 102 | 102 | 126 | 0 |
| sam-revisions | 157 | 90 | 102 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 1 | 1 | 1 | 0 | 0 |
| vehicle_award_changes | 1 | 1 | 1 | 0 | 0 |
| vehicle_awards | 545 | 512 | 512 | 0 | 0 |
| vehicle_market_rollup | 23 | 20 | 20 | 6 | 0 |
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
| hub-inputs/requirements/requirements.json | 3603 | 3567 |
| hub-inputs/sam-changes/baselines.ndjson | 1246 | 102 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-07-1474452441-16068489982/records.ndjson | 1302 | n/a |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-08-1474452441-16175598877/records.ndjson | 1908 | n/a |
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
| watch/bwt_action_changes.csv | 1 | 0 |
| watch/market_action_changes.csv | 1 | -80 |
| watch/vehicle_action_changes.csv | 1 | 1 |
| watch/vehicle_award_changes.csv | 1 | 1 |
| watch/vehicle_awards.csv | 545 | 512 |
| watch/vehicle_market_rollup.csv | 23 | 20 |

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: Award Notice: 8, Combined Synopsis/Solicitation: 20, Justification: 3, Presolicitation: 8, Solicitation: 28, Sources Sought: 24, Special Notice: 11

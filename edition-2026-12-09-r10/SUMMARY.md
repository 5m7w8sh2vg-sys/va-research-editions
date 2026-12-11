# edition-2026-12-09-r10
Previous edition: edition-2026-12-08-r9

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-11-26 to 2026-12-09 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-11-26 to 2026-12-09 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-11-26 to 2026-12-09 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 29, "parsed": 351, "partial": 15, "unsupported": 229}, "unavailable": 123, "versions": 624} |
| usaspending_watch | complete | 2026-09-11 to 2026-12-09 (UTC) |  |
| va_prime | stale | 2026-11-06 to 2026-12-05 (UTC) | Later main run 48343492216 concluded failure |
| bd_workbook | stale | 2026-11-30T21:53:26.472277+00:00 to 2026-11-30T21:53:26.472277+00:00 (UTC) | Later main run 47922556544 concluded failure |
| public_market | stale | 2026-11-29T17:15:57.451373+00:00 to 2026-11-29T17:15:57.451373+00:00 (UTC) | Later main run 47858378609 concluded failure. Reviewed November 27 2026 edition used. Live retrieval unavailable: HTTP Error 403: Forbidden |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-01T16:13:32+00:00 to 2026-12-07T15:46:03+00:00 (UTC) | county-health: HTTP 502; ecec: HTTP 403; historical-vintages: TimeoutError; va-forecast: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-09T18:04:36Z to 2026-12-09T18:04:36Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 189

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 837 | 0 | 0 | 0 | 0 |
| award-relationships | 320 | 0 | 0 | 0 | 0 |
| award-snapshots | 664 | 0 | 0 | 0 | 0 |
| baselines | 1358 | 112 | 112 | 414 | 0 |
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
| requirement-documents | 624 | 194 | 624 | 0 | 0 |
| requirement-proposals | 8 | -3165 | 8 | 0 | 0 |
| sam-attachments | 747 | 242 | 624 | 243 | 0 |
| sam-notices | 1358 | 112 | 112 | 282 | 0 |
| sam-revisions | 181 | 24 | 112 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 0 | -1 | 0 | 0 | 1 |
| vehicle_award_changes | 0 | -1 | 0 | 0 | 1 |
| vehicle_awards | 545 | 0 | 0 | 0 | 0 |
| vehicle_market_rollup | 23 | 0 | 0 | 0 | 0 |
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
| hub-inputs/requirements/requirements.json | 632 | -2971 |
| hub-inputs/sam-changes/baselines.ndjson | 1358 | 112 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-07-1474452441-16068489982/records.ndjson | 1302 | 0 |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-09-1474452441-16300595825/records.ndjson | 2286 | n/a |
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
| watch/bwt_action_changes.csv | 0 | -1 |
| watch/market_action_changes.csv | 189 | 188 |
| watch/vehicle_action_changes.csv | 0 | -1 |
| watch/vehicle_award_changes.csv | 0 | -1 |
| watch/vehicle_awards.csv | 545 | 0 |
| watch/vehicle_market_rollup.csv | 23 | 0 |

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: Award Notice: 7, Combined Synopsis/Solicitation: 14, Presolicitation: 9, Solicitation: 41, Sources Sought: 27, Special Notice: 14

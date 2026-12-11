# edition-2026-12-04-r7
Previous edition: edition-2026-12-04-r5

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-11-21 to 2026-12-04 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-11-21 to 2026-12-04 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-11-21 to 2026-12-04 (America/New_York) | descriptions: The crawler reports missing descriptions; attachments: Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 14, "parsed": 203, "partial": 5, "unsupported": 185}, "unavailable": 100, "versions": 407} |
| usaspending_watch | complete | 2026-09-06 to 2026-12-04 (UTC) |  |
| va_prime | complete | 2026-11-04 to 2026-12-03 (UTC) |  |
| bd_workbook | complete | 2026-11-30T21:53:26.472277+00:00 to 2026-11-30T21:53:26.472277+00:00 (UTC) |  |
| public_market | stale | 2026-11-29T17:15:57.451373+00:00 to 2026-11-29T17:15:57.451373+00:00 (UTC) | Later main run 46453881092 concluded failure. Reviewed November 27 2026 edition used. Live retrieval unavailable: HTTP Error 403: Forbidden |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-01T16:13:32+00:00 to 2026-12-01T16:16:11+00:00 (UTC) | county-health: HTTP 502; ecec: HTTP 403; historical-vintages: TimeoutError; va-forecast: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-04T22:51:08Z to 2026-12-04T22:51:08Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 57

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 837 | 0 | 0 | 0 | 0 |
| award-relationships | 320 | 0 | 0 | 0 | 0 |
| award-snapshots | 664 | 0 | 0 | 0 | 0 |
| baselines | 1051 | 0 | 0 | 0 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | 0 | 0 | 0 | 0 |
| events | 0 | 0 | 0 | 0 | 0 |
| government-forecast | 173 | 0 | 0 | 0 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| requirement-documents | 407 | 0 | 0 | 0 | 0 |
| requirement-proposals | 24 | 0 | 0 | 0 | 0 |
| sam-attachments | 507 | 0 | 0 | 0 | 0 |
| sam-notices | 1051 | 0 | 0 | 0 | 0 |
| sam-revisions | 173 | 0 | 0 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 3 | 0 | 0 | 0 | 0 |
| vehicle_award_changes | 3 | 0 | 0 | 0 | 0 |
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
| hub-inputs/requirements/requirements.json | 431 | 0 |
| hub-inputs/sam-changes/baselines.ndjson | 1051 | 0 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-01-1474452441-15504867289/records.ndjson | 1224 | 0 |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-04-1474452441-15852725719/records.ndjson | 1731 | 0 |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast.csv | 173 | 0 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 1038 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 0 | 0 |
| watch/market_action_changes.csv | 57 | 0 |
| watch/vehicle_action_changes.csv | 3 | 0 |
| watch/vehicle_award_changes.csv | 3 | 0 |
| watch/vehicle_awards.csv | 545 | 0 |
| watch/vehicle_market_rollup.csv | 23 | 0 |

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: none in the compared observations

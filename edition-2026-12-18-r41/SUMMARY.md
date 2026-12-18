# edition-2026-12-18-r41
Previous edition: edition-2026-12-17-r40

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-12-05 to 2026-12-18 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-12-05 to 2026-12-18 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-12-05 to 2026-12-18 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 15, "parsed": 267, "partial": 12, "unsupported": 157}, "unavailable": 276, "versions": 451} |
| usaspending_watch | complete | 2026-09-19 to 2026-12-17 (UTC) | Complete snapshot retained from edition-2026-12-17-r40. No newer complete observation. |
| va_prime | complete | 2026-11-18 to 2026-12-17 (UTC) |  |
| bd_workbook | partial | 2026-12-14T21:36:35.366713+00:00 to 2026-12-14T21:36:35.366713+00:00 (UTC) | ICSP: partial; IHT 2.0: partial |
| public_market | partial | 2026-12-14T16:21:47.516431+00:00 to 2026-12-14T16:21:47.516431+00:00 (UTC) | Reviewed November 27 2026 edition used. Live retrieval unavailable: HTTP Error 403: Forbidden |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-01T16:13:32+00:00 to 2026-12-14T16:19:38+00:00 (UTC) | county-health: HTTP 502; ecec: HTTP 403; historical-vintages: TimeoutError; va-forecast: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-18T19:43:23Z to 2026-12-18T19:43:23Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 232

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 860 | 0 | 0 | 0 | 0 |
| award-relationships | 283 | 0 | 0 | 0 | 0 |
| award-snapshots | 953 | 0 | 0 | 0 | 0 |
| baselines | 2132 | 105 | 105 | 7015 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 1 | 1 | 1 | 0 | 0 |
| events | 1 | 1 | 1 | 0 | 0 |
| government-forecast | 174 | 0 | 0 | 0 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| requirement-documents | 451 | 233 | 451 | 0 | 0 |
| requirement-proposals | 10 | -96 | 10 | 0 | 0 |
| sam-attachments | 727 | 36 | 450 | 597 | 0 |
| sam-notices | 2132 | 105 | 105 | 364 | 0 |
| sam-revisions | 227 | -5 | 105 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 6 | 0 | 0 | 0 | 0 |
| vehicle_actions | 14151 | 0 | 0 | 0 | 0 |
| vehicle_award_changes | 7 | 0 | 0 | 0 | 0 |
| vehicle_awards | 2283 | 0 | 0 | 0 | 0 |
| vehicle_market_rollup | 172 | 0 | 0 | 0 | 0 |
| vehicle_parents | 211 | 0 | 0 | 0 | 0 |
| vocabulary-coverage_patterns | 7 | 0 | 0 | 0 | 0 |
| vocabulary-geography | 3810 | 0 | 0 | 0 | 0 |
| vocabulary-labor_categories | 4 | 0 | 0 | 4 | 0 |
| vocabulary-occupations | 848 | 0 | 0 | 0 | 0 |
| vocabulary-specialties | 2 | 0 | 0 | 0 | 0 |
| wage-determination | 1038 | 0 | 0 | 0 | 0 |
| workforce | 27 | 0 | 0 | 0 | 0 |

| Data file | Rows | Difference in rows |
|---|---:|---:|
| hub-inputs/awards/award-actions.json | 1813 | 0 |
| hub-inputs/awards/award-relationships.json | 283 | 0 |
| hub-inputs/companions/delivery.json | 1 | 0 |
| hub-inputs/requirements/requirements.json | 461 | 137 |
| hub-inputs/sam-changes/baselines.ndjson | 2132 | 105 |
| hub-inputs/sam-changes/event-evidence.ndjson | 1 | 1 |
| hub-inputs/sam-changes/events.ndjson | 1 | 1 |
| hub-inputs/sam-details/notices.ndjson | 2132 | 105 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-17-1474452441-17148957929/records.ndjson | 2950 | n/a |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-18-1474452441-17252439362/records.ndjson | 3086 | n/a |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 17 | 0 |
| market/government-forecast.csv | 174 | 0 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 1038 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 0 | 0 |
| watch/market_action_changes.csv | 232 | 0 |
| watch/vehicle_action_changes.csv | 6 | 0 |
| watch/vehicle_actions.csv | 14151 | 0 |
| watch/vehicle_award_changes.csv | 7 | 0 |
| watch/vehicle_awards.csv | 2283 | 0 |
| watch/vehicle_market_rollup.csv | 172 | 0 |
| watch/vehicle_parents.csv | 211 | 0 |

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: Award Notice: 17, Combined Synopsis/Solicitation: 28, Justification: 1, Presolicitation: 7, Solicitation: 27, Sources Sought: 15, Special Notice: 10

SAM notice details {'carried': 1771, 'observed': 227, 'inventory_only': 109, 'unavailable': 25} 
Public extract retained recovered 0 
Inventory solicitation numbers 2038

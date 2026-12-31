# edition-2026-12-24-r61
Previous edition: edition-2026-12-23-r60

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-12-11 to 2026-12-24 (America/New_York) | The original SAM archive could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-12-11 to 2026-12-24 (America/New_York) | The normalized SAM inventory could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-12-11 to 2026-12-24 (America/New_York) | The requirements retrieval and parsing could not fully refresh descriptions, attachments, requirement document retrieval or parsing; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parsed": 79, "partial": 3, "unsupported": 53}, "unavailable": 232, "versions": 135} |
| usaspending_watch | complete | 2026-09-25 to 2026-12-23 (UTC) | Complete snapshot retained from edition-2026-12-23-r48. No newer complete observation. |
| va_prime | complete | 2026-11-22 to 2026-12-21 (UTC) |  |
| bd_workbook | complete | 2026-12-23T00:56:26.604164+00:00 to 2026-12-23T00:56:26.604164+00:00 (UTC) |  |
| public_market | complete | 2026-12-23T22:59:40.790483+00:00 to 2026-12-23T22:59:40.790483+00:00 (UTC) |  |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | stale | 2026-12-23T22:55:42+00:00 to 2026-12-23T22:58:38+00:00 (UTC) | The enterprise collector could not fully refresh va-forecast; the next eligible check can retry unavailable observations. Technical detail: Later main run 51458705722 concluded cancelled. va-forecast: va-forecast has no verified observation from this check; the next scheduled run will try again. Technical detail: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-24T20:37:02Z to 2026-12-24T20:37:02Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 39

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 878 | 0 | 0 | 0 | 0 |
| award-relationships | 331 | 0 | 0 | 0 | 0 |
| award-snapshots | 1296 | 0 | 0 | 0 | 0 |
| baselines | 2429 | 29 | 29 | 808 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | 0 | 0 | 0 | 0 |
| events | 0 | 0 | 0 | 0 | 0 |
| government-forecast | 869 | 0 | 0 | 0 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| requirement-documents | 145 | -101 | 135 | 0 | 0 |
| requirement-proposals | 3417 | 63 | 63 | 0 | 0 |
| sam-attachments | 367 | -196 | 135 | 462 | 0 |
| sam-notices | 2429 | 29 | 29 | 328 | 0 |
| sam-revisions | 153 | -65 | 29 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 5 | 0 | 0 | 0 | 0 |
| vehicle_actions | 14170 | 0 | 0 | 0 | 0 |
| vehicle_award_changes | 5 | 0 | 0 | 0 | 0 |
| vehicle_awards | 2289 | 0 | 0 | 0 | 0 |
| vehicle_market_rollup | 174 | 0 | 0 | 0 | 0 |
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
| hub-inputs/awards/award-actions.json | 2174 | 0 |
| hub-inputs/awards/award-relationships.json | 331 | 0 |
| hub-inputs/companions/delivery.json | 1 | 0 |
| hub-inputs/requirements/requirements.json | 3562 | -38 |
| hub-inputs/sam-changes/baselines.ndjson | 2429 | 29 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam-details/notices.ndjson | 2429 | 29 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-23-1474452441-17699407802/records.ndjson | 3181 | n/a |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-24-1474452441-17794837906/records.ndjson | 2949 | n/a |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 720 | 0 |
| market/government-forecast.csv | 869 | 0 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 1038 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 0 | 0 |
| watch/market_action_changes.csv | 39 | 0 |
| watch/vehicle_action_changes.csv | 5 | 0 |
| watch/vehicle_actions.csv | 14170 | 0 |
| watch/vehicle_award_changes.csv | 5 | 0 |
| watch/vehicle_awards.csv | 2289 | 0 |
| watch/vehicle_market_rollup.csv | 174 | 0 |
| watch/vehicle_parents.csv | 211 | 0 |

Acquisition Gateway VA rows: 697 (including retained keyword/previous rows).
Agency-filter evidence: Department of Veterans Affairs agency filter; all listed pages; 697 listed entries / 28 pages; checked 2026-12-23T22:58:35+00:00

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: Award Notice: 8, Combined Synopsis/Solicitation: 9, Presolicitation: 4, Solicitation: 5, Sources Sought: 2, Special Notice: 1

Retained previously read requirement documents/lines: {'documents': 10, 'proposals': 3354, 'added_bytes': 1417120}

SAM notice details {'carried': 2142, 'inventory_only': 109, 'observed': 153, 'unavailable': 25} 
Public extract retained recovered 0 
Inventory solicitation numbers 2334

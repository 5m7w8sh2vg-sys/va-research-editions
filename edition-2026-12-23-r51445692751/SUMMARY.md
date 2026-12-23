# edition-2026-12-23-r51445692751
Previous edition: edition-2026-12-23-r48

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-12-10 to 2026-12-23 (America/New_York) | The original SAM archive could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-12-10 to 2026-12-23 (America/New_York) | The normalized SAM inventory could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-12-10 to 2026-12-23 (America/New_York) | The requirements retrieval and parsing could not fully refresh descriptions, attachments, requirement document retrieval or parsing; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 3, "parsed": 133, "partial": 6, "unsupported": 101}, "unavailable": 320, "versions": 243} |
| usaspending_watch | complete | 2026-09-25 to 2026-12-23 (UTC) | Complete snapshot retained from edition-2026-12-23-r48. No newer complete observation. |
| va_prime | complete | 2026-11-22 to 2026-12-21 (UTC) |  |
| bd_workbook | complete | 2026-12-23T00:56:26.604164+00:00 to 2026-12-23T00:56:26.604164+00:00 (UTC) |  |
| public_market | complete | 2026-12-23T20:56:38.654397+00:00 to 2026-12-23T20:56:38.654397+00:00 (UTC) |  |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-23T20:57:27+00:00 to 2026-12-23T20:59:40+00:00 (UTC) | The enterprise collector could not fully refresh VA forecast; the next eligible check can retry unavailable observations. Technical detail: va-forecast: va-forecast has no verified observation from this check; the next scheduled run will try again. Technical detail: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-23T21:30:40Z to 2026-12-23T21:30:40Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 39

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 878 | 0 | 0 | 0 | 0 |
| award-relationships | 331 | 0 | 0 | 0 | 0 |
| award-snapshots | 1296 | 0 | 0 | 0 | 0 |
| baselines | 2400 | 0 | 0 | 0 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 3 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | 0 | 0 | 0 | 0 |
| events | 0 | 0 | 0 | 0 | 0 |
| government-forecast | 174 | 0 | 1 | 0 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 2 | 0 |
| qcew | 6 | 0 | 6 | 0 | 0 |
| requirement-documents | 246 | 3 | 3 | 0 | 0 |
| requirement-proposals | 3354 | 3346 | 3346 | 0 | 0 |
| sam-attachments | 563 | 0 | 0 | 0 | 0 |
| sam-notices | 2400 | 0 | 0 | 0 | 0 |
| sam-revisions | 218 | 0 | 0 | 0 | 0 |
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
| workforce | 27 | 0 | 9 | 0 | 0 |

| Data file | Rows | Difference in rows |
|---|---:|---:|
| hub-inputs/awards/award-actions.json | 2174 | 0 |
| hub-inputs/awards/award-relationships.json | 331 | 0 |
| hub-inputs/companions/delivery.json | 1 | 0 |
| hub-inputs/requirements/requirements.json | 3600 | 3349 |
| hub-inputs/sam-changes/baselines.ndjson | 2400 | 0 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam-details/notices.ndjson | 2400 | 0 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-22-1474452441-17589165234/records.ndjson | 3186 | 0 |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-23-1474452441-17699407802/records.ndjson | 3181 | 0 |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 23 | 2 |
| market/government-forecast.csv | 174 | 0 |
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

Acquisition Gateway VA rows: 2 (including retained keyword/previous rows).
Agency-filter evidence: No all-pages agency-filter observation in this edition.

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: none in the compared observations

Retained previously read requirement documents/lines: {'documents': 3, 'proposals': 3346, 'added_bytes': 1401568}

SAM notice details {'carried': 2266, 'inventory_only': 109, 'unavailable': 25} 
Public extract retained recovered 0 
Inventory solicitation numbers 2305

## Round 7 isolated trial coverage

links: 4271
linked awards: 393
link status: {'PIID corroborated': 172, 'Solicitation candidate': 247, 'Competing solicitation candidates': 3216, 'Conflicting candidate': 636}
gateway va: 697
notice vehicle rows: 0
prime rows: 72
subaward rows: 39
county rows: 3222
mas orders: 6

New GSA MAS holder and new columns, tables, and Gateway agency scope are baseline observations; earlier comparison rows are retained unchanged. No pointer change.

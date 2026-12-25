# edition-2026-12-21-r42
Previous edition: edition-2026-12-18-r41

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-12-08 to 2026-12-21 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-12-08 to 2026-12-21 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-12-08 to 2026-12-21 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 9, "parsed": 164, "partial": 16, "unsupported": 104}, "unavailable": 88, "versions": 293} |
| usaspending_watch | complete | 2026-09-22 to 2026-12-20 (UTC) |  |
| va_prime | complete | 2026-11-18 to 2026-12-17 (UTC) |  |
| bd_workbook | partial | 2026-12-14T21:36:35.366713+00:00 to 2026-12-14T21:36:35.366713+00:00 (UTC) | ICSP: partial; IHT 2.0: partial |
| public_market | stale | 2026-12-14T16:21:47.516431+00:00 to 2026-12-14T16:21:47.516431+00:00 (UTC) | Later main run 50912097409 concluded failure. Reviewed November 27 2026 edition used. Live retrieval unavailable: HTTP Error 403: Forbidden |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-01T16:13:32+00:00 to 2026-12-21T22:16:24+00:00 (UTC) | county-health: HTTP 502; ecec: HTTP 403; historical-vintages: TimeoutError; va-forecast: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-21T22:34:25Z to 2026-12-21T22:34:25Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 199

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 860 | 0 | 0 | 0 | 0 |
| award-relationships | 283 | 0 | 0 | 0 | 0 |
| award-snapshots | 953 | 0 | 0 | 0 | 0 |
| baselines | 2249 | 117 | 117 | 8550 | 0 |
| bwt_action_changes | 3 | 3 | 3 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | -1 | 0 | 0 | 0 |
| events | 0 | -1 | 0 | 0 | 0 |
| government-forecast | 174 | 0 | 1 | 2 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| requirement-documents | 293 | -158 | 293 | 0 | 0 |
| requirement-proposals | 168 | 158 | 168 | 0 | 0 |
| sam-attachments | 381 | -346 | 298 | 39 | 0 |
| sam-notices | 2249 | 117 | 117 | 412 | 0 |
| sam-revisions | 153 | -74 | 73 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 18 | 12 | 18 | 0 | 0 |
| vehicle_actions | 14165 | 14 | 14 | 4 | 0 |
| vehicle_award_changes | 281 | 274 | 278 | 21 | 0 |
| vehicle_awards | 2287 | 4 | 4 | 1949 | 0 |
| vehicle_market_rollup | 174 | 2 | 2 | 11 | 0 |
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
| hub-inputs/requirements/requirements.json | 461 | 0 |
| hub-inputs/sam-changes/baselines.ndjson | 2249 | 117 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | -1 |
| hub-inputs/sam-changes/events.ndjson | 0 | -1 |
| hub-inputs/sam-details/notices.ndjson | 2249 | 117 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-20-1474452441-17379286215/records.ndjson | 2374 | n/a |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-21-1474452441-17483856243/records.ndjson | 2783 | n/a |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 21 | 4 |
| market/government-forecast.csv | 174 | 0 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 1038 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 3 | 3 |
| watch/market_action_changes.csv | 199 | -33 |
| watch/vehicle_action_changes.csv | 18 | 12 |
| watch/vehicle_actions.csv | 14165 | 14 |
| watch/vehicle_award_changes.csv | 281 | 274 |
| watch/vehicle_awards.csv | 2287 | 4 |
| watch/vehicle_market_rollup.csv | 174 | 2 |
| watch/vehicle_parents.csv | 211 | 0 |

## Largest changes in reported current award value (USD)
CONT_AWD_36C10B22N10280026_3600_VA11816D1028_3600: +4,395,766.47 USD
CONT_AWD_36C25926N0117_3600_36C10X24D0008_3600: +1,765,400.00 USD
CONT_AWD_36C24424N0988_3600_36C10X24D0007_3600: +1,714,062.00 USD
CONT_AWD_36C10B24N10240029_3600_VA11816D1024_3600: +1,584,196.68 USD
CONT_AWD_36C10G26N0057_3600_36C10X25D0020_3600: +1,419,357.18 USD
CONT_AWD_36C24726N0005_3600_36C10X24D0008_3600: +78,804.48 USD

Newly observed VA notices by type: Award Notice: 15, Combined Synopsis/Solicitation: 15, Justification: 1, Presolicitation: 6, Solicitation: 14, Sources Sought: 14, Special Notice: 8, Unknown: 44

SAM notice details {'carried': 1918, 'inventory_only': 109, 'observed': 197, 'unavailable': 25} 
Public extract checked recovered 44 
Inventory solicitation numbers 2154

# edition-2026-12-15-r13
Previous edition: edition-2026-12-11-r12

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-12-02 to 2026-12-15 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-12-02 to 2026-12-15 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-12-02 to 2026-12-15 (America/New_York) | descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 8, "parsed": 195, "partial": 9, "unsupported": 180}, "unavailable": 67, "versions": 392} |
| usaspending_watch | complete | 2026-09-17 to 2026-12-15 (UTC) |  |
| va_prime | stale | 2026-11-06 to 2026-12-05 (UTC) | Later main run 49530367101 concluded failure |
| bd_workbook | partial | 2026-12-14T21:36:35.366713+00:00 to 2026-12-14T21:36:35.366713+00:00 (UTC) | ICSP: partial; IHT 2.0: partial |
| public_market | partial | 2026-12-14T16:21:47.516431+00:00 to 2026-12-14T16:21:47.516431+00:00 (UTC) | Reviewed November 27 2026 edition used. Live retrieval unavailable: HTTP Error 403: Forbidden |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-01T16:13:32+00:00 to 2026-12-14T16:19:38+00:00 (UTC) | county-health: HTTP 502; ecec: HTTP 403; historical-vintages: TimeoutError; va-forecast: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-15T13:02:32Z to 2026-12-15T13:02:32Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 7

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 860 | 23 | 23 | 838 | 0 |
| award-relationships | 283 | -37 | 32 | 581 | 0 |
| award-snapshots | 953 | 289 | 289 | 0 | 0 |
| baselines | 1732 | 183 | 183 | 6170 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | 0 | 0 | 0 | 0 |
| events | 0 | 0 | 0 | 0 | 0 |
| government-forecast | 174 | 0 | 1 | 2 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| requirement-documents | 392 | 74 | 392 | 0 | 0 |
| requirement-proposals | 3190 | 3182 | 3190 | 0 | 0 |
| sam-attachments | 459 | 41 | 401 | 45 | 0 |
| sam-notices | 1732 | 183 | 183 | 395 | 0 |
| sam-revisions | 167 | 5 | 115 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 1 | 1 | 1 | 0 | 0 |
| vehicle_award_changes | 0 | 0 | 0 | 0 | 0 |
| vehicle_awards | 550 | 5 | 5 | 18 | 0 |
| vehicle_market_rollup | 23 | 0 | 0 | 10 | 0 |
| vocabulary-coverage_patterns | 7 | 0 | 0 | 0 | 0 |
| vocabulary-geography | 3810 | 0 | 0 | 0 | 0 |
| vocabulary-labor_categories | 4 | 0 | 0 | 4 | 0 |
| vocabulary-occupations | 848 | 0 | 0 | 0 | 0 |
| vocabulary-specialties | 2 | 0 | 0 | 0 | 0 |
| wage-determination | 1038 | 0 | 0 | 0 | 0 |
| workforce | 27 | 0 | 0 | 0 | 0 |

| Data file | Rows | Difference in rows |
|---|---:|---:|
| hub-inputs/awards/award-actions.json | 1813 | 312 |
| hub-inputs/awards/award-relationships.json | 283 | -37 |
| hub-inputs/requirements/requirements.json | 3582 | 3256 |
| hub-inputs/sam-changes/baselines.ndjson | 1732 | 183 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam/0/Meridian-SAM-v1-2026-12-13-1474452441-16717331702/records.ndjson | 1786 | n/a |
| hub-inputs/sam/1/Meridian-SAM-v1-2026-12-15-1474452441-16868349866/records.ndjson | 2358 | n/a |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 17 | 4 |
| market/government-forecast.csv | 174 | 0 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 1038 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 0 | 0 |
| watch/market_action_changes.csv | 7 | 7 |
| watch/vehicle_action_changes.csv | 1 | 1 |
| watch/vehicle_award_changes.csv | 0 | 0 |
| watch/vehicle_awards.csv | 550 | 5 |
| watch/vehicle_market_rollup.csv | 23 | 0 |

## Largest changes in reported current award value (USD)
CONT_AWD_36C25925N0510_3600_36C10X24D0004_3600: -3,308,561.28 USD
CONT_AWD_36C24127F0009_3600_36C10X24D0008_3600: -3,130,691.20 USD
CONT_AWD_36C24225N0220_3600_36C10X24D0008_3600: +1,652,453.92 USD

Newly observed VA notices by type: Award Notice: 24, Combined Synopsis/Solicitation: 16, Justification: 2, Presolicitation: 11, Solicitation: 24, Sources Sought: 20, Special Notice: 18, Unknown: 65

# edition-2026-12-29-r83
Previous edition: edition-2026-12-28-r82

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-12-16 to 2026-12-29 (America/New_York) | The original SAM archive could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-12-16 to 2026-12-29 (America/New_York) | The normalized SAM inventory could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-12-16 to 2026-12-29 (America/New_York) | The requirements retrieval and parsing could not fully refresh descriptions, attachments, requirement document retrieval or parsing; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parse_failed": 8, "parsed": 68, "partial": 5, "unsupported": 110}, "unavailable": 218, "versions": 191} |
| usaspending_watch | complete | 2026-09-28 to 2026-12-26 (UTC) | Complete snapshot retained from edition-2026-12-26-r67. Later attempt 52575630006 partial at 2026-12-29T17:52:08.342681+00:00. See last_attempt. All-agency recipient award and subaward search observed 2026-12-23; retained with separately dated configured-watch additions. |
| va_prime | complete | 2026-11-29 to 2026-12-28 (UTC) |  |
| bd_workbook | complete | 2026-12-29T03:09:17.289965+00:00 to 2026-12-29T03:09:17.289965+00:00 (UTC) |  |
| public_market | complete | 2026-12-28T23:58:06.928462+00:00 to 2026-12-28T23:58:06.928462+00:00 (UTC) | The separate public-market delivery-orders job failed in run(s) 52412756218; the refresh job succeeded. This does not invalidate the verified workforce refresh. |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | complete | 2026-12-28T13:17:27+00:00 to 2026-12-28T23:59:49+00:00 (UTC) | government-forecast is current in the selected enterprise table (verified 2026-12-28T23:57:19+00:00; 870 rows). |
| composite_refresh | complete | 2026-12-29T21:49:13Z to 2026-12-29T21:49:13Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 0

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 883 | 5 | 5 | 920 | 0 |
| award-relationships | 333 | 2 | 2 | 701 | 0 |
| award-snapshots | 1641 | 345 | 345 | 0 | 0 |
| baselines | 2540 | 61 | 61 | 649 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| county_wage_crosswalk | 3222 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | 0 | 0 | 0 | 0 |
| events | 0 | 0 | 0 | 0 | 0 |
| government-forecast | 870 | 0 | 0 | 0 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| notice_award_links | 423 | -5 | 100 | 5 | 105 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| recipient_awards | 72 | 0 | 0 | 24 | 0 |
| recipient_subawards | 39 | 0 | 0 | 0 | 0 |
| requirement-documents | 208 | 26 | 191 | 0 | 0 |
| requirement-proposals | 3469 | -1 | 1 | 0 | 0 |
| sam-attachments | 409 | 183 | 191 | 510 | 0 |
| sam-notices | 2540 | 61 | 61 | 158 | 0 |
| sam-revisions | 155 | 53 | 61 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 0 | 0 | 0 | 0 | 0 |
| vehicle_actions | 14177 | 0 | 0 | 0 | 0 |
| vehicle_award_changes | 0 | 0 | 0 | 0 | 0 |
| vehicle_awards | 2291 | 0 | 0 | 314 | 0 |
| vehicle_market_rollup | 174 | 0 | 0 | 0 | 0 |
| vehicle_parents | 212 | 0 | 0 | 0 | 0 |
| vocabulary-coverage_patterns | 7 | 0 | 0 | 0 | 0 |
| vocabulary-geography | 3810 | 0 | 0 | 0 | 0 |
| vocabulary-labor_categories | 4 | 0 | 0 | 4 | 0 |
| vocabulary-occupations | 848 | 0 | 0 | 0 | 0 |
| vocabulary-specialties | 2 | 0 | 0 | 0 | 0 |
| wage-determination | 4758 | 0 | 0 | 0 | 0 |
| workforce | 27 | 0 | 0 | 0 | 0 |

| Data file | Rows | Difference in rows |
|---|---:|---:|
| hub-inputs/awards/award-actions.json | 2524 | 350 |
| hub-inputs/awards/award-relationships.json | 333 | 2 |
| hub-inputs/companions/delivery.json | 1 | 0 |
| hub-inputs/requirements/requirements.json | 3677 | 25 |
| hub-inputs/sam-changes/baselines.ndjson | 2540 | 61 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam-details/notices.ndjson | 2540 | 61 |
| hub-inputs/sam/0/52407551062/records.ndjson | 2807 | n/a |
| hub-inputs/sam/1/52610460853/records.ndjson | 3104 | n/a |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/county_wage_crosswalk.csv | 3222 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 2115 | 0 |
| market/government-forecast.csv | 870 | 0 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 4758 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 0 | 0 |
| watch/market_action_changes.csv | 0 | 0 |
| watch/notice_award_links.csv | 423 | -5 |
| watch/recipient_awards.csv | 72 | 0 |
| watch/recipient_subawards.csv | 39 | 0 |
| watch/vehicle_action_changes.csv | 0 | 0 |
| watch/vehicle_actions.csv | 14177 | 0 |
| watch/vehicle_award_changes.csv | 0 | 0 |
| watch/vehicle_awards.csv | 2291 | 0 |
| watch/vehicle_market_rollup.csv | 174 | 0 |
| watch/vehicle_parents.csv | 212 | 0 |

Acquisition Gateway VA rows: 698 (including retained keyword/previous rows).
Agency-filter evidence: Department of Veterans Affairs agency filter; all listed pages; 698 listed entries / 28 pages; checked 2026-12-28T23:59:49+00:00

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: Award Notice: 9, Combined Synopsis/Solicitation: 12, Justification: 2, Presolicitation: 8, Solicitation: 16, Sources Sought: 7, Special Notice: 7

Retained previously read requirement documents/lines: {'documents': 17, 'proposals': 3468, 'added_bytes': 1472028}

SAM notice details {'carried': 2251, 'inventory_only': 109, 'observed': 155, 'unavailable': 25} 
Public extract retained recovered 0 
Inventory solicitation numbers 2445

## Reader projections

Notice-award links: {"excluded": 7312, "excluded_by_status": {"Competing solicitation candidates": 6739, "Conflicting candidate": 573}, "included": 423, "included_by_status": {"Conflicting candidate": 5, "PIID corroborated": 155, "Solicitation candidate": 263}, "total": 7735}
Recipient coverage (separate observation): {"commit": "ca84d9f853240f4e5d0a6c3828eb6b8ee3b8821b", "edition": "edition-2026-12-23-r51445692751", "manifest_sha256": "be08700d2a7406664e7e80201815513f183c7a8ff05d9f161acb1047c8eec4b4", "observed_at": "2026-12-23T21:47:27.378655+00:00", "prime_delivered": 72, "prime_reported": {"contracts": 63, "direct_payments": 0, "grants": 0, "idvs": 9, "loans": 0, "other": 0}, "prime_retrieved": 72, "qualification": "Retained verified all-agency recipient search and subaward observations; current configured-watch recipient rows merged by federal award key. Not a new all-agency search.", "subaward_delivered": 39, "subaward_reported": {"subcontracts": 39, "subgrants": 0}}
VACS parent and order in the vehicle watch: True True
Place of performance (USAspending award profile): {"attempted_profiles": 52, "filled": {"pop_city": 196, "pop_county": 196, "pop_county_fips": 196, "pop_state": 196, "pop_zip5": 196}, "houston": {"CONT_AWD_36C25626N0063_3600_36C10X24D0007_3600": {"pop_city": "Houston", "pop_county": "Harris", "pop_county_fips": "48201", "pop_state": "TX", "pop_status": "filled", "pop_zip5": "77030"}}, "orders": 2079, "orders_with_all": 196, "orders_with_any": 196, "pending_refresh_count": 0, "recipient_states": {"blank at source": 1, "filled": 20, "not fetched": 51}, "sample_mode": "daily", "states": {"blank at source": 0, "filled": 196, "not fetched": 1883}, "test_order": {"pop_city": "Clarksburg", "pop_county": "Harrison", "pop_county_fips": "54033", "pop_state": "WV", "pop_zip5": "26301"}, "top_counties": [{"county": "Fairfax", "county_fips": "51059", "orders": 22, "state": "VA"}, {"county": "Monmouth", "county_fips": "34025", "orders": 19, "state": "NJ"}, {"county": "District Of Columbia", "county_fips": "11001", "orders": 10, "state": "DC"}, {"county": "Montgomery", "county_fips": "24031", "orders": 8, "state": "MD"}, {"county": "San Diego", "county_fips": "06073", "orders": 7, "state": "CA"}, {"county": "Santa Clara", "county_fips": "06085", "orders": 7, "state": "CA"}, {"county": "Los Angeles", "county_fips": "06037", "orders": 6, "state": "CA"}, {"county": "Frederick", "county_fips": "24021", "orders": 6, "state": "MD"}, {"county": "Broward", "county_fips": "12011", "orders": 5, "state": "FL"}, {"county": "Anne Arundel", "county_fips": "24003", "orders": 5, "state": "MD"}], "unfetched_reason_counts": {"Profile deferred by bounded daily geography budget; current end dates prioritized.": 1900, "Vehicle parent outside order and recipient coverage.": 207}, "verified_profiles": 52}
Exact unfetched award keys and reasons are in edition.json under usaspending_watch.place_of_performance.unfetched_by_reason.
Declared key checks (blank identities reported separately): {"hub-inputs/awards/award-actions.json": {"blank_key_rows": 0, "rows": 883, "unique_nonblank": 883}, "hub-inputs/awards/award-relationships.json": {"blank_key_rows": 0, "rows": 333, "unique_nonblank": 333}, "hub-inputs/companions/delivery.json": {"blank_key_rows": 0, "rows": 1, "unique_nonblank": 1}, "hub-inputs/sam-changes/baselines.ndjson": {"blank_key_rows": 0, "rows": 2540, "unique_nonblank": 2540}, "hub-inputs/sam-changes/event-evidence.ndjson": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "hub-inputs/sam-changes/events.ndjson": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "hub-inputs/sam-details/notices.ndjson": {"blank_key_rows": 0, "rows": 2540, "unique_nonblank": 2540}, "market/county-health.csv": {"blank_key_rows": 0, "rows": 3850, "unique_nonblank": 3850}, "market/county_wage_crosswalk.csv": {"blank_key_rows": 0, "rows": 3222, "unique_nonblank": 3222}, "market/ecec.csv": {"blank_key_rows": 0, "rows": 3, "unique_nonblank": 3}, "market/eci.csv": {"blank_key_rows": 0, "rows": 22, "unique_nonblank": 22}, "market/government-forecast.csv": {"blank_key_rows": 0, "rows": 870, "unique_nonblank": 870}, "market/historical-vintages.csv": {"blank_key_rows": 0, "rows": 22, "unique_nonblank": 22}, "market/national_workforce.csv": {"blank_key_rows": 0, "rows": 20, "unique_nonblank": 20}, "market/qcew.csv": {"blank_key_rows": 0, "rows": 6, "unique_nonblank": 6}, "market/staffing-market.csv": {"blank_key_rows": 0, "rows": 4, "unique_nonblank": 4}, "market/wage-determination.csv": {"blank_key_rows": 0, "rows": 4758, "unique_nonblank": 4758}, "market/workforce.csv": {"blank_key_rows": 0, "rows": 27, "unique_nonblank": 27}, "watch/bwt_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/market_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/notice_award_links.csv": {"blank_key_rows": 0, "rows": 423, "unique_nonblank": 423}, "watch/recipient_awards.csv": {"blank_key_rows": 0, "rows": 72, "unique_nonblank": 72}, "watch/recipient_subawards.csv": {"blank_key_rows": 0, "rows": 39, "unique_nonblank": 39}, "watch/vehicle_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/vehicle_actions.csv": {"blank_key_rows": 0, "rows": 14177, "unique_nonblank": 14177}, "watch/vehicle_award_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/vehicle_awards.csv": {"blank_key_rows": 0, "rows": 2291, "unique_nonblank": 2291}, "watch/vehicle_market_rollup.csv": {"blank_key_rows": 0, "rows": 174, "unique_nonblank": 174}, "watch/vehicle_parents.csv": {"blank_key_rows": 0, "rows": 212, "unique_nonblank": 212}}

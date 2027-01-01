# edition-2027-01-01-r86
Previous edition: edition-2026-12-31-r85

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-12-19 to 2027-01-01 (America/New_York) | The original SAM archive could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-12-19 to 2027-01-01 (America/New_York) | The normalized SAM inventory could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-12-19 to 2027-01-01 (America/New_York) | The requirements retrieval and parsing could not fully refresh descriptions, attachments, requirement document retrieval or parsing; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parsed": 17, "partial": 1, "unsupported": 30}, "unavailable": 128, "versions": 48} |
| usaspending_watch | complete | 2026-09-28 to 2026-12-26 (UTC) | Complete snapshot retained from edition-2026-12-26-r67. Later attempt 53175068068 partial at 2027-01-01T17:56:25.226362+00:00. See last_attempt. All-agency recipient award and subaward search observed 2026-12-23; retained with separately dated configured-watch additions. |
| va_prime | complete | 2026-12-02 to 2026-12-31 (UTC) |  |
| bd_workbook | complete | 2026-12-29T03:09:17.289965+00:00 to 2026-12-29T03:09:17.289965+00:00 (UTC) |  |
| public_market | complete | 2026-12-28T23:58:06.928462+00:00 to 2026-12-28T23:58:06.928462+00:00 (UTC) | The separate public-market delivery-orders job failed in run(s) 52412756218; the refresh job succeeded. This does not invalidate the verified workforce refresh. |
| staffing | complete | 2027-01-01 to 2027-01-01 (UTC) |  |
| enterprise | complete | 2027-01-01T14:54:46+00:00 to 2027-01-01T14:57:38+00:00 (UTC) | government-forecast is current in the selected enterprise table (verified 2027-01-01T14:54:58+00:00; 872 rows). |
| composite_refresh | complete | 2027-01-01T21:41:06Z to 2027-01-01T21:41:06Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 0

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 883 | 0 | 0 | 0 | 0 |
| award-relationships | 333 | 0 | 0 | 0 | 0 |
| award-snapshots | 1641 | 0 | 0 | 0 | 0 |
| baselines | 2699 | 11 | 11 | 651 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| county_wage_crosswalk | 3222 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | 0 | 0 | 0 | 0 |
| events | 0 | 0 | 0 | 0 | 0 |
| government-forecast | 872 | 2 | 2 | 0 | 0 |
| historical-vintages | 22 | 0 | 22 | 0 | 22 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| notice_award_links | 423 | 0 | 0 | 0 | 0 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| recipient_awards | 72 | 0 | 0 | 24 | 0 |
| recipient_subawards | 39 | 0 | 0 | 0 | 0 |
| requirement-documents | 68 | -128 | 48 | 0 | 0 |
| requirement-proposals | 115 | 0 | 0 | 0 | 0 |
| sam-attachments | 176 | -250 | 48 | 243 | 0 |
| sam-notices | 2699 | 11 | 11 | 283 | 0 |
| sam-revisions | 100 | -71 | 11 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 4 | 0 |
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
| hub-inputs/awards/award-actions.json | 2524 | 0 |
| hub-inputs/awards/award-relationships.json | 333 | 0 |
| hub-inputs/companions/delivery.json | 1 | 0 |
| hub-inputs/requirements/requirements.json | 183 | -128 |
| hub-inputs/sam-changes/baselines.ndjson | 2699 | 11 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam-details/notices.ndjson | 2699 | 11 |
| hub-inputs/sam/0/53033877415/records.ndjson | 3285 | n/a |
| hub-inputs/sam/1/53198001449/records.ndjson | 2975 | n/a |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/county_wage_crosswalk.csv | 3222 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 2117 | 2 |
| market/government-forecast.csv | 872 | 2 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 4758 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 0 | 0 |
| watch/market_action_changes.csv | 0 | 0 |
| watch/notice_award_links.csv | 423 | 0 |
| watch/recipient_awards.csv | 72 | 0 |
| watch/recipient_subawards.csv | 39 | 0 |
| watch/vehicle_action_changes.csv | 0 | 0 |
| watch/vehicle_actions.csv | 14177 | 0 |
| watch/vehicle_award_changes.csv | 0 | 0 |
| watch/vehicle_awards.csv | 2291 | 0 |
| watch/vehicle_market_rollup.csv | 174 | 0 |
| watch/vehicle_parents.csv | 212 | 0 |

Acquisition Gateway VA rows: 699 (including retained keyword/previous rows).
Agency-filter evidence: Department of Veterans Affairs agency filter; all listed pages; 699 listed entries / 28 pages; checked 2027-01-01T14:57:30+00:00

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: Combined Synopsis/Solicitation: 2, Presolicitation: 1, Solicitation: 4, Sources Sought: 2, Special Notice: 2

Retained previously read requirement documents/lines: {'documents': 20, 'proposals': 115, 'added_bytes': 85386}

SAM notice details {'carried': 2465, 'inventory_only': 109, 'observed': 100, 'unavailable': 25} 
Public extract retained recovered 0 
Inventory solicitation numbers 2603

## Reader projections

Notice-award links: {"excluded": 7312, "excluded_by_status": {"Competing solicitation candidates": 6739, "Conflicting candidate": 573}, "included": 423, "included_by_status": {"Conflicting candidate": 5, "PIID corroborated": 155, "Solicitation candidate": 263}, "total": 7735}
Recipient coverage (separate observation): {"commit": "ca84d9f853240f4e5d0a6c3828eb6b8ee3b8821b", "edition": "edition-2026-12-23-r51445692751", "manifest_sha256": "be08700d2a7406664e7e80201815513f183c7a8ff05d9f161acb1047c8eec4b4", "observed_at": "2026-12-23T21:47:27.378655+00:00", "prime_delivered": 72, "prime_reported": {"contracts": 63, "direct_payments": 0, "grants": 0, "idvs": 9, "loans": 0, "other": 0}, "prime_retrieved": 72, "qualification": "Retained verified all-agency recipient search and subaward observations; current configured-watch recipient rows merged by federal award key. Not a new all-agency search.", "subaward_delivered": 39, "subaward_reported": {"subcontracts": 39, "subgrants": 0}}
VACS parent and order in the vehicle watch: True True
Place of performance (USAspending award profile): {"attempted_profiles": 52, "filled": {"pop_city": 352, "pop_county": 352, "pop_county_fips": 352, "pop_state": 352, "pop_zip5": 352}, "houston": {"CONT_AWD_36C25626N0063_3600_36C10X24D0007_3600": {"pop_city": "Houston", "pop_county": "Harris", "pop_county_fips": "48201", "pop_state": "TX", "pop_status": "filled", "pop_zip5": "77030"}}, "orders": 2079, "orders_with_all": 352, "orders_with_any": 352, "pending_refresh_count": 0, "recipient_states": {"blank at source": 1, "filled": 27, "not fetched": 44}, "sample_mode": "daily", "states": {"blank at source": 0, "filled": 352, "not fetched": 1727}, "test_order": {"pop_city": "Clarksburg", "pop_county": "Harrison", "pop_county_fips": "54033", "pop_state": "WV", "pop_zip5": "26301"}, "top_counties": [{"county": "Fairfax", "county_fips": "51059", "orders": 40, "state": "VA"}, {"county": "Monmouth", "county_fips": "34025", "orders": 27, "state": "NJ"}, {"county": "District Of Columbia", "county_fips": "11001", "orders": 15, "state": "DC"}, {"county": "Montgomery", "county_fips": "24031", "orders": 13, "state": "MD"}, {"county": "Frederick", "county_fips": "24021", "orders": 12, "state": "MD"}, {"county": "San Diego", "county_fips": "06073", "orders": 11, "state": "CA"}, {"county": "Los Angeles", "county_fips": "06037", "orders": 10, "state": "CA"}, {"county": "Santa Clara", "county_fips": "06085", "orders": 10, "state": "CA"}, {"county": "Broward", "county_fips": "12011", "orders": 10, "state": "FL"}, {"county": "Arlington", "county_fips": "51013", "orders": 8, "state": "VA"}], "unfetched_reason_counts": {"Profile deferred by bounded daily geography budget; current end dates prioritized.": 1744, "Vehicle parent outside order and recipient coverage.": 207}, "verified_profiles": 52}
Exact unfetched award keys and reasons are in edition.json under usaspending_watch.place_of_performance.unfetched_by_reason.
Declared key checks (blank identities reported separately): {"hub-inputs/awards/award-actions.json": {"blank_key_rows": 0, "rows": 883, "unique_nonblank": 883}, "hub-inputs/awards/award-relationships.json": {"blank_key_rows": 0, "rows": 333, "unique_nonblank": 333}, "hub-inputs/companions/delivery.json": {"blank_key_rows": 0, "rows": 1, "unique_nonblank": 1}, "hub-inputs/sam-changes/baselines.ndjson": {"blank_key_rows": 0, "rows": 2699, "unique_nonblank": 2699}, "hub-inputs/sam-changes/event-evidence.ndjson": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "hub-inputs/sam-changes/events.ndjson": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "hub-inputs/sam-details/notices.ndjson": {"blank_key_rows": 0, "rows": 2699, "unique_nonblank": 2699}, "market/county-health.csv": {"blank_key_rows": 0, "rows": 3850, "unique_nonblank": 3850}, "market/county_wage_crosswalk.csv": {"blank_key_rows": 0, "rows": 3222, "unique_nonblank": 3222}, "market/ecec.csv": {"blank_key_rows": 0, "rows": 3, "unique_nonblank": 3}, "market/eci.csv": {"blank_key_rows": 0, "rows": 22, "unique_nonblank": 22}, "market/government-forecast.csv": {"blank_key_rows": 0, "rows": 872, "unique_nonblank": 872}, "market/historical-vintages.csv": {"blank_key_rows": 0, "rows": 22, "unique_nonblank": 22}, "market/national_workforce.csv": {"blank_key_rows": 0, "rows": 20, "unique_nonblank": 20}, "market/qcew.csv": {"blank_key_rows": 0, "rows": 6, "unique_nonblank": 6}, "market/staffing-market.csv": {"blank_key_rows": 0, "rows": 4, "unique_nonblank": 4}, "market/wage-determination.csv": {"blank_key_rows": 0, "rows": 4758, "unique_nonblank": 4758}, "market/workforce.csv": {"blank_key_rows": 0, "rows": 27, "unique_nonblank": 27}, "watch/bwt_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/market_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/notice_award_links.csv": {"blank_key_rows": 0, "rows": 423, "unique_nonblank": 423}, "watch/recipient_awards.csv": {"blank_key_rows": 0, "rows": 72, "unique_nonblank": 72}, "watch/recipient_subawards.csv": {"blank_key_rows": 0, "rows": 39, "unique_nonblank": 39}, "watch/vehicle_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/vehicle_actions.csv": {"blank_key_rows": 0, "rows": 14177, "unique_nonblank": 14177}, "watch/vehicle_award_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/vehicle_awards.csv": {"blank_key_rows": 0, "rows": 2291, "unique_nonblank": 2291}, "watch/vehicle_market_rollup.csv": {"blank_key_rows": 0, "rows": 174, "unique_nonblank": 174}, "watch/vehicle_parents.csv": {"blank_key_rows": 0, "rows": 212, "unique_nonblank": 212}}

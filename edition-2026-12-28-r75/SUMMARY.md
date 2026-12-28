# edition-2026-12-28-r75
Previous edition: edition-2026-12-27-r72

| Source | Status | Observation window | Coverage detail |
|---|---|---|---|
| sam_archive | partial | 2026-12-14 to 2026-12-27 (America/New_York) | The original SAM archive could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| sam_v1 | partial | 2026-12-14 to 2026-12-27 (America/New_York) | The normalized SAM inventory could not fully refresh descriptions, attachments; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established |
| requirements | partial | 2026-12-14 to 2026-12-27 (America/New_York) | The requirements retrieval and parsing could not fully refresh descriptions, attachments, requirement document retrieval or parsing; the next eligible check can retry unavailable observations. Technical detail: descriptions: Previously archived originals were not supplied; The crawler reports missing descriptions; attachments: The crawler reports missing attachments; Previously archived originals were not supplied; Some attachment listings or assessments could not be established; Document parse coverage: {"document_status": {"parsed": 2}, "unavailable": 71, "versions": 2} |
| usaspending_watch | complete | 2026-09-28 to 2026-12-26 (UTC) | Complete snapshot retained from edition-2026-12-26-r67. No newer complete observation. |
| va_prime | complete | 2026-11-25 to 2026-12-24 (UTC) |  |
| bd_workbook | complete | 2026-12-23T00:56:26.604164+00:00 to 2026-12-23T00:56:26.604164+00:00 (UTC) |  |
| public_market | complete | 2026-12-23T22:59:40.790483+00:00 to 2026-12-23T22:59:40.790483+00:00 (UTC) |  |
| staffing | complete | 2026-12-01 to 2026-12-01 (UTC) |  |
| enterprise | partial | 2026-12-28T13:17:27+00:00 to 2026-12-28T13:19:11+00:00 (UTC) | VA forecast table (va-forecast) is behind or incomplete; no fully verified observation. government-forecast is behind or incomplete; last verified 2026-12-27T20:11:21+00:00; 869 retained/observed rows. The enterprise collector could not fully refresh government-forecast, va-forecast; the next eligible check can retry unavailable observations. Technical detail: government-forecast: government-forecast partial check: 0 parsed rows, 0 new rows, 869 prior rows retained, 0 same-identity differences kept prior. No full-export verification or removal asserted. Technical detail: Gateway keyword collection: TimeoutError; Gateway VA agency collection: TimeoutError; va-forecast: va-forecast has no verified observation from this check; the next scheduled run will try again. Technical detail: VA public forecast form returned a server error |
| composite_refresh | complete | 2026-12-28T19:20:18Z to 2026-12-28T19:20:18Z (UTC) |  |

Partial, stale or failed source coverage suppresses not_observed rows.
Action rows without a source transaction ID (excluded from transaction-level comparisons): vehicle_action_changes.csv: 0, bwt_action_changes.csv: 0, market_action_changes.csv: 0

| Dataset | Rows | Difference in rows | Added | Fields changed | Not observed |
|---|---:|---:|---:|---:|---:|
| award-actions | 878 | 0 | 0 | 0 | 0 |
| award-relationships | 331 | 0 | 0 | 0 | 0 |
| award-snapshots | 1296 | 0 | 0 | 0 | 0 |
| baselines | 2433 | 0 | 0 | 0 | 0 |
| bwt_action_changes | 0 | 0 | 0 | 0 | 0 |
| county-health | 3850 | 0 | 0 | 0 | 0 |
| county_wage_crosswalk | 3222 | 0 | 0 | 0 | 0 |
| ecec | 3 | 0 | 0 | 0 | 0 |
| eci | 22 | 0 | 0 | 0 | 0 |
| event-evidence | 0 | 0 | 0 | 0 | 0 |
| events | 0 | 0 | 0 | 0 | 0 |
| government-forecast | 869 | 0 | 0 | 0 | 0 |
| historical-vintages | 22 | 0 | 0 | 0 | 0 |
| market_action_changes | 0 | 0 | 0 | 0 | 0 |
| national_workforce | 20 | 0 | 0 | 0 | 0 |
| notice_award_links | 428 | 0 | 0 | 0 | 0 |
| qcew | 6 | 0 | 0 | 0 | 0 |
| recipient_awards | 72 | 0 | 0 | 0 | 0 |
| recipient_subawards | 39 | 0 | 0 | 0 | 0 |
| requirement-documents | 14 | 0 | 0 | 0 | 0 |
| requirement-proposals | 3417 | 0 | 0 | 0 | 0 |
| sam-attachments | 73 | 0 | 0 | 0 | 0 |
| sam-notices | 2433 | 0 | 0 | 0 | 0 |
| sam-revisions | 72 | 0 | 0 | 0 | 0 |
| staffing-market | 4 | 0 | 0 | 0 | 0 |
| vehicle_action_changes | 0 | 0 | 0 | 0 | 0 |
| vehicle_actions | 14177 | 0 | 0 | 0 | 0 |
| vehicle_award_changes | 0 | 0 | 0 | 0 | 0 |
| vehicle_awards | 2291 | 0 | 0 | 225 | 0 |
| vehicle_market_rollup | 174 | 0 | 0 | 0 | 0 |
| vehicle_parents | 212 | 0 | 0 | 0 | 0 |
| vocabulary-coverage_patterns | 7 | 0 | 0 | 0 | 0 |
| vocabulary-geography | 3810 | 0 | 0 | 0 | 0 |
| vocabulary-labor_categories | 4 | 0 | 0 | 4 | 0 |
| vocabulary-occupations | 848 | 0 | 0 | 0 | 0 |
| vocabulary-specialties | 2 | 0 | 0 | 0 | 0 |
| wage-determination | 4679 | 0 | 0 | 0 | 0 |
| workforce | 27 | 0 | 0 | 0 | 0 |

| Data file | Rows | Difference in rows |
|---|---:|---:|
| hub-inputs/awards/award-actions.json | 2174 | 0 |
| hub-inputs/awards/award-relationships.json | 331 | 0 |
| hub-inputs/companions/delivery.json | 1 | 0 |
| hub-inputs/requirements/requirements.json | 3431 | 0 |
| hub-inputs/sam-changes/baselines.ndjson | 2433 | 0 |
| hub-inputs/sam-changes/event-evidence.ndjson | 0 | 0 |
| hub-inputs/sam-changes/events.ndjson | 0 | 0 |
| hub-inputs/sam-details/notices.ndjson | 2433 | 0 |
| hub-inputs/sam/0/51987000012/records.ndjson | 2576 | 0 |
| hub-inputs/sam/1/52152530954/records.ndjson | 2578 | 0 |
| market/ceilings.csv | 200 | 0 |
| market/county-health.csv | 3850 | 0 |
| market/county_wage_crosswalk.csv | 3222 | 0 |
| market/ecec.csv | 3 | 0 |
| market/eci.csv | 22 | 0 |
| market/government-forecast-changes.csv | 1417 | 0 |
| market/government-forecast.csv | 869 | 0 |
| market/historical-vintages.csv | 22 | 0 |
| market/national_workforce.csv | 20 | 0 |
| market/qcew.csv | 6 | 0 |
| market/staffing-market.csv | 4 | 0 |
| market/wage-determination.csv | 4679 | 0 |
| market/workforce.csv | 27 | 0 |
| partner-vocabulary/partner-vocabulary.json | 4671 | 0 |
| watch/bwt_action_changes.csv | 0 | 0 |
| watch/market_action_changes.csv | 0 | 0 |
| watch/notice_award_links.csv | 428 | 0 |
| watch/recipient_awards.csv | 72 | 0 |
| watch/recipient_subawards.csv | 39 | 0 |
| watch/vehicle_action_changes.csv | 0 | 0 |
| watch/vehicle_actions.csv | 14177 | 0 |
| watch/vehicle_award_changes.csv | 0 | 0 |
| watch/vehicle_awards.csv | 2291 | 0 |
| watch/vehicle_market_rollup.csv | 174 | 0 |
| watch/vehicle_parents.csv | 212 | 0 |

Acquisition Gateway VA rows: 697 (including retained keyword/previous rows).
Agency-filter evidence: Department of Veterans Affairs agency filter; all listed pages; 697 listed entries / 28 pages; checked 2026-12-27T20:13:50+00:00

## Largest changes in reported current award value (USD)
No comparable award value changed.

Newly observed VA notices by type: none in the compared observations

Retained previously read requirement documents/lines: {'documents': 12, 'proposals': 3417, 'added_bytes': 1444460}

SAM notice details {'carried': 2299, 'inventory_only': 109, 'unavailable': 25} 
Public extract retained recovered 0 
Inventory solicitation numbers 2338

## Reader projections

Notice-award links: {"excluded": 3843, "excluded_by_status": {"Competing solicitation candidates": 3216, "Conflicting candidate": 627}, "included": 428, "included_by_status": {"Conflicting candidate": 9, "PIID corroborated": 172, "Solicitation candidate": 247}, "total": 4271}
Recipient coverage (separate observation): {"commit": "ca84d9f853240f4e5d0a6c3828eb6b8ee3b8821b", "edition": "edition-2026-12-23-r51445692751", "manifest_sha256": "be08700d2a7406664e7e80201815513f183c7a8ff05d9f161acb1047c8eec4b4", "observed_at": "2026-12-23T21:47:27.378655+00:00", "prime_delivered": 72, "prime_reported": {"contracts": 63, "direct_payments": 0, "grants": 0, "idvs": 9, "loans": 0, "other": 0}, "prime_retrieved": 72, "qualification": "Retained verified all-agency recipient search and subaward observations; current configured-watch recipient rows merged by federal award key. Not a new all-agency search.", "subaward_delivered": 39, "subaward_reported": {"subcontracts": 39, "subgrants": 0}}
VACS parent and order in the vehicle watch: True True
Place of performance (USAspending award profile): {"attempted_profiles": 52, "filled": {"pop_city": 46, "pop_county": 46, "pop_county_fips": 46, "pop_state": 46, "pop_zip5": 46}, "houston": {"CONT_AWD_36C25626N0063_3600_36C10X24D0007_3600": {"pop_city": "Houston", "pop_county": "Harris", "pop_county_fips": "48201", "pop_state": "TX", "pop_status": "filled", "pop_zip5": "77030"}}, "orders": 2079, "orders_with_all": 46, "orders_with_any": 46, "pending_refresh_count": 0, "recipient_states": {"blank at source": 1, "filled": 12, "not fetched": 59}, "sample_mode": "sample", "states": {"blank at source": 0, "filled": 46, "not fetched": 2033}, "test_order": {"pop_city": "Clarksburg", "pop_county": "Harrison", "pop_county_fips": "54033", "pop_state": "WV", "pop_zip5": "26301"}, "top_counties": [{"county": "Fairfax", "county_fips": "51059", "orders": 10, "state": "VA"}, {"county": "Arlington", "county_fips": "51013", "orders": 5, "state": "VA"}, {"county": "District Of Columbia", "county_fips": "11001", "orders": 3, "state": "DC"}, {"county": "San Diego", "county_fips": "06073", "orders": 2, "state": "CA"}, {"county": "Howard", "county_fips": "24027", "orders": 2, "state": "MD"}, {"county": "Montgomery", "county_fips": "24031", "orders": 2, "state": "MD"}, {"county": "Monmouth", "county_fips": "34025", "orders": 2, "state": "NJ"}, {"county": "Buncombe", "county_fips": "37021", "orders": 2, "state": "NC"}, {"county": "Harris", "county_fips": "48201", "orders": 2, "state": "TX"}, {"county": "Windsor", "county_fips": "50027", "orders": 2, "state": "VT"}], "unfetched_reason_counts": {"Historical profile not selected in the user-authorized bounded sample; pending later backfill.": 2050, "Vehicle parent outside order and recipient coverage.": 207}, "verified_profiles": 52}
Exact unfetched award keys and reasons are in edition.json under usaspending_watch.place_of_performance.unfetched_by_reason.
Declared key checks (blank identities reported separately): {"hub-inputs/awards/award-actions.json": {"blank_key_rows": 0, "rows": 878, "unique_nonblank": 878}, "hub-inputs/awards/award-relationships.json": {"blank_key_rows": 0, "rows": 331, "unique_nonblank": 331}, "hub-inputs/companions/delivery.json": {"blank_key_rows": 0, "rows": 1, "unique_nonblank": 1}, "hub-inputs/sam-changes/baselines.ndjson": {"blank_key_rows": 0, "rows": 2433, "unique_nonblank": 2433}, "hub-inputs/sam-changes/event-evidence.ndjson": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "hub-inputs/sam-changes/events.ndjson": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "hub-inputs/sam-details/notices.ndjson": {"blank_key_rows": 0, "rows": 2433, "unique_nonblank": 2433}, "market/county-health.csv": {"blank_key_rows": 0, "rows": 3850, "unique_nonblank": 3850}, "market/county_wage_crosswalk.csv": {"blank_key_rows": 0, "rows": 3222, "unique_nonblank": 3222}, "market/ecec.csv": {"blank_key_rows": 0, "rows": 3, "unique_nonblank": 3}, "market/eci.csv": {"blank_key_rows": 0, "rows": 22, "unique_nonblank": 22}, "market/government-forecast.csv": {"blank_key_rows": 0, "rows": 869, "unique_nonblank": 869}, "market/historical-vintages.csv": {"blank_key_rows": 0, "rows": 22, "unique_nonblank": 22}, "market/national_workforce.csv": {"blank_key_rows": 0, "rows": 20, "unique_nonblank": 20}, "market/qcew.csv": {"blank_key_rows": 0, "rows": 6, "unique_nonblank": 6}, "market/staffing-market.csv": {"blank_key_rows": 0, "rows": 4, "unique_nonblank": 4}, "market/wage-determination.csv": {"blank_key_rows": 0, "rows": 4679, "unique_nonblank": 4679}, "market/workforce.csv": {"blank_key_rows": 0, "rows": 27, "unique_nonblank": 27}, "watch/bwt_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/market_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/notice_award_links.csv": {"blank_key_rows": 0, "rows": 428, "unique_nonblank": 428}, "watch/recipient_awards.csv": {"blank_key_rows": 0, "rows": 72, "unique_nonblank": 72}, "watch/recipient_subawards.csv": {"blank_key_rows": 0, "rows": 39, "unique_nonblank": 39}, "watch/vehicle_action_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/vehicle_actions.csv": {"blank_key_rows": 0, "rows": 14177, "unique_nonblank": 14177}, "watch/vehicle_award_changes.csv": {"blank_key_rows": 0, "rows": 0, "unique_nonblank": 0}, "watch/vehicle_awards.csv": {"blank_key_rows": 0, "rows": 2291, "unique_nonblank": 2291}, "watch/vehicle_market_rollup.csv": {"blank_key_rows": 0, "rows": 174, "unique_nonblank": 174}, "watch/vehicle_parents.csv": {"blank_key_rows": 0, "rows": 212, "unique_nonblank": 212}}

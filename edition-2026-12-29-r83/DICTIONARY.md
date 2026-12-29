# Research edition data dictionary

Monetary values are nominal USD. Identifiers and geographic codes retain leading zeros. Empty values mean unavailable. Each section identifies its source in edition.json.

Change tables retain every comparison row. When previous or current would exceed 1,000 characters, the value is represented as sha256:<64 lowercase hexadecimal characters>;bytes=<UTF-8 byte length>, calculated over the exact original CSV field text before quoting. The full current and previous values remain in their respective edition data files. Literal carriage returns and newlines in shorter values are represented as \r and \n so each change record occupies one physical line.

Baseline change tables compare the underlying SAM notice projection without crawler edition_id, observed_at or evidence at any depth. The raw baselines.ndjson and its evidence are unchanged. Fields like posted_date, last_seen, designation, returned_this_run and solicitation_number remain comparable. Replaying r47 to r48 reduced changed-field rows from 9,011 to 838 (71 added rows unchanged); the comparison file fell from 3,570,918 to 356,620 bytes. These are measured benchmark counts, not a fixed count for subsequent editions.

Requirements delivery includes deduplicated previously read lines for notices whose response deadline has not passed; unknown deadlines are not treated as closed. Each retained proposal links to its version_id and the document's original observed_at. The upstream coverage and source status continue to describe the current retrieval/parsing observation, not retained lines. SUMMARY.md reports carried document/line counts and added feed bytes.

Reader projection: plain_title removes IGF markers before shortening and may be empty. Existing description remains unchanged. Awarding office fills use a uniquely reported office code or inferred PIID prefix when unambiguous; office_name_basis identifies the method. Recipient name current uses the most recent observed profile by UEI, with the Dec 23 separately verified conflicting-name lookup. Recipient all-agency search and subaward observations retain their separate observation date in the source record; they are not a new daily all-agency search. Subaward observation keys hash original cells plus occurrence; identical observations are flagged and must not be summed without duplicate review. Missing rows do not establish no subcontracts. Notice-award links include corroborated and single candidates plus conflicts sharing a solicitation with one of these; excluded counts appear in SUMMARY.md. County wage crosswalk preserves the BD workbook geography and ambiguity. Wage applicability carries printed locality restrictions, including the distinct Maine municipality lists. Blank hourly wages for printed classifications do not mean zero.

Place of performance: appended pop_city, pop_county, pop_county_fips, pop_state and pop_zip5 come only from the USAspending award profile place_of_performance object. County FIPS combines the reported county component with its verified state FIPS when necessary. Both vehicle and recipient awards end with pop_status: filled (at least one observed field), blank at source (successful exact-key profile with no available fields), or not fetched. Older verified values are kept until a changed profile succeeds. Exact unfetched keys/reasons and observation versions appear in the source place_of_performance metadata. No recipient address or awarding office is substituted. Bounded incremental daily profile fetches prioritize reported current end dates, then potential end dates; a potential date is not an extension of staffing or current performance.

SAM delivery folders use their numbered slot and verified workflow run ID. delivery.json lists the exact new paths; each manifest retains its original full folder name. The records, reconciliation and upstream archive identity are unchanged. City and state use text when available; digit-only city values are omitted from city and kept as city_source. Original state object code/name survives in state_source.

Government forecast changes: the entire coverage column and last_listed are observation metadata excluded from opportunity field comparisons. The original coverage text stays intact. change_kind distinguishes coverage-only revisions, substantive fields, first_seen, and not_listed. No historical event is deleted. last_listed advances only for a source-listed record, even in a partial retrieval; a retained unlisted row keeps its last verified date. Legacy rows with no per-row clock remain blank until observed.
The Gateway government forecast is the active VA forecast source. The expressly retired VA form entry is omitted from market/status.json and active enterprise coverage; older published editions remain unchanged.

## SUMMARY.md

Source: edition.
UTF-8 Markdown document.

## changes/award-actions.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| action_id | text | Action id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/award-relationships.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| relationship_id | text | Relationship id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/award-snapshots.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| snapshot_id | text | Snapshot id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/baselines.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| notice_id | text | Notice id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/bwt_action_changes.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| source_transaction_key | text | Source award ID and transaction ID; blank when unavailable |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/county-health.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| release | text | Release |
| county_fips | text | Five-digit Census county FIPS; wage-determination rows can list multiple explicitly named counties separated by semicolons; read the source for local exclusions |
| file | text | File |
| source_field | text | Source field |
| observation_year | text | Observation year |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/county_wage_crosswalk.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| county_fips | text | Five-digit Census county FIPS; wage-determination rows can list multiple explicitly named counties separated by semicolons; read the source for local exclusions |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/ecec.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| period | text | Period |
| population | text | Population |
| component | text | Component |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/eci.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| series | text | Series |
| period | text | Period |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/event-evidence.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| event_id | text | Event id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/events.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| event_id | text | Event id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/government-forecast.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| forecast_id | text | Forecast id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/historical-vintages.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| series | text | Series |
| as_of | text | Reference date or requested historical vintage |
| period | text | Period |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/market_action_changes.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| source_transaction_key | text | Source award ID and transaction ID; blank when unavailable |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/national_workforce.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| soc | text | Standard Occupational Classification code |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/notice_award_links.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| notice_id | text | Notice id |
| federal_award_key | text | Federal award key |
| status | text | Status |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/qcew.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| period | text | Period |
| county_fips | text | Five-digit Census county FIPS; wage-determination rows can list multiple explicitly named counties separated by semicolons; read the source for local exclusions |
| naics | text | North American Industry Classification System code |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/recipient_awards.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| award_key | text | Award key |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/recipient_subawards.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| subaward_observation_key | text | Subaward observation key |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/requirement-documents.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| notice_id | text | Notice id |
| attachment_id | text | Attachment id |
| version_id | text | Version id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/requirement-proposals.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| id | text | Id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/sam-attachments.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| notice_id | text | Notice id |
| attachment_id | text | Attachment id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/sam-notices.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| notice_id | text | Notice id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/sam-revisions.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| notice_id | text | Notice id |
| revision_id | text | Revision id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/staffing-market.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| facility_id | text | Facility id |
| soc | text | Standard Occupational Classification code |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vehicle_action_changes.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| source_transaction_key | text | Source award ID and transaction ID; blank when unavailable |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vehicle_actions.changes.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| source_transaction_key | text | Source award ID and transaction ID; blank when unavailable |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vehicle_award_changes.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| award_id | text | Award id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vehicle_awards.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| award_id | text | Award id |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vehicle_market_rollup.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| vehicle | text | Vehicle |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vehicle_parents.changes.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| vehicle | text | Vehicle |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vocabulary-coverage_patterns.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| code | text | Code |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vocabulary-geography.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| level | text | Level |
| code | text | Code |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vocabulary-labor_categories.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| code | text | Code |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vocabulary-occupations.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| code | text | Code |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/vocabulary-specialties.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| code | text | Code |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/wage-determination.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| determination | text | Determination |
| revision | text | Source document revision number |
| classification | text | Classification |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## changes/workforce.changes.csv

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| period | text | Period |
| agency | text | Agency |
| occupation | text | Occupation |
| measure | text | Measure |
| field | text | Changed field name when a record matched by key |
| previous | text | Field value in the preceding edition or absent record as JSON |
| current | text | Field value in this edition or added record as JSON |

## horizon/manifest.json

Source: composite_refresh.

| Field | Type | Meaning and unit |
|---|---|---|
| editions | array | Editions |
| format | text | Versioned format identifier |
| inputs | object | Inputs |

## horizon/outlook-18097525741.json

Source: composite_refresh.

| Field | Type | Meaning and unit |
|---|---|---|
| awards | object | Awards |
| comparison | object | Comparison |
| definitions | object | Definitions |
| format | text | Versioned format identifier |
| last_success_in_supplied_history | object | Last success in supplied history |
| sam | object | Sam |
| vocabulary | object | Vocabulary |

## horizon/outlook-18182847483.json

Source: composite_refresh.

| Field | Type | Meaning and unit |
|---|---|---|
| awards | object | Awards |
| comparison | object | Comparison |
| definitions | object | Definitions |
| format | text | Versioned format identifier |
| last_success_in_supplied_history | object | Last success in supplied history |
| sam | object | Sam |
| vocabulary | object | Vocabulary |

## hub-inputs/awards/award-actions-manifest.json

Source: bd_workbook.

| Field | Type | Meaning and unit |
|---|---|---|
| schema_version | text | Schema version |
| edition_id | text | Edition id |
| retrieved_at | text | Retrieved at |
| commit | text | Commit |
| export_sha256 | object | SHA-256 hashes of the upstream exports before edition transformations |
| counts | object | Counts |
| coverage | object | Scope and limitations of the observations |
| previous_edition_id | text | Identifier of the preceding published edition |
| dependency_2a_sha256 | text | Dependency 2a sha256 |
| baseline | boolean | Indicates first observed comparison in the upstream series |

## hub-inputs/awards/award-actions.json

Source: bd_workbook.

| Field | Type | Meaning and unit |
|---|---|---|
| schema_version | text | Schema version |
| edition_id | text | Edition id |
| retrieved_at | text | Retrieved at |
| baseline | boolean | Indicates first observed comparison in the upstream series |
| coverage | object | Scope and limitations of the observations |
| actions | array | Actions |
| award_snapshots | array | Award snapshots |
| coverage_history | array | Coverage history |
| counts | object | Counts |

## hub-inputs/awards/award-relationships.json

Source: bd_workbook.

| Field | Type | Meaning and unit |
|---|---|---|
| schema_version | integer | Schema version |
| relationships | array | Relationships |
| shared_solicitations | array | Shared solicitations |
| vehicle_context | array | Vehicle context |
| counts | object | Counts |
| run_id | text | Run id |
| commit | text | Commit |
| as_of | text | Reference date or requested historical vintage |
| coverage | object | Scope and limitations of the observations |

## hub-inputs/awards/manifest.json

Source: bd_workbook.

| Field | Type | Meaning and unit |
|---|---|---|
| schema_version | integer | Schema version |
| built_at | text | Built at |
| run_id | text | Run id |
| commit | text | Commit |
| sam_archive_editions | array | Sam archive editions |
| sources | object | Source register or upstream source references |
| upstream | object | Upstream |
| row_counts | object | Row counts |
| notice_award_matching | object | Notice award matching |
| transaction_keys_by_source | object | Identity rules for each public award source |
| worksite_geography | object | Worksite geography |
| input_sha256 | object | Input sha256 |
| repository_inputs_sha256 | object | Repository inputs sha256 |
| export_sha256 | object | SHA-256 hashes of the upstream exports before edition transformations |
| award_relationships | object | Award relationships |

## hub-inputs/companions/delivery.json

Source: composite_refresh.

| Field | Type | Meaning and unit |
|---|---|---|
| bytes | integer | Size in bytes or the archive byte locator for a SAM attachment |
| checksums_url | text | Checksums url |
| edition_id | text | Edition id |
| feed_sha256 | text | Feed sha256 |
| fetch_url | text | Anonymous raw GitHub catalog ZIP URL |
| url | text | Url |
| wages_sha256 | text | SHA-256 of canonical UTF-8 JSON array of six core wage catalog sections |
| zip_sha256 | text | Zip sha256 |

## hub-inputs/delivery.json

Source: composite_refresh.

| Field | Type | Meaning and unit |
|---|---|---|
| awards | text | Awards |
| code_commit | text | Git commit of the build |
| format | text | Versioned format identifier |
| originals | text | Originals |
| requirements | text | Requirements |
| sam_changes | text | Sam changes |
| sam_editions | array | Sam editions |
| source_pins | object | Source pins |

## hub-inputs/requirements/SHA256SUMS

Source: requirements.
Each row records a SHA-256 digest (64 hexadecimal characters) and relative file path.

## hub-inputs/requirements/requirements.json

Source: requirements.

| Field | Type | Meaning and unit |
|---|---|---|
| archive_sha256 | text | Archive sha256 |
| coverage | object | Scope and limitations of the observations |
| documents | array | Documents |
| edition_id | text | Edition id |
| format | text | Versioned format identifier |
| observed_at | text | Observed at |
| ocr_enabled | boolean | Ocr enabled |
| proposals | array | Proposals |
| run_url | text | Producing GitHub Actions run |
| source_coverage | object | Source coverage |
| unavailable | array | Unavailable |

## hub-inputs/sam/0/52407551062/SHA256SUMS

Source: sam_v1.
Each row records a SHA-256 digest (64 hexadecimal characters) and relative file path.

## hub-inputs/sam/0/52407551062/manifest.json

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| archive_sha256 | text | Archive sha256 |
| artifact_id | integer | Artifact id |
| attachments | object | Attachments |
| descriptions | object | Descriptions |
| discovery | object | Discovery |
| edition_id | text | Edition id |
| fetched_at | text | Fetched at |
| file_sha256 | object | File sha256 |
| format_version | integer | Format version |
| original_folder_name | text | Original full SAM edition directory name before run-ID transport shortening |
| posted_from | text | Posted from |
| posted_to | text | Posted to |
| run_url | text | Producing GitHub Actions run |
| scope | object | Scope |

## hub-inputs/sam/0/52407551062/reconciliation.json

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| current_archive_attachment_refs_verified | integer | Current archive attachment refs verified |
| reconciled_counts | object | Reconciled counts |
| record_counts | object | Record counts |
| recovery_description_records | object | Recovery description records |
| reported_returned_notices_without_inventory | null | Reported returned notices without inventory |
| source_manifest_counts | object | Source manifest counts |

## hub-inputs/sam/0/52407551062/records.ndjson

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| description | object | Description |
| edition_id | text | Edition id |
| evidence | object | Source locators supporting this observation |
| kind | text | Kind |
| notice_id | text | Notice id |
| observed_at | text | Observed at |
| returned_this_run | boolean | Returned this run |
| revision_id | null or text | Revision id |
| sam_url | text | Sam url |
| inventory_grouping | object | Inventory grouping |
| effective_fields | object | Effective fields |
| observed_fields | object | Observed fields |
| previous_revision_id | null | Previous revision id |
| attachment_id | text | Attachment id |
| bytes | null or object | Size in bytes or the archive byte locator for a SAM attachment |
| reason | null or text | Reason |
| source | text | Source |
| status | text | Status |

## hub-inputs/sam/1/52610460853/SHA256SUMS

Source: sam_v1.
Each row records a SHA-256 digest (64 hexadecimal characters) and relative file path.

## hub-inputs/sam/1/52610460853/manifest.json

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| archive_sha256 | text | Archive sha256 |
| artifact_id | integer | Artifact id |
| attachments | object | Attachments |
| descriptions | object | Descriptions |
| discovery | object | Discovery |
| edition_id | text | Edition id |
| fetched_at | text | Fetched at |
| file_sha256 | object | File sha256 |
| format_version | integer | Format version |
| original_folder_name | text | Original full SAM edition directory name before run-ID transport shortening |
| posted_from | text | Posted from |
| posted_to | text | Posted to |
| run_url | text | Producing GitHub Actions run |
| scope | object | Scope |

## hub-inputs/sam/1/52610460853/reconciliation.json

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| current_archive_attachment_refs_verified | integer | Current archive attachment refs verified |
| reconciled_counts | object | Reconciled counts |
| record_counts | object | Record counts |
| recovery_description_records | object | Recovery description records |
| reported_returned_notices_without_inventory | null | Reported returned notices without inventory |
| source_manifest_counts | object | Source manifest counts |

## hub-inputs/sam/1/52610460853/records.ndjson

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| description | object | Description |
| edition_id | text | Edition id |
| evidence | object | Source locators supporting this observation |
| kind | text | Kind |
| notice_id | text | Notice id |
| observed_at | text | Observed at |
| returned_this_run | boolean | Returned this run |
| revision_id | null or text | Revision id |
| sam_url | text | Sam url |
| inventory_grouping | object | Inventory grouping |
| effective_fields | object | Effective fields |
| observed_fields | object | Observed fields |
| previous_revision_id | null | Previous revision id |
| attachment_id | text | Attachment id |
| bytes | null or object | Size in bytes or the archive byte locator for a SAM attachment |
| reason | null or text | Reason |
| source | text | Source |
| status | text | Status |

## hub-inputs/sam-changes/SHA256SUMS

Source: sam_v1.
Each row records a SHA-256 digest (64 hexadecimal characters) and relative file path.

## hub-inputs/sam-changes/baselines.ndjson

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| designation | text | Designation |
| edition_id | text | Edition id |
| evidence | object | Source locators supporting this observation |
| notice_id | text | Notice id |
| observed_at | text | Observed at |
| returned_this_run | boolean | Returned this run |
| sam_url | text | Sam url |
| inventory_grouping | object | Inventory grouping |

## hub-inputs/sam-changes/event-evidence.ndjson

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| after | see source schema | After |
| before | see source schema | Before |
| event_id | see source schema | Event id |

## hub-inputs/sam-changes/events.ndjson

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| edition_id | see source schema | Edition id |
| event_id | see source schema | Event id |
| event_type | see source schema | Event type |
| evidence | see source schema | Source locators supporting this observation |
| kind | see source schema | Kind |
| new_value | see source schema | New value |
| notice_id | see source schema | Notice id |
| observed_at | see source schema | Observed at |
| old_value | see source schema | Old value |
| previous_revision_id | see source schema | Previous revision id |
| revision_id | see source schema | Revision id |
| sam_url | see source schema | Sam url |
| subject | see source schema | Subject |

## hub-inputs/sam-changes/manifest.json

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| baseline_count | integer | Baseline count |
| editions | array | Editions |
| event_count | integer | Event count |
| event_counts | object | Event counts |
| feed_id | text | Feed id |
| feed_version | integer | Feed version |
| file_sha256 | object | File sha256 |
| last_successful_discovery | object | Last successful discovery |
| scope | object | Scope |

## hub-inputs/sam-details/notices.ndjson

Source: sam_v1.

| Field | Type | Meaning and unit |
|---|---|---|
| notice_id | text | Notice id |
| sam_url | text | Sam url |
| details_observed_at | null or text | Details observed at |
| details | object | Details |
| status | text | Status |
| details_source | text | Details source |

## market/ceilings.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| query | text | Query |
| sample | text | Published sampling limits |
| total_hits | decimal | Total hits |
| price_usd_hour | decimal | Observed GSA contract ceiling, USD per hour |
| labor_category | text | Labor category |
| idv_piid | text | Idv piid |
| vendor_name | text | Vendor name |
| education_level | text | Education level |
| min_years_experience | decimal | Minimum experience, years |
| worksite | text | Worksite |
| contract_end | text | Contract end |
| source | text | Source |

## market/county-health.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| release | text | Release |
| county_fips | text | Five-digit Census county FIPS; wage-determination rows can list multiple explicitly named counties separated by semicolons; read the source for local exclusions |
| file | text | File |
| source_field | text | Source field |
| observation_year | text | Observation year |
| value | text | Observation in the unit defined by the source field or named series |
| source | text | Source |
| dictionary | text | Dictionary |

## market/county_wage_crosswalk.csv

Source: bd_workbook.

| Field | Type | Meaning and unit |
|---|---|---|
| county_fips | text | Five-digit Census county FIPS; wage-determination rows can list multiple explicitly named counties separated by semicolons; read the source for local exclusions |
| state | text | State |
| county_name | text | County name |
| dol_geography_labels | text | Dol geography labels |
| dol_wage_area_ids | text | Dol wage area ids |
| dol_wage_areas | text | Dol wage areas |
| crosswalk_status | text | Crosswalk status |
| census_vintage | text | Census vintage |
| dol_wage_edition | text | Dol wage edition |

## market/ecec.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| period | text | Period |
| population | text | Population |
| component | text | Component |
| usd_per_hour_worked | decimal | Employer compensation component, USD per hour worked |
| source | text | Source |

## market/eci.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| period | text | Period |
| industry | text | Industry |
| series | text | Series |
| index | decimal | Published employment cost index, index points |
| year_over_year_pct | decimal | Twelve-month change, percent |
| source | text | Source |

## market/government-forecast-changes.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| observed | text | Observed |
| change | text | Source or edition comparison classification |
| identity | text | Identity |
| prior | text | Prior |
| current | text | Field value in this edition or added record as JSON |
| change_kind | text | Coverage-only observation revision, substantive fields, first_seen, or not_listed |

## market/government-forecast.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| forecast_id | text | Forecast id |
| title | text | Title |
| description | text | Description |
| source | text | Source |
| coverage | text | Scope and limitations of the observations |
| last_listed | text | UTC date last verifiably seen in a source list; blank for retained legacy records without a per-row clock |

## market/historical-vintages.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| series | text | Series |
| as_of | text | Reference date or requested historical vintage |
| returned_vintage | text | Returned vintage |
| period | text | Period |
| value | text | Observation in the unit defined by the source field or named series |
| source | text | Source |

## market/national_workforce.csv

Source: public_market.

| Field | Type | Meaning and unit |
|---|---|---|
| soc | text | Standard Occupational Classification code |
| occupation | text | Occupation |
| annual_median | decimal | National median pay, USD per year |
| employment | decimal | Base-year employment, jobs |
| growth_percent | decimal | Projected change in employment, percent |
| annual_openings | decimal | Average annual openings, openings per year |
| base_year | text | Base year |
| projection_year | text | Projection year |
| geography | text | Geography |
| source | text | Source |

## market/qcew.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| period | text | Period |
| county_fips | text | Five-digit Census county FIPS; wage-determination rows can list multiple explicitly named counties separated by semicolons; read the source for local exclusions |
| county | text | County |
| naics | text | North American Industry Classification System code |
| industry | text | Industry |
| status | text | Status |
| establishments | decimal | Number of establishments |
| employment_month3 | decimal | Employment in the third month, jobs |
| average_weekly_wage | decimal | Average covered weekly pay, USD per week |
| source | text | Source |

## market/staffing-market.csv

Source: staffing.

| Field | Type | Meaning and unit |
|---|---|---|
| facility_id | text | Facility id |
| site | text | Site |
| area | text | Labor-market area code |
| soc | text | Standard Occupational Classification code |
| labor_category | text | Labor category |
| street | text | Street |
| zip | text | Zip |
| facility_source | text | Facility source |
| facility_status | text | Facility status |
| area_title | text | Area title |
| occ_title | text | Occ title |
| h_pct25 | decimal | Local 25th percentile wage, USD per hour |
| h_median | decimal | Local median wage, USD per hour |
| h_pct75 | decimal | Local 75th percentile wage, USD per hour |
| a_median | decimal | Local median wage, USD per year |
| vintage | text | Source release or observation vintage |
| wage_source | text | Wage source |
| checked | text | Date the source was checked |
| wage_status | text | Wage status |

## market/status.json

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| ceilings | object | Ceilings |
| county-health | object | County-health |
| ecec | object | Ecec |
| eci | object | Eci |
| government-forecast | object | Government-forecast |
| historical-vintages | object | Historical-vintages |
| qcew | object | Qcew |
| wage-determination | object | Wage-determination |
| workforce | object | Workforce |

## market/wage-determination.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| determination | text | Determination |
| revision | text | Source document revision number |
| revision_date | text | Revision date |
| classification | text | Classification |
| title | text | Title |
| hourly_wage | decimal | Published wage determination base wage, USD per hour; blank when the printed classification has no rate |
| source | text | Source |
| basis | text | Basis |
| area_name | text | Exact printed area of wage determination; county codes may be unresolved |
| county_fips | text | Five-digit Census county FIPS; wage-determination rows can list multiple explicitly named counties separated by semicolons; read the source for local exclusions |
| fringe_hourly | decimal | Printed ordinary health and welfare fringe USD per hour, blank when unavailable; verify applicable terms |
| applicability | text | Printed locality qualifications by exact wage determination revision; blank when not established |

## market/workforce.csv

Source: enterprise.

| Field | Type | Meaning and unit |
|---|---|---|
| period | text | Period |
| agency | text | Agency |
| occupation | text | Occupation |
| measure | text | Measure |
| count | decimal | Headcount for employment; actions for accessions and separations |
| coverage | text | Scope and limitations of the observations |
| source_version | text | Source version |
| source | text | Source |

## partner-vocabulary/SHA256SUMS

Source: composite_refresh.
Each row records a SHA-256 digest (64 hexadecimal characters) and relative file path.

## partner-vocabulary/partner-vocabulary.json

Source: composite_refresh.

| Field | Type | Meaning and unit |
|---|---|---|
| coverage | object | Scope and limitations of the observations |
| coverage_patterns | object | Coverage patterns |
| crosswalk | object | Crosswalk |
| format | text | Versioned format identifier |
| geography | object | Geography |
| kind | text | Kind |
| labor_categories | object | Labor categories |
| occupations | object | Occupations |
| specialties | object | Specialties |
| upstream | object | Upstream |

## watch/bwt_action_changes.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| vehicle | text | Vehicle |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| award_id | text | Award id |
| piid | text | Order or award procurement instrument identifier |
| award_type | text | Award type |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| action_date | text | Action date |
| modification_number | text | Modification number |
| action_kind | text | Action kind |
| action_type | text | Action type |
| transaction_obligation | decimal | Change in federal obligations for this single transaction, USD |
| description | text | Description |
| awarding_agency | text | Awarding agency |
| awarding_subagency | text | Awarding subagency |
| funding_agency | text | Funding agency |
| naics | text | North American Industry Classification System code |
| psc | text | Product or Service Code |
| scopes | text | Public collector queries that returned the record |
| changed_fields | text | Fields reported changed by the collector |
| award_url | text | Award url |
| source_transaction_key | text | Source award ID and transaction ID; blank when unavailable |

## watch/manifest.json

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| as_of | text | Reference date or requested historical vintage |
| award_profiles | integer | Award profiles |
| baseline | boolean | Indicates first observed comparison in the upstream series |
| baseline_vehicles | array | Vehicles whose first observed profiles and actions are retained as an initial baseline |
| bwt_action_changes | integer | Bwt action changes |
| checked_at | text | Checked at |
| commit | text | Commit |
| config | object | Config |
| date_filters | array | Date filters |
| enrichment | object | Original-action reconciliation counts by vehicle and public date-window outcomes |
| errors | array | Errors |
| export_sha256 | object | SHA-256 hashes of the upstream exports before edition transformations |
| market_action_changes | integer | Market action changes |
| market_queries_completed | array | Market queries completed |
| note | text | Note |
| parent_awards_configured | integer | Parent awards configured |
| parents_checked | integer | Parents checked |
| reader_projection | object | Reader projection |
| retained_history | object | Retained history |
| run_id | text | Run id |
| schema_version | integer | Schema version |
| source | text | Source |
| status | text | Status |
| tables | object | Watch CSV inventory and row counts |
| vehicle_action_changes | integer | Vehicle action changes |
| vehicle_coverage | object | Per-vehicle collection status and counts for configured parents, orders and actions |
| vehicle_transactions | integer | Vehicle transactions |
| vehicles | object | Vehicles |

## watch/market_action_changes.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| vehicle | text | Vehicle |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| award_id | text | Award id |
| piid | text | Order or award procurement instrument identifier |
| award_type | text | Award type |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| action_date | text | Action date |
| modification_number | text | Modification number |
| action_kind | text | Action kind |
| action_type | text | Action type |
| transaction_obligation | decimal | Change in federal obligations for this single transaction, USD |
| description | text | Description |
| awarding_agency | text | Awarding agency |
| awarding_subagency | text | Awarding subagency |
| funding_agency | text | Funding agency |
| naics | text | North American Industry Classification System code |
| psc | text | Product or Service Code |
| scopes | text | Public collector queries that returned the record |
| changed_fields | text | Fields reported changed by the collector |
| award_url | text | Award url |
| source_transaction_key | text | Source award ID and transaction ID; blank when unavailable |

## watch/notice_award_links.csv

Source: bd_workbook.

| Field | Type | Meaning and unit |
|---|---|---|
| notice_id | text | Notice id |
| solicitation_number | text | Solicitation number |
| federal_award_key | text | Federal award key |
| status | text | Status |
| basis | text | Basis |
| piid | text | Order or award procurement instrument identifier |
| recipient_name | text | Recipient name |
| award_date_signed | text | Action date on the uniquely identified original reported action |
| obligated_amount | decimal | Cumulative reported obligations on this award, USD |
| notice_type | text | Notice type |

## watch/recipient_awards.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| award_key | text | Award key |
| piid | text | Order or award procurement instrument identifier |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| parent_awarding_agency_code | text | Parent awarding agency code |
| vehicle | text | Vehicle |
| award_type | text | Award type |
| description | text | Description |
| award_date_signed | text | Action date on the uniquely identified original reported action |
| performance_start | text | Performance start |
| current_end | text | Current end |
| potential_end | text | Potential end |
| obligated_amount | decimal | Cumulative reported obligations on this award, USD |
| base_and_all_options | text | Base and all options |
| awarding_office_name | text | Awarding contracting office name on the original reported action |
| awarding_office_code | text | Awarding contracting office code on the original reported action |
| set_aside | text | Set aside |
| award_url | text | Award url |
| recipient_name | text | Recipient name |
| recipient_uei | text | Recipient Unique Entity Identifier |
| office_name_basis | text | Office name basis |
| pop_city | text | Pop city |
| pop_county | text | Pop county |
| pop_county_fips | text | Pop county fips |
| pop_state | text | Pop state |
| pop_zip5 | text | Pop zip5 |
| pop_status | text | Pop status |

## watch/recipient_subawards.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| prime_recipient_name | text | Prime recipient name |
| prime_recipient_uei | text | Prime recipient uei |
| prime_award_key | text | Prime award key |
| prime_piid | text | Prime piid |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| subaward_number | text | Subaward number |
| subaward_date | text | Subaward date |
| subaward_amount | text | Subaward amount |
| description | text | Description |
| source_url | text | Source url |
| subrecipient_uei | text | Subrecipient uei |
| source_subaward_id | text | Source subaward id |
| subaward_observation_key | text | Subaward observation key |
| identical_observation | text | Identical observation |

## watch/vehicle_action_changes.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| vehicle | text | Vehicle |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| award_id | text | Award id |
| piid | text | Order or award procurement instrument identifier |
| award_type | text | Award type |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| action_date | text | Action date |
| modification_number | text | Modification number |
| action_kind | text | Action kind |
| action_type | text | Action type |
| transaction_obligation | decimal | Change in federal obligations for this single transaction, USD |
| description | text | Description |
| awarding_agency | text | Awarding agency |
| awarding_subagency | text | Awarding subagency |
| funding_agency | text | Funding agency |
| naics | text | North American Industry Classification System code |
| psc | text | Product or Service Code |
| scopes | text | Public collector queries that returned the record |
| changed_fields | text | Fields reported changed by the collector |
| award_url | text | Award url |
| source_transaction_key | text | Source award ID and transaction ID; blank when unavailable |

## watch/vehicle_actions.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| vehicle | text | Vehicle |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| award_id | text | Award id |
| piid | text | Order or award procurement instrument identifier |
| award_type | text | Award type |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| action_date | text | Action date |
| modification_number | text | Modification number |
| action_kind | text | Action kind |
| action_type | text | Action type |
| transaction_obligation | decimal | Change in federal obligations for this single transaction, USD |
| description | text | Description |
| awarding_agency | text | Awarding agency |
| awarding_subagency | text | Awarding subagency |
| funding_agency | text | Funding agency |
| naics | text | North American Industry Classification System code |
| psc | text | Product or Service Code |
| scopes | text | Public collector queries that returned the record |
| award_url | text | Award url |
| source_transaction_key | text | Source award ID and transaction ID; blank when unavailable |
| record_type | text | Record type |

## watch/vehicle_award_changes.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| vehicle | text | Vehicle |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| award_id | text | Award id |
| piid | text | Order or award procurement instrument identifier |
| record_type | text | Record type |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| description | text | Description |
| award_type | text | Award type |
| awarding_agency | text | Awarding agency |
| funding_agency | text | Funding agency |
| obligated_amount | decimal | Cumulative reported obligations on this award, USD |
| performance_start | text | Performance start |
| current_end | text | Current end |
| potential_end | text | Potential end |
| last_date_to_order | text | Last date to order |
| naics | text | North American Industry Classification System code |
| psc | text | Product or Service Code |
| reported_current_value_including_options | decimal | Current award value including exercised options, USD |
| reported_potential_value_including_options | decimal | Potential award value including all options, USD |
| source_last_modified | text | Source last modified |
| changed_fields | text | Fields reported changed by the collector |
| award_url | text | Award url |
| solicitation | text | Solicitation identifier reported in the latest award profile |
| award_date_signed | text | Action date on the uniquely identified original reported action |
| initial_action_key | text | Source transaction key of the original reported award action |
| initial_action_status | text | Exact initial download match, unmatched download, unidentified original action, or unavailable action history |
| initial_action_obligation | decimal | Obligation change on the original award action alone, USD |
| initial_base_and_all_options_value | decimal | Reported base and all options amount on the original award action alone, USD |
| initial_performance_end | text | Performance current end date on the original action; the source does not identify a guaranteed base-only end date |
| awarding_office_name | text | Awarding contracting office name on the original reported action |
| awarding_office_code | text | Awarding contracting office code on the original reported action |
| funding_office_name | text | Funding office name on the original reported action |
| funding_office_code | text | Funding office code on the original reported action |
| number_of_offers_received | decimal | Number of offers on the latest contract data reported in the award profile |
| extent_competed | text | Competition code from the latest reported award profile |
| extent_competed_description | text | Extent competed description |
| fair_opportunity_limited | text | Fair opportunity or limited sources code from the latest reported award profile |
| fair_opportunity_limited_description | text | Fair opportunity limited description |
| type_set_aside | text | Set-aside code from the latest reported award profile |
| type_set_aside_description | text | Type set aside description |
| type_of_contract_pricing | text | Contract pricing code from the latest reported award profile |
| type_of_contract_pricing_description | text | Type of contract pricing description |

## watch/vehicle_awards.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| change | text | Source or edition comparison classification |
| vehicle | text | Vehicle |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| award_id | text | Award id |
| piid | text | Order or award procurement instrument identifier |
| record_type | text | Record type |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| description | text | Description |
| award_type | text | Award type |
| awarding_agency | text | Awarding agency |
| funding_agency | text | Funding agency |
| obligated_amount | decimal | Cumulative reported obligations on this award, USD |
| performance_start | text | Performance start |
| current_end | text | Current end |
| potential_end | text | Potential end |
| last_date_to_order | text | Last date to order |
| naics | text | North American Industry Classification System code |
| psc | text | Product or Service Code |
| reported_current_value_including_options | decimal | Current award value including exercised options, USD |
| reported_potential_value_including_options | decimal | Potential award value including all options, USD |
| source_last_modified | text | Source last modified |
| changed_fields | text | Fields reported changed by the collector |
| award_url | text | Award url |
| solicitation | text | Solicitation identifier reported in the latest award profile |
| award_date_signed | text | Action date on the uniquely identified original reported action |
| initial_action_key | text | Source transaction key of the original reported award action |
| initial_action_status | text | Exact initial download match, unmatched download, unidentified original action, or unavailable action history |
| initial_action_obligation | decimal | Obligation change on the original award action alone, USD |
| initial_base_and_all_options_value | decimal | Reported base and all options amount on the original award action alone, USD |
| initial_performance_end | text | Performance current end date on the original action; the source does not identify a guaranteed base-only end date |
| awarding_office_name | text | Awarding contracting office name on the original reported action |
| awarding_office_code | text | Awarding contracting office code on the original reported action |
| funding_office_name | text | Funding office name on the original reported action |
| funding_office_code | text | Funding office code on the original reported action |
| number_of_offers_received | decimal | Number of offers on the latest contract data reported in the award profile |
| extent_competed | text | Competition code from the latest reported award profile |
| extent_competed_description | text | Extent competed description |
| fair_opportunity_limited | text | Fair opportunity or limited sources code from the latest reported award profile |
| fair_opportunity_limited_description | text | Fair opportunity limited description |
| type_set_aside | text | Set-aside code from the latest reported award profile |
| type_set_aside_description | text | Type set aside description |
| type_of_contract_pricing | text | Contract pricing code from the latest reported award profile |
| type_of_contract_pricing_description | text | Type of contract pricing description |
| plain_title | text | Plain title |
| awarding_office_name_filled | text | Awarding office name filled |
| office_name_basis | text | Office name basis |
| recipient_name_current | text | Recipient name current |
| pop_city | text | Pop city |
| pop_county | text | Pop county |
| pop_county_fips | text | Pop county fips |
| pop_state | text | Pop state |
| pop_zip5 | text | Pop zip5 |
| pop_status | text | Pop status |

## watch/vehicle_market_rollup.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| vehicle | text | Vehicle |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| order_count | decimal | Order count |
| orders_with_amount | decimal | Orders with amount |
| reported_order_obligations | decimal | Sum of observed order obligations with reported amounts, USD |

## watch/vehicle_parents.csv

Source: usaspending_watch.

| Field | Type | Meaning and unit |
|---|---|---|
| vehicle | text | Vehicle |
| parent_piid | text | Parent vehicle procurement instrument identifier |
| recipient | text | Recipient |
| recipient_uei | text | Recipient Unique Entity Identifier |
| ordering_period_start | text | Start date reported in the parent IDV profile |
| ordering_period_end | text | Ordering period end date reported in the parent IDV profile |
| pull_status | text | Complete when the parent, linked order profiles and actions were fetched. Enrichment is reported separately |

## edition.json

Source: edition.

| Field | Type | Meaning and unit |
|---|---|---|
| code_commit | see source schema | Git commit of the build |
| created_at | see source schema | Created at |
| edition_id | see source schema | Edition id |
| excluded | array | Deliberately omitted files with byte sizes and private archive locations |
| files | array | Inventory of published file paths, sizes, hashes and observation grains |
| format | see source schema | Versioned format identifier |
| previous_edition_id | see source schema | Identifier of the preceding published edition |
| run_url | see source schema | Producing GitHub Actions run |
| sources | array | Source register or upstream source references |

## SHA256SUMS

Source: edition.
Each row records a SHA-256 digest (64 hexadecimal characters) and relative file path.

## DICTIONARY.md

Source: edition.
UTF-8 Markdown document.

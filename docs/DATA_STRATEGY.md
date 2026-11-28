# AgroVoice Data Strategy

## Source categories

The registry distinguishes:

- **official_dataset**: government or institutionally published official data,
- **external_api**: licensed or public provider data,
- **farmer_submitted**: data supplied by a user,
- **laboratory**: laboratory measurements,
- **sensor**: device or station measurements,
- **model_generated**: versioned model outputs,
- **expert_reviewed**: reviewed documents or agronomic rules.

Source category does not imply correctness. Every source must pass quality and usage review.

## Structured source registry

The `data_sources` table or equivalent registry stores:

- `source_id`
- `source_name`
- `publisher_or_authority`
- `official_url_or_provider`
- `dataset_or_api_description`
- `source_category`
- `geographic_coverage`
- `temporal_coverage`
- `license_and_usage_restrictions`
- `retrieval_method`
- `update_frequency`
- `validation_status`
- `quality_status`
- `last_successful_update`
- `supported_use_cases`
- `attribution_text`
- `reviewer`
- `reviewed_at`
- `ingestion_status`
- `notes`

Source version tables also retain downloaded or ingested snapshot ID, request or retrieval timestamp, schema/version, checksum or immutable snapshot reference, and validity period.

No source is marked approved or integrated until reviewed.

## Required data categories

| Category | Initial registry requirement |
|---|---|
| India administrative geography | Source, authority, state/district hierarchy, effective dates, boundaries or codes |
| Crop catalogue and varieties | Canonical names, crop identifiers, synonyms, season scope, source |
| Soil properties | Soil type and texture definitions, measurement definitions, units, provenance |
| Crop-specific soil requirements | Reviewed crop and variety requirements associated with geography and season |
| Agro-climatic regions | Official or expert-reviewed zone definitions and mapping |
| Agricultural seasons and sowing windows | Region-specific calendar or seasonal rules with source and effective period |
| Historical weather | Station or grid provider, spatial coverage, period, units, quality |
| Weather forecasts | Provider, horizon, update cadence, uncertainty, license |
| Rainfall and water availability | Historical or observed rainfall and district/plot water context |
| Agricultural market observations | Market, crop/variety, date, units, price type, source |
| Expert-reviewed agronomic rules | Rule owner, evidence, review, applicability, valid period |

These categories are research and coverage requirements; they are not claims that a source is identified or approved.

## Provenance fields

Every evidence record stores:

- source ID and source-version ID,
- publisher or provider,
- retrieval/request time,
- observation/publication time,
- valid-from and valid-to,
- ingested time,
- freshness status,
- license terms,
- geographic and temporal coverage,
- data quality status,
- review status.

Farmer-submitted values are stored separately in meaning from official, laboratory, sensor, external, or model-generated values.

## Missing and outdated data

- Missing data is explicit and must not receive fabricated values.
- Stale data is tagged and excluded according to domain policy.
- The recommendation engine displays stale or missing information.
- Required missing information can trigger additional-information or insufficient-data responses.
- Source-level data gaps must be visible in administrative coverage reports.

## Conflicting sources

The platform must preserve all valid source records and choose a winner only according to a documented precedence policy.

Precedence may consider source authority, observation time, spatial precision, temporal validity, measurement method, and review state. No conflict resolution may silently replace the original records.

## Provider outages

- Provider calls use bounded timeouts and retry limits.
- Provider outages are classified and surfaced.
- Valid cached observations may be used only within freshness policy.
- Stale cache use is labeled.
- Recommendation processing continues only when remaining evidence is sufficient.
- Outage metadata is not an agricultural confidence signal.

## Units and normalization

- Preserve original units and values.
- Define canonical units by measurement type.
- Convert compatible units with explicit conversion metadata.
- Reject unsupported or ambiguous units.
- Never imply precision greater than the source.

## Geographic coverage

Source coverage must include country, state, district, subdistrict, and locality granularity where known.

Different source grids and boundaries must be stored as provider-specific references. The platform must not silently map a source to a different boundary without an explicit coverage mapping.

## Licensing

License and usage restrictions are enforced before ingestion and redistribution. Restricted sources may be stored without public exposure or excluded from public recommendations.

An integration is incomplete until attribution and supported-use requirements are documented.

## Provider adapters

Each adapter defines:

- canonical interface,
- authentication and credential handling,
- timeout and retry policy,
- pagination and rate limit behavior,
- unit conversion,
- geographic mapping,
- freshness policy,
- conflict and duplicate handling,
- licensing,
- error classification,
- provider audit output.

## Quality gates

- required fields and types,
- range and unit validation,
- timestamp and freshness checks,
- geographic applicability,
- temporal applicability,
- duplicate detection,
- contradiction detection,
- source and review status,
- expert approval for public agricultural rules.

## Test and seed data

Synthetic data may exist only as clearly labeled test fixtures and must never be used as an agricultural fact or training set.

Production catalogues and rules contain only records with source and review provenance.

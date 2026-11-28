# AgroVoice Database Design

## Database baseline

PostgreSQL is the system of record. PostGIS is deferred until plot geometry or spatial operations are required. Migration framework and ORM decisions remain in Phase 2.

## Phase 1 essential entities

Phase 1 and the database foundation should include only foundational identity, geography, farm, source, catalogue, and recommendation concepts.

| Entity | Purpose |
|---|---|
| `users` | Authentication identity and account lifecycle |
| `farmer_profiles` | Farmer attributes, language, and preferences |
| `farms` | Farm ownership and management context |
| `farm_plots` | Plot identity, location references, and optional coordinates |
| `states` | India state hierarchy and stable codes |
| `districts` | Districts associated with states and effective periods |
| `subdistricts` | Block or taluk records |
| `villages` | Village records and applicable parent hierarchy |
| `agro_climatic_zones` | Verified zone definitions and source |
| `crops` | Canonical crops and external identifiers |
| `crop_varieties` | Optional variety records |
| `growing_seasons` | Season names and calendar scope |
| `data_sources` | Source registry metadata |
| `source_versions` | Published source or dataset snapshots |
| `expert_reviews` | Review status and reviewer/audit metadata |
| `agronomic_rules` | Versioned rules |
| `recommendation_requests` | Input snapshot and engine request metadata |
| `recommendation_results` | Ranked result, coverage, and limitations |
| `recommendation_items` | Eligible and excluded crop outcomes |
| `audit_events` | Security and administrative audit trail |

## Later or dependent entities

| Entity | Introduced for |
|---|---|
| `soil_measurements` | Verified soil observation storage |
| `weather_observations` | Historical and current weather |
| `weather_forecasts` | Forecast ingestion |
| `water_availability` | Irrigation and rainfall context |
| `crop_requirements` | Source-attributed regional crop requirements |
| `market_observations` | Source-attributed market prices |
| `farm_activities` | Crop, sowing, harvest, input, and cost records |
| `crop_health_observations` | Images and diagnosis review state |
| `knowledge_documents` | Reviewed question-answering content |

These are separate modules and may be implemented after the foundational engine dependencies.

## Key relationships

- A user has at most the profile relationship selected by authentication policy.
- A farmer has many farms.
- A farm has many plots.
- A plot resolves to optional state, district, subdistrict, and village records.
- A plot may have optional coordinates or geometry.
- Soil, weather, water, and farm activity records belong to the appropriate plot or location.
- A recommendation request belongs to one farmer and optionally one plot.
- A recommendation result belongs to a request and stores engine/package versions.
- Recommendation items reference crops or varieties and preserve rule and explanation snapshots.
- All crop requirements and agronomic rules reference source and review records.
- Source ingestions reference source and source-version records.

## Primary and foreign keys

- Use UUID primary keys for externally identifiable records.
- Use stable codes for geography and verified crop identifiers where one is authoritative.
- Foreign keys must enforce mandatory relationships.
- Mutable descriptive links must use foreign keys and effective dates instead of duplicating names.
- Soft-delete primary entities where audit or historical references require it.
- Hard deletion may be supported only for privacy workflows after legal/retention review.

## Measurement model

Numerical measurements use:

- canonical unit,
- original value and unit,
- value range or uncertainty,
- observed time,
- ingested time,
- valid-from and valid-to,
- source type,
- source and source-version reference,
- validation status,
- quality or freshness status.

Source types must be distinct: `farmer_submitted`, `laboratory`, `sensor`, `official_dataset`, `external_api`, `model_generated`, `expert_reviewed`.

Model-generated values must never occupy observation tables without model and model-version provenance.

## Source and provenance

`data_sources` stores the source registry. `source_versions` stores downloaded datasets or provider snapshots. Evidence-bearing records link to source and source-version records and retain retrieval and observation times.

Missing provenance is invalid for public evidence or recommendation rules.

## Version history

Agronomic rule sets, crop requirements, and score configurations require immutable version records. A recommendation stores:

- engine implementation version,
- rule package version,
- applied rule IDs,
- score method version,
- weight configuration version,
- source-version IDs,
- input snapshot,
- output snapshot.

Administrative regions and seasonal records also retain effective dates and source references.

## Input snapshots

The recommendation request stores a JSON or relational snapshot sufficient to reproduce:

- plot geography,
- soil values,
- season and target sowing period,
- weather and water context,
- rotation and preferences,
- provenance and freshness flags,
- missing fields.

Original source records remain immutable. The snapshot is retained for explainability and audit.

## Validation and constraints

- Use database constraints for primary keys, foreign keys, enums, nonnegative counters, and guaranteed invariants.
- Use application/Pydantic validation for agricultural range interpretation.
- Store unit and type values in controlled dictionaries.
- Add unique constraints for source identifiers and immutable version keys.
- Use no fabricated defaults that appear to be measured observations.
- Add soft-delete and effective dates only where historical integrity requires them.

## Referential integrity

All user/plot/object relationships require foreign keys and ownership indexes. Recommendation evidence references source records, rule records, crop records, and model records as applicable.

No cascade delete should remove historical recommendation evidence. Privacy deletion is implemented through documented account/record workflows.

## Indexing

Index foreign keys, ownership columns, status, effective dates, observation timestamps, source freshness, and recommendation creation time.

Geography tables require code and parent indexes. Crop and variety lookup require stable code and source indexes. Weather and market time series require source, location, crop or category, and observation-time indexes.

Partition only large weather, forecast, market, or audit tables after actual volume requires it.

PostGIS point or polygon indexes are deferred until PostGIS is enabled.

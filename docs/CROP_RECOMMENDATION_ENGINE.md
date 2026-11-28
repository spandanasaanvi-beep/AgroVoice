# Crop Recommendation Engine

## Responsibility

The engine creates traceable crop recommendations from a plot and target growing context. It must not produce real agricultural facts, thresholds, scores, yields, or recommendations until supported by the source registry and expert-review workflow.

## Processing pipeline

```mermaid
flowchart LR
    R[Request and plot snapshot] --> V[Schema and domain validation]
    V --> Q[Freshness, provenance and conflict quality gate]
    Q --> G[Resolve geography, zone and season]
    G --> C[Apply validated hard constraints]
    C --> P[Score ranking preferences]
    P --> X[Coverage and tie calculation]
    X --> E[Explanation and limitation assembly]
    E --> S[Persist request, result and provenance]
```

## Input specification

### Soil measurements

- pH and other numerical soil measurements require a canonical unit or unitless status.
- Soil texture, soil type, drainage, nutrient values, and organic carbon use controlled vocabularies or explicitly typed values.
- Measurement source must distinguish farmer-submitted, laboratory, sensor, official dataset, or model-generated.
- Observed, received, valid-from, valid-to, and freshness timestamps are retained.
- Apparent units, ranges, precision, uncertainty, and conflicting measurements are checked against measurement-type definitions.

### Location and agro-climatic context

- Plot geography must resolve to the most specific available administrative leaf.
- Direct coordinates are optional; no coordinate is inferred as a real plot measurement.
- State, district, subdistrict, and village are resolved through versioned administrative records.
- Agro-climatic zone is added only from a verified mapping or verified plot context.
- Historical administrative boundary changes must not silently alter a historical recommendation.

### Season and sowing date

- Season and target sowing date or period are explicit.
- Regional sowing windows are stored as source-attributed rule data, not hardcoded constants.
- A recommendation request records the season rule version used.
- If a date or region falls outside verified coverage, the engine warns and may reduce eligibility or coverage.

### Rainfall and temperature

- Historical and forecast values require source, provider, period, spatial resolution, measurement unit, and freshness.
- Stale data is excluded or marked according to source policy.
- Forecast uncertainty is reported, not converted into fabricated certainty.
- Missing data is never represented as a climate average without attribution.

### Irrigation and water availability

- Water source and irrigation availability use controlled values.
- Water suitability is source-attributed and associated with geography, crop, or season where applicable.
- Rain-fed and irrigated cases are distinguished.
- Unknown water availability produces a warning or data requirement rather than a perfect assumption.

### Rotation and preferences

- Previous crop and farm history are optional where implemented.
- Rotation compatibility is a ranking preference unless a reviewed rule classifies it as a hard constraint.
- Farmer preferences may include crop type or risk tolerance, but must not remove essential agronomic constraints.
- Preference values are stored in the recommendation snapshot and do not alter source-derived hard constraints.

## Validation rules

Every input includes:

- canonical value and unit
- source type
- source identifier
- measured or observed time
- ingested time
- valid-from and valid-to period
- freshness status
- validation status
- uncertainty or quality status when supplied or measured

Validation must:

- reject invalid types and unknown units,
- convert compatible units to canonical units with the original retained,
- reject impossible values according to measurement-specific technical bounds,
- distinguish syntactically valid but scientifically uncertain values,
- detect conflicting or stale values,
- preserve the original farmer and provider submissions,
- prevent model-generated values from being mistaken for observations.

Numerical thresholds below these boundaries require expert-reviewed sources and must be marked pending validation until they are approved.

## Hard constraints and ranking preferences

### Hard constraints

A hard constraint is a source-attributed rule that makes a crop unsuitable for a validated condition. Examples may include incompatible regional or seasonal scope, but no numerical crop threshold is established here.

A crop with a failed hard constraint:

- is ineligible,
- is included in the excluded-crop response,
- may not have its score increased by other factors.

Rules require source, geography or season applicability, valid period, review state, engine/rule version, and owner.

### Ranking preferences

Ranking preferences compare crops that passed all applicable hard constraints. Candidates may be compared using:

- verified soil suitability,
- temperature and rainfall suitability,
- water availability,
- sowing-window fit,
- rotation benefit,
- market accessibility,
- farmer preference.

Weights and cutoffs are configuration, not agricultural facts. No weight may be applied until it is explicitly approved or marked pending validation.

## Scoring specification

The initial score is a **relative suitability score**, not a probability of yield, success, or profit.

The engine must:

1. evaluate only factors having valid candidate and input data;
2. normalize factor outcomes using published, versioned methods;
3. apply only versioned configuration weights;
4. ensure missing factors are not assigned full or perfect values;
5. calculate coverage as evaluated applicable factors divided by applicable factors;
6. include score coverage and data-quality warnings in the response;
7. preserve decimal precision only where the source and method support it;
8. round presentation for understandable communication rather than false precision.

Coverage and score should not be combined into an invented confidence percentage. Uncertainty and coverage are separate fields.

Tie handling:

- preserve stable candidate order,
- sort by score descending,
- break ties by stable candidate identifier or rule-defined preference,
- never invent a hidden crop preference.

The formula and weight configuration are stored by version. The initial formula must be validated before any public value is presented.

## Insufficient-data behavior

The response is determined by essential criterion coverage:

| Situation | Behavior |
|---|---|
| Essential inputs are valid and applicable rules exist | Return eligible and excluded ranked crops |
| Essential inputs are valid, but optional context is missing or stale | Return recommendations with explicit warnings and reduced coverage |
| Essential inputs cannot be resolved for reliable filtering | Request missing information or return `INSUFFICIENT_DATA` |
| A required regional rule set is unavailable | Do not infer rules; return insufficient coverage |
| Verified providers are unavailable | Use only stored data if still valid; otherwise warn or return insufficient data |

The API must distinguish `recommendations_available`, `recommendations_with_warnings`, `additional_information_required`, and `insufficient_data`.

Missing data is excluded from positive evidence and cannot receive a perfect score.

## Regional and seasonal rules

Every rule set contains:

- geography scope,
- agro-climatic scope,
- season and sowing-period scope,
- crop and optional variety scope,
- valid-from and valid-to dates,
- source references,
- review status,
- rule and package version,
- reviewer and review time.

Rules are matched to the plot and season. The engine records every candidate rule set and unmatched requirement. Administrative and agro-climatic changes do not rewrite historical results.

## Explainability

Every response exposes:

- evaluated input factors,
- rule identifiers and rule version,
- eligible crops,
- excluded crops and failed hard constraints,
- positive and negative ranking reasons,
- missing or stale factors,
- suitability score, method, and coverage,
- data sources and freshness,
- engine and package versions,
- limitations and expert-review status.

## ML evolution

ML may augment ranking only after authentic and approved data exists. ML outputs cannot override hard constraints and must provide model, model version, calibration, coverage, uncertainty, and out-of-distribution behavior.

No model may be trained on fabricated or randomly generated agricultural observations.

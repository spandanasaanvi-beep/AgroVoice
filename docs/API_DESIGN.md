# AgroVoice API Design

## API baseline

FastAPI provides REST JSON APIs. Public resources use `/api/v1`. Authentication and administrative resources may use separate route prefixes and authorization scopes.

The API contract is provisional until implementation; no endpoint is an implemented feature merely because it is documented.

## Resource contracts

### Authentication

Proposed resources:

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/logout`
- `POST /api/v1/auth/password-reset/request`
- `POST /api/v1/auth/password-reset/confirm`

The mechanism is unresolved. Contracts must cover credential validation, refresh or session rotation, logout, account status, rate limiting, password recovery, consent, and logout behavior before implementation.

### Farmer profiles

- `GET /api/v1/farmers/me`
- `PATCH /api/v1/farmers/me`
- `GET /api/v1/farmers/me/preferences`
- `PUT /api/v1/farmers/me/preferences`

The caller may access only their own profile unless a documented administrative policy applies.

### Geography

- `GET /api/v1/geography/states`
- `GET /api/v1/geography/states/{stateId}/districts`
- `GET /api/v1/geography/districts/{districtId}/subdistricts`
- `GET /api/v1/geography/subdistricts/{subdistrictId}/villages`

Responses include stable code, display name, parent, language names where available, and effective period. Completeness is not implied.

### Farms and plots

- `GET|POST /api/v1/farms`
- `GET|PATCH|DELETE /api/v1/farms/{farmId}`
- `GET|POST /api/v1/farms/{farmId}/plots`
- `GET|PATCH|DELETE /api/v1/plots/{plotId}`

Plots include area, unit, soil linkage, geographic reference, optional coordinates, and soft-deletion status. Object-level ownership is mandatory.

### Soil measurements

- `GET|POST /api/v1/plots/{plotId}/soil-measurements`
- `GET|PATCH|DELETE /api/v1/soil-measurements/{measurementId}`

Requests require measurement type and canonical or original unit. Responses include source type, provenance, observation time, valid period, freshness, validation status, uncertainty, and review status.

### Weather

- `GET /api/v1/locations/{locationId}/weather/current`
- `GET /api/v1/locations/{locationId}/weather/observations`
- `GET /api/v1/locations/{locationId}/weather/forecasts`

Location IDs may represent administrative or provider locations. Responses must include provider, source, unit, period, freshness, and outage/stale status.

### Market observations

- `GET /api/v1/market/observations`

Filters include market, crop or variety, date range, and optional geography. Responses include price type and unit, observation date, source, freshness, coverage, and license/attribution summary.

## Recommendation endpoint

`POST /api/v1/plots/{plotId}/recommendations`

### Required inputs

- season identifier or canonical season
- target sowing date or sowing period
- authorization for the plot

The endpoint may inherit verified plot, soil, geography, and water context. It must clearly indicate which values came from stored observations and which are request values.

### Optional inputs

- target date override
- water or irrigation context
- rainfall or temperature context
- previous crop
- farmer preferences
- crop or variety preference
- additional soil values
- explicit request for recalculation

Optional values are treated as request observations and retain source type `farmer_submitted` unless a verified provider supplies them.

### Validation behavior

- Pydantic validates required types and representation.
- Domain validation validates units and allowed enums.
- Location and season resolution is performed against the database.
- Outdated or conflicting values are warnings or blockers according to engine policy.
- Invalid unknown IDs return `404` or `403` according to privacy policy.
- Invalid values return `422` with field and measurement details.
- Missing essential fields return `422` or `INSUFFICIENT_DATA` when they are valid optional request fields but essential for the engine.

### Response structure

```json
{
  "recommendation_id": "uuid",
  "status": "recommendations_available",
  "created_at": "timestamp",
  "plot_id": "uuid",
  "engine": {
    "implementation_version": "string",
    "rule_package_version": "string",
    "score_method_version": "string",
    "weight_configuration_version": "string"
  },
  "input_snapshot": {
    "geography": {},
    "season": {},
    "soil": [],
    "weather": [],
    "water": [],
    "preferences": {}
  },
  "eligible_crops": [
    {
      "crop_id": "uuid",
      "crop_name": "canonical name",
      "variety_id": null,
      "suitability_score": null,
      "score_scale": "relative",
      "score_method": "method identifier",
      "data_coverage": 0.0,
      "positive_reasons": [],
      "negative_reasons": [],
      "warnings": [],
      "sowing_window": null
    }
  ],
  "excluded_crops": [
    {
      "crop_id": "uuid",
      "crop_name": "canonical name",
      "reasons": [
        {
          "rule_id": "string",
          "code": "HARD_CONSTRAINT_FAILED",
          "message": "source-supported explanation",
          "source_ids": []
        }
      ]
    }
  ],
  "missing_information": [],
  "stale_information": [],
  "sources": [],
  "limitations": [],
  "review_status": "pending_or_reviewed"
}
```

`null` score values are valid and must be used until a validated method exists. Field names are contractual examples, not implementation claims.

### Insufficient-data response

The endpoint may return `200` with:

```json
{
  "recommendation_id": "uuid",
  "status": "insufficient_data",
  "missing_information": [],
  "eligible_crops": [],
  "excluded_crops": [],
  "limitations": [],
  "sources": [],
  "engine": {}
}
```

It must not return `200` with an apparently complete ranked result when essential input or applicable rules are unavailable.

## Recommendation history

- `GET /api/v1/plots/{plotId}/recommendations`
- `GET /api/v1/recommendations/{recommendationId}`

History preserves engine/rule/source versions and input/output snapshots. Repeated reads must not be altered by later rule changes.

## Request conventions

- Pydantic models define all request and response shapes.
- Unknown fields are rejected or explicitly handled.
- Units and timestamps are explicit.
- UUID identifiers represent domain records.
- UTC timestamps use ISO 8601.
- Agricultural calendar dates use an explicit date type.
- Pagination uses bounded cursor or offset behavior.
- Bulk operations require limits and idempotency.

## Consistent error format

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Human-readable summary",
    "details": [],
    "correlation_id": "..."
  }
}
```

- `400`: malformed or semantically invalid request
- `401`: missing or invalid authentication
- `403`: caller lacks object or administrative authorization
- `404`: resource not found or intentionally hidden
- `409`: conflicting state
- `422`: Pydantic or domain validation failure
- `429`: throttled request
- `503`: required provider or database dependency unavailable

Provider failure must not expose provider credentials or provider internals.

## Security and API versioning

- Private resources require authentication.
- Plot and farm resources require ownership checks.
- Recommendations require plot authorization.
- CORS uses an explicit allowlist.
- Request and upload sizes are bounded.
- OpenAPI documents all response and error schemas.
- Contract tests validate frontend and backend interoperability.
- Breaking changes require a new API version.

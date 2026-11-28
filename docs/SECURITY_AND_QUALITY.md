# AgroVoice Security and Quality

## Development and production separation

### Development requirements

- typed configuration,
- secret-free defaults,
- local-only test accounts and providers,
- dependency manifests and scanners,
- unit, integration, contract, and migration tests,
- structured local logs,
- no real personal or agricultural data in fixtures.

### Production release requirements

- HTTPS and trusted proxy configuration,
- verified authentication and recovery,
- resource authorization,
- secret manager or equivalent,
- backup and restore verification,
- metrics and alerting,
- audit retention,
- dependency and container scanning,
- documented rollback,
- agricultural expert validation.

## Authentication and authorization

- Use established password and session/token libraries.
- Do not implement custom cryptographic protocols.
- Hash passwords with an adaptive password hash.
- Rotate sessions or refresh tokens according to selected authentication design.
- Add brute-force and credential rate limits.
- Verify identity or account recovery flows according to product policy.
- Implement role checks for administration and object ownership checks for farmer resources.
- Verify plot, farm, recommendation, soil, and farm-record ownership on every operation.
- Deny cross-farmer access even if a resource ID is known.

Authentication approach remains unresolved until identity and deployment choices are finalized.

## Personal and agricultural data protection

- Minimize collected identity and location data.
- Distinguish public knowledge from private farm observations.
- Define retention and deletion periods for accounts, voice, images, measurements, recommendations, and logs.
- Restrict exports and reports to authorized farmers or administrators.
- Encrypt backups and sensitive service communication.
- Store credentials outside source control.
- Log no passwords, tokens, full request bodies, voice transcripts, or unnecessary plot measurements.
- Document consent for optional voice, location, images, and analytics.

## Secrets management

- Production secrets are supplied by environment or a secret manager.
- `.env.example` contains names only, never credentials.
- Provider credentials are provider-specific and least privileged.
- Token signing secrets and database credentials are rotated under a documented process.
- Secret values must not appear in logs, CI output, or source.

## API security

- HTTPS and trusted proxy configuration.
- Explicit CORS allowlist.
- Request, JSON, and upload size limits.
- Pydantic and domain validation.
- Parameterized SQL through repository/ORM.
- Rate limits on authentication, recommendations, uploads, and provider-backed requests.
- Generic authentication errors.
- Consistent error responses with correlation IDs.
- Security headers and frontend CSP.
- File type, content, and malware controls for future image uploads.

## Audit logging

Audit authentication changes, profile changes, farm and plot mutations, data-source approvals, rule changes, administrative access, recommendation creation, provider configuration changes, and data deletion.

Audit events must include actor, action, target, time, and outcome. Sensitive payload values are excluded or minimized.

## Input validation

- Validate HTTP types and required fields with Pydantic.
- Validate units, ranges, enums, freshness, location, and season in domain logic.
- Preserve original values and units.
- Reject impossible values.
- Mark uncertain values instead of inventing certainty.
- Validate external provider responses at the adapter boundary.
- Store schema and provider versions.

## Dependency and build management

- Dependency manifests and reproducible locks.
- Automated vulnerable dependency scanning.
- Supply-chain review for new providers and build packages.
- CI build and lint gates.
- No package installation or dependencies are declared by the architecture task itself.

## Automated testing

Minimum:

- unit tests for domain, units, rules, scoring, and missing-data behavior,
- PostgreSQL integration and migration tests,
- provider adapter contract tests,
- API contract and authorization tests,
- frontend build and component tests,
- end-to-end core workflows,
- security tests for cross-farmer access and rate limits.

Agricultural data fixtures must be clearly synthetic and must never be displayed as real results.

## Agricultural expert validation

Public:

- crop requirements,
- hard constraints,
- regional and seasonal rules,
- sowing windows,
- soil and water guidance,
- fertilizer and treatment guidance,
- crop health guidance.

require source citations, expert review, review status, effective period, and traceable rule versions.

Agricultural safety reviews must cover false exclusions, false inclusions, stale climate data, unsupported treatment information, false score precision, and language ambiguity.

## Recommendation quality

- Hard constraints cannot be overridden by scores.
- Missing factors cannot receive full evidence credit.
- Score formulas and weights are documented and versioned.
- Scores are relative and never represented as probability or guaranteed yield.
- Eligibility, explanations, coverage, sources, freshness, and limitations are returned.
- Insufficient data must not be converted into a recommendation.

## Data freshness and provider monitoring

- Every provider and source has update and freshness policy.
- Stale and unavailable data are detectable.
- Critical provider outage triggers alerts.
- Provider errors are classified.
- Cached data is labeled and only used within policy.
- Administrative coverage and source update dashboards are planned as later operational features.

## Backup and recovery

- Document PostgreSQL backup schedule, retention, encryption, restore, and ownership.
- Test restore and migration rollback.
- Define recovery objectives for production only after hosting selection.
- Verify that source snapshots and recommendation provenance are included.

## Release gates

Development gate:

- build and lint,
- unit/integration/contract tests,
- migration checks,
- secret scanning,
- dependency scan,
- basic route authorization.

Production gate additionally requires:

- security review,
- agricultural expert review,
- accessibility and low-bandwidth checks,
- restore test,
- monitoring and alert verification,
- source coverage/freshness verification,
- rollback test,
- documented limitations.

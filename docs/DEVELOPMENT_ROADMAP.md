# AgroVoice Development Roadmap

## Phase 1: Backend foundation and project configuration

**Objectives**
- Establish Python 3.12/FastAPI application structure.
- Establish React/TypeScript/Vite project boundaries.
- Configure typed environment settings and secrets.
- Establish linting, formatting, testing, health checks, CI, and API error conventions.

**Deliverables**
- Backend application package and configuration.
- API health routes and one minimal contract test.
- Dependency manifest and lock strategy.
- Frontend build configuration with no fabricated agriculture UI.
- Architecture Decision Records for unresolved Phase 1 choices.

**Dependencies**
- Repository and environment decisions.
- Authentication approach selected enough to define private-route scaffolding.

**Testing**
- Backend startup and health tests.
- Frontend build and lint.
- Configuration validation.
- Automated CI baseline.

**Acceptance**
- Reproducible backend and frontend setup.
- No application logic presented as agricultural functionality.
- Secrets are excluded from source control.

## Phase 2: Database foundation and migrations

**Objectives**
- Establish PostgreSQL schema and migration workflow.
- Implement foundational identity, geography, farm, source, catalogue, and audit entities.
- Define soft deletion and effective-period conventions.

**Deliverables**
- ORM and migration framework setup.
- Migration upgrade and rollback procedure.
- Essential entity constraints and repositories.
- Database test environment.

**Dependencies**
- Phase 1 configuration.
- Database and ORM ADR decisions.

**Testing**
- Migration upgrade/downgrade.
- Referential integrity and ownership constraints.
- Transaction and repository tests.

**Acceptance**
- Schema can be reproduced and rolled back.
- No essential recommendation data exists without provenance.

## Phase 3: Agricultural data foundation and source registry

**Objectives**
- Implement structured source, source-version, provenance, review, and ingestion records.
- Add missing, stale, conflict, and licensing states.
- Create administrative geography ingestion interfaces.

**Deliverables**
- Source registry APIs or administrative workflows.
- Provider-neutral ingestion interfaces.
- Unit normalization definitions.
- Coverage and freshness reporting.

**Dependencies**
- Phase 2.
- Source research and data licensing review.

**Testing**
- Provenance completeness.
- Unit conversion.
- Stale/conflict detection.
- Geographic and temporal coverage.
- Restricted-source access behavior.

**Acceptance**
- No source is marked approved or integrated without documented verification.
- Synthetic data is clearly excluded from production records.

## Phase 4: Crop catalogue and expert-reviewed regional rules

**Objectives**
- Create crop and variety catalogue.
- Load only verified India geography and crop records.
- Implement independent rule packages, applicability, review, and version history.

**Deliverables**
- Catalogue and review workflows.
- Regional and seasonal rule schema.
- Source-attributed crop requirements.
- Seed/research coverage reports.

**Dependencies**
- Phase 3.
- Expert reviewers and verified sources.

**Testing**
- Rule effective-period and geography tests.
- Review-state gates.
- Version and source traceability.
- Negative cases for unsupported or contradictory rules.

**Acceptance**
- Public rules have source, applicability, review status, and version.
- No fabricated crop thresholds or sowing facts.

## Phase 5: Crop recommendation engine

**Objectives**
- Implement input validation, snapshots, hard filtering, ranking, coverage, explanations, and insufficiency handling.

**Deliverables**
- Recommendation domain module and application service.
- Engine and score method version records.
- REST endpoints and recommendation history.
- Explainability and provenance response.

**Dependencies**
- Phase 4 and a minimum approved data/rule set.
- Plot and soil records may be needed before complete recommendation inputs.

**Testing**
- Hard-constraint exclusion.
- Missing/stale input behavior.
- Unit and provenance validation.
- Tie handling.
- Coverage and rule version tests.
- Insufficient-data outcomes.
- Authorization and snapshot immutability.

**Acceptance**
- A weighted score cannot override a failed hard constraint.
- No result claims probability or guarantee.
- Eligible and excluded crops are traceable to rules and sources.

## Phase 6: Farmer, farm and plot management

**Objectives**
- Implement authentication, profile, preferences, farms, plots, and ownership.
- Connect plots to geography and soil records.

**Deliverables**
- Private farmer/profile APIs.
- Farm and plot APIs.
- Soil measurement API.
- Object-level authorization.
- Frontend flows for core management.

**Dependencies**
- Phase 1 identity decision.
- Phase 2 database.
- Recommendation inputs may depend on plot and soil entities.

**Testing**
- Ownership and cross-farmer access.
- Account lifecycle.
- Soil units and provenance.
- Geographic hierarchy and soft deletion.
- End-to-end profile-to-recommendation flow.

**Acceptance**
- A farmer can manage only their own farms and plots.
- All plot measurements retain provenance and units.

## Phase 7: Weather, irrigation, fertilizer, crop health and market intelligence

**Objectives**
- Integrate verified context and supporting modules behind provider interfaces.
- Ensure every output is source attributed and freshness aware.

**Deliverables**
- Weather adapter and storage.
- Irrigation and water context.
- Fertilizer guidance from reviewed rules.
- Crop health triage with uncertainty.
- Market observation records and UI.

**Dependencies**
- Phase 3 source registry.
- Phase 5 recommendation integration.
- Verified providers and expert guidance.

**Testing**
- Provider contract and outage tests.
- Stale-data fallback.
- Source attribution.
- Crop health uncertainty and expert referral.
- Market unit, date, and geography handling.

**Acceptance**
- No module is marked live without verified provider or source coverage.
- Supporting guidance cannot contradict core recommendation constraints.

## Phase 8: Multilingual, voice and advanced AI features

**Objectives**
- Add configured languages and accessibility.
- Add verified knowledge retrieval.
- Consider voice and ML only after data and engine quality are demonstrated.

**Deliverables**
- Translation resources and language fallback.
- Speech-to-text/text-to-speech adapters.
- Verified knowledge retrieval and citations.
- Optional evaluated ML/advisory models.

**Dependencies**
- Stable APIs and reviewed knowledge.
- Privacy, provider, accessibility, and model validation.

**Testing**
- Language fallback and accessibility.
- Citation and provenance.
- Voice privacy and transcription failure.
- ML shadow testing and out-of-distribution behavior.

**Acceptance**
- Advanced AI never bypasses source review or hard constraints.
- No ML capability is public until evidence, evaluation, and agricultural review are complete.

## Cross-phase production gates

Each phase must pass migration, security, test, accessibility, monitoring, and rollback criteria applicable to the phase. Phase 9 is an aggregate production validation, not a reason to defer basic testing.

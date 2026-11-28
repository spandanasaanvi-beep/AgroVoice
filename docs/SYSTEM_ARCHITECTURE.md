# AgroVoice System Architecture

## Architectural style

AgroVoice uses a modular monolith, initially deployed as separate React and FastAPI applications with PostgreSQL as the system of record. This avoids distributed-system complexity while preserving module boundaries.

The architecture does not establish that any external service or ML capability exists. Provider and model integrations remain optional until verified.

## Layers

```mermaid
flowchart TB
    U[Farmer / Administrator] --> FE[React + TypeScript]
    FE --> ROUTER[FastAPI v1 Routers]
    ROUTER --> APP[Application Services]
    APP --> AUTH[Authentication and Authorization]
    APP --> DOMAIN[Agricultural Domain Modules]
    DOMAIN --> REPO[Repository Interfaces]
    REPO --> DB[(PostgreSQL)]
    DOMAIN --> PROVIDER[Provider Interfaces]
    PROVIDER --> ADAPTER[External Provider Adapters]
    ADAPTER --> EXT[Verified External Systems]
    DOMAIN --> ML[Optional Model Adapters]
    ROUTER --> OBS[Logging, Metrics and Audit]
```

## Component responsibilities

### API routers

- Parse HTTP requests and produce HTTP responses.
- Invoke Pydantic schemas and application services.
- Apply authentication dependencies.
- Map application/domain errors to consistent HTTP errors.
- Must not contain recommendation algorithms or provider-specific logic.

### Application services

- Coordinate use cases across repositories and domain modules.
- Perform authorization checks that require resource ownership.
- Build transactions and background-job requests.
- Return typed application results to routers.

### Domain modules

Domain modules own agricultural rules and workflows, for example farmers, farms, geography, soil, crop recommendation, weather, irrigation, fertilizer, market, crop health, and knowledge.

The crop recommendation module owns:

- input completeness assessment,
- region and season rule resolution,
- hard-constraint filtering,
- ranking,
- explanation assembly,
- coverage and limitation reporting,
- snapshot and provenance assembly.

### Repositories

- Translate domain operations into database operations.
- Preserve transaction boundaries and referential integrity.
- Expose typed interfaces to application/domain code.
- Contain SQL and ORM specifics, not agricultural recommendation policy.

### Data providers and adapters

- Expose provider-neutral interfaces for weather, market, geography, soil, and later model services.
- Convert external schemas to canonical domain values.
- Normalize units and provenance.
- Enforce timeouts, retry limits, licensing constraints, and stale-data behavior.
- Never return provider data directly to a router.

### Database

PostgreSQL is the system of record. PostGIS is **not mandatory** for the first implementation.

PostGIS becomes justified when the product must:

- store plot polygons or points as spatial data,
- perform point-in-polygon administrative or agro-climatic joins,
- query nearby points or regions,
- calculate plot areas or spatial overlap.

Administrative hierarchy and plot location should be designed as normal relational entities first. Coordinates may be stored as nullable longitude/latitude fields until spatial operations justify PostGIS.

### Authentication and authorization

Authentication answers who the caller is. Authorization answers whether they may access or mutate an identified resource. Every private farmer, farm, plot, recommendation, and farm-record route requires object-level checks.

Administrative authorization is role based and may additionally be resource scoped.

### Background jobs

Background jobs are deferred until repeatable workloads justify them. Potential uses are provider ingestion, stale-data checks, notifications, image analysis, report export, and periodic forecast or market refresh.

The proposed Phase 1 choice is no application job broker; jobs may use FastAPI background tasks only for optional, noncritical local work. Durable ingestion and notification queues require a separately justified broker and worker deployment.

### Observability

- Structured application logs with correlation IDs
- Health/readiness endpoints
- Request metrics and error metrics
- Database and provider dependency checks
- Audit events for authentication and administrative mutations
- Recommendation engine, rule, source, and provider outcome metadata
- Alerting for stale or unavailable critical data

Sensitive values must be excluded from logs.

## Backend structure

```text
backend/
  app/
    api/v1/
    core/
    modules/
      farmer/
      farm/
      geography/
      soil/
      crop_recommendation/
      weather/
      irrigation/
      fertilizer/
      market/
      knowledge/
    data/
      repositories/
      migrations/
    integrations/
      providers/
    ml/
  tests/
```

The frontend uses feature-oriented modules and typed API clients. Agricultural-specific UI and API contracts must not leak domain assumptions into shared components.

## Architecture decision records

### ADR-1: Python dependency management

- **Settled for implementation guidance**: use a Python 3.12 project with a root or backend dependency manifest and lock or export mechanism.
- **Reason**: reproducible builds and explicit dependency review.
- **Alternatives**: Poetry, PDM, pip-tools.
- **Trade-off**: each tool changes workflow and lock semantics; no choice is final until repository setup begins.
- **Phase**: required for Phase 1.

### ADR-2: FastAPI application structure

- **Settled direction**: package-based application factory in `app/main.py`, versioned routers, Pydantic models, and lifespan-managed resources.
- **Reason**: modular maintenance and testable startup.
- **Alternatives**: monolithic `main.py`, ASGI framework replacement.
- **Trade-off**: initial structure is more files but prevents route-level coupling.
- **Phase**: required for Phase 1.

### ADR-3: Database and ORM

- **Proposed**: PostgreSQL with SQLAlchemy 2.x as the initial ORM, if it is selected after reviewing migration and async requirements.
- **Alternatives**: SQLModel, raw SQL, asyncpg.
- **Trade-off**: SQLAlchemy adds abstraction; raw SQL is lighter but has weaker model reuse.
- **Phase**: decision must be made in Phase 2.

### ADR-4: Migration framework

- **Proposed**: Alembic.
- **Reason**: compatibility with SQLAlchemy and common PostgreSQL workflows.
- **Alternatives**: Liquibase, manual SQL.
- **Trade-off**: Liquibase is independent of Python ORM but adds tooling; manual migrations do not scale.
- **Phase**: required for Phase 2.

### ADR-5: Authentication approach

- **Unresolved**: verify whether opaque server sessions or signed access/refresh tokens best fit deployment and threat model.
- **Alternatives**: self-hosted credentials, external identity provider.
- **Trade-off**: external providers reduce implementation cost but introduce vendor and privacy dependencies.
- **Phase**: baseline must be selected before private API implementation.

### ADR-6: Environment configuration

- **Settled direction**: typed environment settings, `.env.example`, secret-free defaults, and explicit required production settings.
- **Alternatives**: untyped environment dictionaries, external secret manager.
- **Trade-off**: secret managers improve production security but may be deferred for local development.
- **Phase**: required for Phase 1.

### ADR-7: Testing framework

- **Proposed**: pytest for Python, React Testing Library and Vitest or an agreed existing runner for frontend behavior.
- **Alternatives**: unittest, Jest.
- **Trade-off**: extra frontend tooling is not required until frontend behavior exists.
- **Phase**: backend baseline required in Phase 1.

### ADR-8: Logging and monitoring

- **Settled baseline**: structured logs and Prometheus-compatible metrics plus a host-provided log exporter.
- **Alternatives**: vendor APM or OpenTelemetry-first deployment.
- **Trade-off**: vendor neutrality reduces lock-in; a vendor platform reduces operational setup.
- **Phase**: baseline in Phase 1, production stack chosen later.

### ADR-9: PostgreSQL and PostGIS

- **Settled**: PostgreSQL for Phase 1; PostGIS deferred until plot geometry or spatial queries are required.
- **Alternatives**: geometry files or external GIS providers.
- **Trade-off**: external GIS could reduce local schema complexity but creates data synchronization and licensing concerns.
- **Phase**: PostGIS can be deferred.

### ADR-10: Background task strategy

- **Settled for now**: begin without durable workers.
- **Alternatives**: Celery, Redis queues, managed jobs.
- **Trade-off**: durable workers improve retries and scale but add infrastructure before a demonstrated need.
- **Phase**: durable jobs deferred until provider ingestion or exports are implemented.

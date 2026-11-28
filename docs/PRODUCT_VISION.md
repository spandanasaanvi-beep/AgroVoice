# AgroVoice Product Vision

## Status and scope

AgroVoice is a **fresh, India-first** evidence-driven agricultural decision-support platform. It must not reuse or claim compatibility with a previous AgroVoice 2.0 architecture.

This document distinguishes:

- **Settled product direction**: crop recommendation is the central capability.
- **Proposed implementation choices**: platform modules and technology boundaries.
- **Unresolved decisions**: verified data coverage, authentication, providers, and expert-review processes.

## Purpose

AgroVoice helps farmers make better, evidence-based decisions by combining location, soil, weather, water, crop science, farm history, market context, and verified agricultural knowledge.

The platform is designed for farmers with varying technical knowledge and must progressively support Indian states and languages as verified data becomes available.

## Core outcomes

- Receive ranked crop options for a farm, plot, and target growing season.
- Understand which hard constraints excluded a crop.
- Understand which verified factors supported a recommendation.
- Identify missing, stale, conflicting, or uncertain inputs.
- Access relevant soil, water, weather, agronomic, market, and farm-record information.
- Interact through accessible, low-bandwidth, multilingual interfaces.

## Central capability

Crop recommendation is the architectural priority. Other modules improve or enable it:

1. Soil intelligence supplies and validates soil measurements.
2. Weather and climate intelligence supplies rainfall and temperature context.
3. Geography supplies administrative and agro-climatic context.
4. Water intelligence supplies irrigation availability and constraints.
5. Farm history supplies plot and rotation context.
6. Expert knowledge supplies reviewed crop requirements and rules.
7. Market information may affect preferences when verified and suitable.

Recommendation must be presented as decision support, not a guarantee of yield, profit, treatment success, or crop suitability.

## Functional scope

- Farmer registration and profile management
- India geographic hierarchy and plot management
- Soil measurements and soil assessments
- Rule-based, explainable crop recommendation
- Weather observations, forecasts, rainfall, and alerts
- Irrigation and water guidance
- Fertilizer and nutrient guidance
- Crop health triage with uncertainty and expert referral
- Source-attributed market observations
- Farm activities and downloadable records
- Voice and multilingual question answering using verified sources
- Notifications and administrative data management

## Agricultural principles

- Hard suitability constraints must be supported by credible, reviewed evidence.
- Missing or uncertain data must not be replaced with invented measurements.
- Scores must be clearly defined, relative, and not represented as probabilities or guarantees.
- Recommendations must identify sources and data freshness.
- Expert-reviewed knowledge and automated recommendations may not bypass data-quality checks.
- Regional and seasonal rules must be independently versioned.

## India-first geographic model

The geographic hierarchy is:

`India -> State -> District -> Subdistrict/Block/Taluk -> Village -> Farm -> Plot`

Administrative records must support stable codes and effective dates because names and boundaries may change. Coordinates use WGS84. Agro-climatic zone membership may be derived from geographic data or stored with an explicit source and validity period.

PostGIS and nationwide spatial coverage are not assumed. Administrative selection must be usable before any spatial geometry feature is implemented.

## Progressive expansion

The platform expands in verified coverage increments. It must display which geography, seasons, crops, and data types are supported rather than suggesting nationwide completeness.

The initial implementation does not claim:

- complete state and district coverage,
- complete crop or variety coverage,
- verified soil or crop requirement datasets,
- live weather or market providers,
- validated ML predictions,
- complete language or voice coverage.

## Success criteria

The product is considered successful when farmers and experts can trace a recommendation to the plotted location, season, evaluated inputs, rule or data versions, sources, freshness, limitations, and clear decision support language.

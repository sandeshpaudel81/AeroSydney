# Sydney Airports Flight Analytics

> A self-updating analytics pipeline and Power BI dashboard tracking flights at Sydney's two airports: Western Sydney International (WSI) and Sydney Airport (SYD).

<!-- TODO: add a dashboard screenshot here once Phase 5 is done -->

## Why this project

<!-- TODO: 2–3 sentences. WSI opened to passengers on 25 October 2026. What questions does this project answer? -->

## Business questions

1. How fast is WSI growing (flights, routes, airlines per week)?
2. What share of Sydney's flights does WSI carry?
3. Is WSI more or less punctual than SYD?
4. Is WSI using its no-curfew advantage (11pm–6am flights)?
5. How do the two route networks differ?

## Architecture

<!-- TODO: add docs/architecture.png and a one-line description of each step -->

| Layer | Tool |
| --- | --- |
| Source | <!-- TODO: which flight API? --> |
| Ingestion | Python |
| Storage | PostgreSQL (<!-- TODO: Neon / Supabase -->) |
| Transform | dbt Core |
| Orchestration | GitHub Actions |
| Visualisation | Power BI |

## Key findings

<!-- TODO (Phase 7): 3–5 findings, each one sentence with a number and a "so what" -->

## How to run it

<!-- TODO: setup steps — clone, create venv, install requirements, copy .env.example to .env, run the script -->

## Data coverage

| Flight dates (Sydney local) | Status |
| --- | --- |
| 13 Nov – 2 Dec 2026 | ✅ Ingested and transformed by the daily pipeline |
| From 3 Dec 2026 | ⚠️ Missing: the daily run failed after the AeroDataBox API quota hit 100% |

The failures stopped at the `ingest` job, so `transform` never ran on partial data and the marts still hold the last good build (up to 2 Dec). Charts that run past 2 Dec will show a gap for these dates; it's an ingestion outage, not a real drop in flights. Once the quota resets, the missing dates can be backfilled one at a time with a manual run of the workflow (`flight_date` input).

## Limitations and next steps

<!-- TODO: data history start date, API coverage, codeshare handling, what you'd add next -->
Passenger flights only. Cargo flights are excluded at ingestion (withCargo=false in the AeroDataBox request), so movement counts and night-time (curfew-window) activity exclude freighters. This understates WSI's overnight activity, since it operates 24/7 as a freight hub.

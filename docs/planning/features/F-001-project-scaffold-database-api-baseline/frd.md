# F-001: Project scaffold, database and API baseline

The two-part application exists and runs: a FastAPI REST API with its PostgreSQL 16 database and a React front end, in one repository, runnable locally with Docker Compose and deployable to the shared develop server, with the API conventions, security baseline, logging, health endpoint and test harnesses every later feature builds on.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| setup | 1 | must | L / Standard | 1 day of IRIS run time (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §5.4: the application is available during office hours, 08:00 to 20:00 on working days; short maintenance outside those hours is acceptable
- BRD-001 §6.2: out of scope for this phase — no sign-in, no host notifications, no pre-registration, no badge printing, main office only, no mobile app
- BRD-001 §7: about 150 initial hosts entered by hand (assumption); IT provides hosting on the internal network (assumption); the application follows the company's technical standards in the TDD (constraint)
- TDD-001 §2: single-page front end talking to a REST API over HTTP; the API owns all data in one PostgreSQL database; no other service, no message broker
- TDD-001 §3: one git repository, `audit_desk_app`, with `backend/` and `frontend/`; README explains install, run and test
- TDD-001 §4.1: Python 3.12, FastAPI, SQLAlchemy 2, Alembic, Pydantic, pytest against real PostgreSQL, uv
- TDD-001 §4.2: React 18, TypeScript, Vite, React Router, plain CSS modules, Vitest + React Testing Library, npm
- TDD-001 §4.3: PostgreSQL 16; every schema change is an Alembic migration; timestamps UTC, shown in Asia/Kolkata
- TDD-001 §6: endpoints under /api/v1 exchanging JSON; lists support limit/offset returning items and total; one error shape with 400/404/409; OpenAPI published and front-end types generated from it
- TDD-001 §7: CORS restricted by configuration; all input validated by the API; secrets from environment variables; mobile numbers masked in logs and error messages
- TDD-001 §8: structured JSON logs to standard output, one line per request; GET /api/v1/health reports database reachability
- TDD-001 §9: local environment via docker compose and npm run dev with VITE_API_BASE_URL; develop environment as the same Compose setup on a shared internal server; CI provided by the platform team (assumption)
- TDD-001 §10: every API endpoint tested for success and validation; every screen has a component test; uv run pytest and npm test must pass before merge
- TDD-001 §11: the front end's initial load is under 500 KB of JavaScript, gzipped; list endpoints answer in under 300 ms with 40,000 visits and the screens' filters get database indexes (the endpoint-level work is realized by F-003 and F-004)

## Source requirements

- BRD-001-R014
- BRD-001-R015
- BRD-001-R016
- BRD-001-R017
- BRD-001-R018
- BRD-001-R019
- BRD-001-R020
- BRD-001-R021
- BRD-001-R022
- BRD-001-R023
- TDD-001-R001
- TDD-001-R002
- TDD-001-R003
- TDD-001-R004
- TDD-001-R005
- TDD-001-R006
- TDD-001-R010
- TDD-001-R011
- TDD-001-R012
- TDD-001-R013
- TDD-001-R014
- TDD-001-R015
- TDD-001-R016
- TDD-001-R017
- TDD-001-R018
- TDD-001-R019
- TDD-001-R020
- TDD-001-R021
- TDD-001-R022
- TDD-001-R023
- TDD-001-R024
- TDD-001-R025
- TDD-001-R026
- TDD-001-R027

## Why these belong together

- The repository layout, both technology stacks, the database engine and the two environments form one scaffold that cannot be shown working piece by piece: the API skeleton cannot run without its PostgreSQL service, and the front-end scaffold cannot be tested without its build and test toolchain.
- The /api/v1 conventions (JSON, pagination, error shape, OpenAPI) and the security baseline are properties of the same API skeleton, so they are built and tested together with it.
- The health endpoint, structured logging and the two test commands are the proof the scaffold works, and cannot be tested separately from it.

## Acceptance criteria

- `docker compose up` in `backend/` starts PostgreSQL 16 and the API; `npm run dev` in `frontend/` starts the front end pointed at the local API.
- `GET /api/v1/health` reports whether the database can be reached, and the API logs one structured JSON line per request.
- `GET /api/v1/openapi.json` serves the API description, and the front end's API types are generated from it.
- An unknown path and a validation failure both return the one error shape, with 404 and 400 respectively; list responses use the items-plus-total shape.
- CORS accepts only the front end's origin by configuration; the database password comes from environment variables; a mobile number in a log or error message is masked.
- `uv run pytest` runs against a real PostgreSQL database and `npm test` runs Vitest; both pass on the empty scaffold.
- The develop environment runs the same Compose setup on the shared internal server.

## Applicable NFRs

- BRD-001 §5.4: availability during office hours 08:00–20:00 on working days
- TDD-001 §7: CORS restriction, API-side validation, secrets from environment variables, mobile numbers masked in logs
- TDD-001 §10: endpoint and screen test coverage; tests must pass before merge
- TDD-001 §11: front-end initial load under 500 KB JavaScript gzipped

## Out of scope

- No domain tables: the hosts and visits tables are created by F-002 and F-003 with their features.
- No sign-in, host notifications, pre-registration, badge printing, other offices or a mobile app (BRD-001 §6.2; none is built anywhere in this plan).
- CI pipelines are provided by the platform team and are not built here (TDD-001 §9).

## Depends on

- Nothing; this is the setup FRD of wave 1.

## Provides

- The `audit_desk_app` repository scaffold with `backend/` and `frontend/`, the running API skeleton under /api/v1 with its conventions and OpenAPI description, PostgreSQL 16 via Compose with the Alembic migration baseline, the front-end scaffold with generated API types, both test commands, and the deployable develop environment.

## Estimate evidence

- Signals: 32 requirements (9 BRD, 23 TDD); 1 migration tree (Alembic baseline); 5 contracts/endpoints (/api/v1 JSON conventions, pagination, error shape, OpenAPI, health); 2 environments (local Docker Compose, develop server); security and availability NFRs with their own tests; 2 assumptions (IT hosting, platform CI).
- Existing code: not applicable — new project, no baseline (`openspec/specs/` does not exist) and the repository held no source code.
- Assumptions: IT provides hosting on the internal network (BRD-001-R022); the platform team provides CI (TDD-001-R022). If either is wrong, only the develop deployment is affected, not the scaffold itself.

## Verdict

ready

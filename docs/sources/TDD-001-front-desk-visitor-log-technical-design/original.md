# Technical Design Document: Front Desk Visitor Log

| | |
|---|---|
| Document | TDD-FDVL |
| Version | 1.0 |
| Related BRD | BRD-FDVL v1.0 |
| Prepared by | Solution Architect, Internal Tools |

## 1. Purpose

This document records the technical standards and architecture the Front Desk Visitor Log must follow. It does not repeat the business requirements; see BRD-FDVL.

## 2. Architecture overview

The application is a single-page web front end that talks to a REST API over HTTP on the internal network. The API owns all data, stored in one PostgreSQL database. There is no other service and no message broker.

```
Reception PC browser  ->  Front end (static files)  ->  REST API  ->  PostgreSQL
```

## 3. Repository

The application lives in one git repository, `audit_desk_app`, with two top-level folders:

| Folder | Holds |
|---|---|
| `backend/` | The REST API, database migrations and the API's tests |
| `frontend/` | The single-page application and its tests |

The repository's README explains how to install, run and test both parts locally.

## 4. Technology stack

### 4.1 Back end

- Python 3.12 with FastAPI.
- SQLAlchemy 2 for data access and Alembic for schema migrations.
- Pydantic models for request and response validation.
- pytest for tests, run against a real PostgreSQL database, not mocks.
- Dependency management with `uv`.

### 4.2 Front end

- React 18 with TypeScript, built with Vite.
- React Router for navigation.
- Plain CSS modules; no component library.
- Vitest and React Testing Library for tests.
- Dependency management with npm.

### 4.3 Database

- PostgreSQL 16.
- Every schema change is an Alembic migration in `backend/`; no manual changes to the database.
- Timestamps are stored in UTC (`timestamptz`) and shown to users in the office time zone, Asia/Kolkata.

## 5. Data model

The application holds two kinds of record.

| Entity | Main fields |
|---|---|
| Host | id, full name, department, work email (unique), phone extension, active flag, created and updated times |
| Visit | id, visitor full name, company, mobile number, purpose, host id, badge number, check-in time, check-out time, late check-out flag |

A visit always refers to one host. Hosts are deactivated, never deleted, so that every visit keeps its host.

## 6. API conventions

- All endpoints are under `/api/v1` and exchange JSON.
- Lists support `limit` and `offset` and return `{ "items": [...], "total": n }`.
- Errors use one shape: `{ "error": { "code": "...", "message": "..." } }`, with HTTP 400 for validation, 404 for unknown records and 409 for conflicts.
- The API publishes its OpenAPI description at `/api/v1/openapi.json`; the front end's API types are generated from it.

## 7. Security baseline

- The API accepts requests only from the front end's origin (CORS restricted by configuration).
- All input is validated by the API, whatever the front end has checked.
- Secrets (the database password) come from environment variables, never from the repository.
- Mobile numbers are masked in logs and error messages.

## 8. Logging and health

- The API writes structured JSON logs to standard output, one line per request, with method, path, status and duration.
- The API exposes `GET /api/v1/health`, which reports whether the database can be reached.

## 9. Environments

- **Local:** `docker compose up` in `backend/` starts PostgreSQL 16 and the API; `npm run dev` in `frontend/` starts the front end and points it at the local API through a `VITE_API_BASE_URL` setting.
- **Develop:** the same Docker Compose setup on a shared internal server, used for review and QA.
- A continuous integration pipeline is provided by the platform team for all internal tools and is not part of this project.

## 10. Testing

- Every API endpoint has tests covering its success path and its validation errors.
- Every screen has at least one component test of its main path.
- `uv run pytest` and `npm test` must pass before any change is merged.

## 11. Performance

- List endpoints must answer in under 300 ms with 40,000 visits in the database; add database indexes for the filters the screens use.
- The front end's initial load must be under 500 KB of JavaScript, gzipped.

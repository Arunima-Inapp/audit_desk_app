| 4 | F-004 | Visit history and audit export | feature | F-003 | 3 | day 14 || 3 | F-003 | Visitor check-in, in-building list and check-out | feature | F-001, F-002 | 4 | day 11 || 2 | F-002 | Host list management | feature | F-001 | 3 | day 7 || 1 | F-001 | Project scaffold, database and API baseline | setup | — | 4 | day 4 |# Feature Plan: Front Desk Visitor Log

Business requirement: **Front Desk Visitor Log** (main source BRD-001; TDD-001 belongs to the same business requirement).

## Mode

**new** — the project had no `docs/planning/plan.json` and no baseline (`openspec/specs/` does not exist; the repository held only a README), so this plan is built from scratch from the registered sources BRD-001 and TDD-001.

## Business requirement

This run registers two documents that belong to **one business requirement**: the BRD (BRD-001, "Front Desk Visitor Log — Business Requirements" v1.0) is the main source, and the TDD (TDD-001, "Front Desk Visitor Log — Technical Design" v1.0) is recorded with `part_of: BRD-001`. The Features tab will show one BRD with its features.

## Setup

The sources state the project setup themselves, so no PO setup questions were needed. **F-001** (kind: setup) builds everything the other features need before they can run: the `audit_desk_app` repository with `backend/` and `frontend/`, the Python 3.12 / FastAPI / SQLAlchemy 2 / Alembic / pytest back end, the React 18 / TypeScript / Vite front end, PostgreSQL 16 via Docker Compose for the local and develop environments, the `/api/v1` API conventions with OpenAPI type generation, the security baseline, structured logging, the health endpoint, and both test commands. The TDD states the CI pipeline is provided by the platform team and is not part of this project (TDD-001-R022).

## Features by wave

All days are **IRIS run time only and exclude approvals and working hours**; each FRD's estimate is its own duration once started and does not include the days of the features it depends on.

| Wave | ID | Feature | Kind | Depends on | Days (IRIS run time) | Earliest done |
|---|---|---|---|---|---|---|
| 1 | F-001 | Project scaffold, database and API baseline | setup | — | 1 | day 1 |
| 2 | F-002 | Host list management | feature | F-001 | 1 | day 2 |
| 3 | F-003 | Visitor check-in, in-building list and check-out | feature | F-001, F-002 | 2 | day 4 |
| 4 | F-004 | Visit history and audit export | feature | F-003 | 1 | day 5 |

Earliest-done days follow each feature's dependency chain: F-002 starts after F-001 ends (day 5) and runs into day 7; F-003 starts after F-002 ends (day 8) and runs into day 11; F-004 follows it and finishes on day 14.

## Dependencies

- F-002 uses the repository, API conventions, database and environments F-001 provides.
- F-003 uses the active-hosts lookup F-002 provides: the host must be chosen from active hosts at check-in. It also creates the visits table.
- F-004 reads only the visit data F-003 provides, so it is a separate FRD that depends on F-003.

## Waived questions and open assumptions

No question was waived. One question was asked and answered (see `questions.md`): the BRD's §5.3 role-based visibility of mobile numbers cannot be enforced without sign-in (§6.2 rules sign-in out for this phase); the Product Owner chose to accept network-level control (locked reception PC on the internal network, mobile numbers never in logs). This affects **F-003**.

Two assumptions from the sources remain organisational facts, not plan decisions: the IT department provides hosting on the internal network (BRD-001 §7), and the platform team provides CI (TDD-001 §9).

## Verdict

**ready** — see the summary confirmed by the Product Owner before commit.

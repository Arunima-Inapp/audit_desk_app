# F-002: Host list management

The facilities administrator maintains the list of hosts: they add, edit, deactivate and search hosts, and a deactivated host is no longer offered at check-in while their past visits keep their name.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 2 | must | M / Standard | 1 day of IRIS run time (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §4.1: add an employee as a host with full name, department, work email and desk phone extension
- BRD-001 §4.2: edit a host's details and deactivate a host; deactivated hosts are not offered at check-in but their past visits remain in the history under their name
- BRD-001 §4.3: see all hosts in a list, search it by name or department, and choose whether deactivated hosts are shown
- TDD-001 §5: the Host entity (id, full name, department, unique work email, phone extension, active flag, created and updated times) and the rule that hosts are deactivated, never deleted, so every visit keeps its host. TDD-001-R008 (the Visit entity's fields) is listed because this FRD owns TDD-001 §5; the visits table itself is created by F-003

## Source requirements

- BRD-001-R001
- BRD-001-R002
- BRD-001-R003
- BRD-001-R021
- TDD-001-R007
- TDD-001-R008
- TDD-001-R009

## Why these belong together

- Adding, editing, deactivating and listing hosts all change the same hosts table and the same host API contract, and the deactivation rule (TDD-001-R009) is enforced jointly by the API and the list screen's deactivated toggle.
- The host management screen cannot be shown working without the API endpoints it drives, and the endpoints cannot be tested without the hosts table migration.

## Acceptance criteria

- A host can be added with full name, department, work email and desk phone extension; a duplicate work email is rejected with the API's conflict error.
- A host's details can be edited, and a host can be deactivated; deactivated hosts can be shown or hidden in the list by a toggle.
- The list can be searched by name or department.
- Deactivated hosts never disappear from the data: every past visit keeps its host, so no host is ever deleted.
- The initial ~150 hosts are entered by hand by the facilities team (BRD-001-R021); the screen supports entry one host at a time and no bulk import is built.

## Applicable NFRs

- TDD-001 §4.3: timestamps stored in UTC and shown in Asia/Kolkata (created and updated times on the Host entity)

## Out of scope

- Choosing a host at check-in is F-003's work; this FRD only provides the active-hosts lookup it uses.
- Bulk import of the initial hosts (the BRD states hand entry; BRD-001-R021).

## Depends on

- F-001: uses the repository scaffold, the API conventions, the Alembic migration baseline, the database and both test commands.

## Provides

- The hosts table, the host API (add, edit, deactivate, list with search and the deactivated toggle), and the active-hosts lookup the check-in feature reads.

## Estimate evidence

- Signals: 6 requirements; 1 entity (Host) created; 1 migration (hosts table); 4 endpoints (add, edit, deactivate, list with search); 1 screen (host management); 1 assumption (initial ~150 hosts entered by hand).
- Existing code: not applicable — new project, no baseline and no source code.
- Assumptions: the facilities team will enter about 150 hosts by hand (BRD-001-R021); if that is wrong and import is needed, this FRD changes.

## Verdict

ready

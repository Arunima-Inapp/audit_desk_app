# F-004: Visit history and audit export

The facilities administrator reviews past visits filtered by date range, host, purpose of visit or visitor name, seeing check-in time, check-out time and duration for each, and downloads the filtered list as a CSV file that opens correctly in Microsoft Excel.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 4 | must | S / Standard | 1 day of IRIS run time (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §4.9: see past visits filtered by a date range, host, purpose of visit or visitor name, with check-in time, check-out time and duration for each
- BRD-001 §4.10: download the visits shown in the history, with the filters applied, as a CSV file that opens correctly in Microsoft Excel
- TDD-001 §11: list endpoints answer in under 300 ms with 40,000 visits, with database indexes added for the filters the screens use

## Source requirements

- BRD-001-R009
- BRD-001-R010
- TDD-001-R026

## Why these belong together

- The filtered history endpoint and the CSV export endpoint answer from the same visits table with the same filter set; the export is the same query in a different response format, so filter behaviour cannot be tested for one without the other.
- The history screen drives both endpoints and cannot be shown working with a piece missing.

## Acceptance criteria

- Past visits can be filtered by date range, host, purpose of visit and visitor name, and each row shows check-in time, check-out time and duration.
- The export downloads exactly the visits the current filters show, as a CSV that opens correctly in Microsoft Excel.
- With 40,000 visits in the database the history endpoint answers in under 300 ms, using the indexes added for the screen's filters.
- Deactivated hosts still appear in the history under their name (host is referenced, never deleted).

## Applicable NFRs

- BRD-001 §5.1: every screen responds in under one second with about 40,000 visits
- TDD-001 §4.3: timestamps shown in the office time zone, Asia/Kolkata
- TDD-001 §11: list endpoints under 300 ms with 40,000 visits; indexes for the filters the screens use

## Out of scope

- Scheduling or automating the audit export; the facilities administrator downloads it on demand.
- Any transform of the data before export; the CSV shows the filtered history as stored.

## Depends on

- F-003: uses the visits table and its check-in/check-out data; it changes nothing about them.

## Provides

- The history list API with date-range, host, purpose and visitor-name filters, the CSV export endpoint honouring the applied filters, and the history screen with filters and export.

## Estimate evidence

- Signals: 3 requirements; 2 endpoints (filtered history, CSV export); 1 screen (history with filters and export); performance NFR with its own test (under 300 ms with 40,000 visits, indexes); depends on F-003.
- Existing code: not applicable — new project, no baseline and no source code.
- Assumptions: none beyond the sources; "opens correctly in Microsoft Excel" is taken as the TDD's CSV requirement stated by BRD-001 §4.10.

## Verdict

ready

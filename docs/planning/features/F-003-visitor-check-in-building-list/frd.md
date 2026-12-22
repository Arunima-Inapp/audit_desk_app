# F-003: Visitor check-in, in-building list and check-out

The receptionist checks visitors in and out: a check-in records the visitor's details and issues a badge number unique for the day, the main screen shows everyone currently inside longest-staying first with the total count, and visitors who never checked out are seen separately and can be checked out late.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 3 | must | L / High | 2 days of IRIS run time (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §4.4: check a visitor in recording full name, optional company, mobile number, purpose (Interview, Meeting, Delivery, Maintenance or Other) and the host, chosen from active hosts by typing part of their name; the check-in time is recorded automatically
- BRD-001 §4.5: a badge number unique for that day, `V-` plus a three-digit sequence restarting at `V-001` each day, shown clearly on screen after check-in so it can be written on the paper badge
- BRD-001 §4.6: the main screen shows every visitor currently checked in with badge number, visitor name, company, host and time inside, ordered longest-staying first, with the total number inside
- BRD-001 §4.7: check a visitor out from that list with one confirmation; the check-out time is recorded automatically and the visitor leaves the list
- BRD-001 §4.8: visitors still checked in at the end of the day are seen separately and can be checked out, with the record showing the check-out was recorded late
- BRD-001 §5.1: a known check-in completes in under 30 seconds; each screen responds in under one second with about 40,000 visits
- BRD-001 §5.2: usable after a five-minute walkthrough, on a 1366×768 or larger screen, with the keyboard alone for the check-in form
- BRD-001 §5.3: mobile numbers are personal data — on-screen visibility follows the Product Owner's decision of 2026-12-22 (network-level control; see `questions.md`), and they never appear in application logs
- TDD-001 §5: the Visit entity (id, visitor full name, company, mobile number, purpose, host id, badge number, check-in time, check-out time, late check-out flag); a visit always refers to one host

## Source requirements

- BRD-001-R004
- BRD-001-R005
- BRD-001-R006
- BRD-001-R007
- BRD-001-R008
- BRD-001-R011
- BRD-001-R012
- BRD-001-R013
- TDD-001-R008

## Why these belong together

- Check-in, the in-building list, check-out and the late check-out all change the same visits table and together form the receptionist's one daily flow: a visitor cannot be shown checked in, checked out, or late without the others existing.
- The badge number is issued by the same check-in endpoint that creates the visit and is displayed by the same screen flow that confirms it, so badge numbering cannot be built or tested apart from check-in.
- The main screen, the check-in form and the never-checked-out view drive the same visit endpoints and cannot be tested one without another.

## Acceptance criteria

- A receptionist can complete a check-in with the keyboard alone: type part of the host's name, pick from the active hosts, enter the visitor's details, and confirm; the check-in time is recorded automatically.
- After check-in the badge number is shown clearly on screen, unique for the day and restarting at `V-001` each day (the day is the office day, Asia/Kolkata; the sequence is safe under concurrent check-ins).
- The main screen lists everyone currently inside with badge number, name, company, host and time inside, longest-staying first, with the total count.
- Check-out from the list needs one confirmation; the check-out time is recorded automatically and the visitor leaves the list.
- Visitors still checked in at the end of the day appear in a separate view; checking them out there marks the record as a late check-out.
- No mobile number appears in application logs or error messages (masked, TDD-001 §7); on-screen visibility rests on the locked reception PC on the internal network per the Product Owner's decision, since there is no sign-in in this phase.
- A check-in completes in under 30 seconds for a receptionist who knows the details, and screens respond in under one second with about 40,000 visits.

## Applicable NFRs

- BRD-001 §5.1: check-in under 30 seconds; every screen under one second with about 40,000 visits
- BRD-001 §5.2: five-minute walkthrough usability, 1366×768 or larger screen, keyboard-only check-in form
- BRD-001 §5.3: mobile numbers not in application logs; on-screen visibility per the Product Owner's decision
- TDD-001 §4.3: timestamps stored in UTC (timestamptz) and shown in Asia/Kolkata
- TDD-001 §7: mobile numbers masked in logs and error messages

## Out of scope

- Badge or label printing (BRD-001 §6.2): the number is shown on screen for the receptionist to write on the paper badge.
- Host notifications and pre-registration (BRD-001 §6.2).
- Role-based enforcement of mobile-number visibility: no sign-in exists in this phase (BRD-001 §6.2, Product Owner's decision of 2026-12-22).

## Depends on

- F-001: uses the repository scaffold, API conventions, database, migration baseline and environments.
- F-002: uses the active-hosts lookup — the check-in host picker must offer active hosts only.

## Provides

- The visits table, the check-in API issuing daily badge numbers, the in-building list API, the check-out and late check-out API, and the reception screens.

## Estimate evidence

- Signals: 9 requirements; 1 entity (Visit) created; 1 migration (visits table); 4 endpoints (check-in with daily badge sequence, in-building list, check-out, late check-out); 3 screens (check-in form, main list, never-checked-out view); performance NFR with its own test; concurrent shared daily badge sequence; depends on F-002.
- Existing code: not applicable — new project, no baseline and no source code.
- Assumptions: the daily badge sequence is per office day (Asia/Kolkata), which follows from TDD-001 §4.3's office time zone rule; risk is High because the badge sequence is shared live state under concurrent check-ins.

## Verdict

ready

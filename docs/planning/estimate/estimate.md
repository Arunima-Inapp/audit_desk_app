# Estimate: Front Desk Visitor Log — Business Requirements

Front Desk Visitor Log — Business Requirements, version 1.0 · 4 FRDs in 4 wave(s) · estimate E-20261230-711067, 2026-12-30

## At a glance

Each figure gives the most likely value, then the optimistic to pessimistic range in brackets: the figure should land in that range in most cases. Agent figures are for the medium model class (claude-sonnet-5-5, claude-sonnet-4.6, claude-sonnet-5).

| Figure | Most likely (range) | What it means |
|---|--:|---|
| Agent effort, hours | **31.8** (10.7–80.1) | Time the IRIS agents spend working, added across every FRD. No person works during this time. |
| Elapsed run time, hours | **31.8** (10.7–80.1) | How long the runs take end to end. FRDs in one wave run side by side, so this adds the slowest FRD of each wave. Waiting for people is not included. |
| Human effort, hours | **54.2** (43.3–77.0) | Your team's time: reviewing the agents' documents, answering their questions, and environments, test data and UAT. Never added to agent effort. |
| Tokens, millions | **302.1** (97.0–717.0) | Text the models read and write. Its cost depends on the model and is not included. |
| Size points | **132.0** (127.9–142.4) | How much the FRDs ask for: screens, entities, integrations, reports and so on, each weighted. |
| Capabilities | **18** (17–19) | The pieces of work the agents plan inside the FRDs, about one per 7.2 size points. |
| Agent steps | **4,026** (1,449–9,331) | Actions the agents take, such as reading a file, writing code or running a test. |

**Not included:** price, model cost and usage fees; calendar days; approval waiting time; a split of human hours by role; fix rounds after delivery; any work outside these FRDs.

## Human effort by activity

| Activity | Hours | What it covers |
|---|--:|---|
| Review of gate documents | **26.4** (22.9–33.1) | Reading what the agents produce at each approval gate, and resolving the gaps the FRDs leave. |
| Steering | **8.0** (3.8–16.3) | Answering the agents' questions, and any review rounds beyond the first. |
| Environments, test data and UAT | **19.8** (16.6–27.5) | Setting up environments, preparing test data and user acceptance testing. A standard allowance until past projects have measured it. |

## By model class

A stronger model takes fewer steps (fewer retries and fixes), but each step takes longer. Human effort does not depend on the model.

| Model class | Agent steps | Agent effort, hours | Elapsed run time, hours | Tokens, millions | Models |
|---|--:|--:|--:|--:|---|
| small | **6,710** (2,416–15,552) | **36.3** (12.2–96.4) | **36.3** (12.2–96.3) | **481.2** (115.2–1,319.3) | claude-haiku-5-5, QuantTrio/Qwen3.6-27B-AWQ, deepseek-v4.1-flash-free, deepseek-v4.1-flash, deepseek-v4-flash-free, glm-5.3-flash, glm-5.3-flash-free, nemotron-3.5-lightning-free, gpt-5-mini, gpt-5.4-mini, cohere/north-mini-code:free |
| **medium** | **4,026** (1,449–9,331) | **31.8** (10.7–80.1) | **31.8** (10.7–80.1) | **302.1** (97.0–717.0) | claude-sonnet-5-5, claude-sonnet-4.6, claude-sonnet-5 |
| large | **3,355** (1,208–7,776) | **29.5** (10.6–70.5) | **29.5** (10.6–70.4) | **218.1** (78.1–523.1) | claude-opus-5-5, claude-fable-5-2 |

## FRDs

Each FRD is one IRIS run. Agent figures are for the medium model class. The optimistic and pessimistic totals above are narrower than the sum of these ranges: FRDs do not all overrun together.

Working days are what the plan and the IRIS console use for each FRD's end date: the expected elapsed run time plus human effort, at 8.0 hours a working day.

| FRD | Kind | Wave | Depends on | Working days | Size points | Agent effort, h | Elapsed, h | Human effort, h | Gaps |
|---|---|--:|---|--:|--:|--:|--:|--:|--:|
| F-001 Project scaffold, database and API baseline | setup | 1 | – | **4** | **45.0** (43.0–53.0) | **9.4** (1.5–27.3) | **9.4** (1.5–27.3) | **15.2** (11.5–23.3) | 1 |
| F-002 Host list management | feature | 2 | F-001 | **3** | **22.0** (20.0–24.0) | **6.5** (1.1–18.9) | **6.5** (1.1–18.9) | **11.5** (8.5–17.6) | 1 |
| F-003 Visitor check-in, in-building list and check-out | feature | 3 | F-001, F-002 | **4** | **43.0** (43.0–43.0) | **9.6** (1.6–27.8) | **9.6** (1.6–27.8) | **16.4** (12.4–24.9) | 4 |
| F-004 Visit history and audit export | feature | 4 | F-003 | **3** | **22.0** (21.0–24.0) | **6.4** (1.0–18.7) | **6.4** (1.0–18.7) | **11.0** (8.0–17.0) | 0 |

## Open questions, assumptions and risks

What each FRD leaves open, what the counters had to assume, what they estimated rather than found stated, and the risks they flagged, with the FRD sections each came from.

### F-001 Project scaffold, database and API baseline

- Open questions (gaps): 1, from “Requirements covered”
- Assumptions made: 2, from “Requirements covered”
- Estimated, not stated: api 2, from “Acceptance criteria”
- Estimated, not stated: migration 1, from “Requirements covered”
- Estimated, not stated: scenario 6 (4–10), from “Acceptance criteria”
- Estimated, not stated: screen 1 (1–3), from “Requirements covered”
- Risk: sensitive data. Mobile numbers masked in logs and error messages (from “Requirements covered”)

### F-002 Host list management

- Open questions (gaps): 1, from “Acceptance criteria”
- Assumptions made: 1, from “Out of scope”
- Estimated, not stated: scenario 5 (3–7), from “F-002: Host list management”, “Acceptance criteria”

### F-003 Visitor check-in, in-building list and check-out

- Open questions (gaps): 4, from “Applicable NFRs”, “Requirements covered”
- Assumptions made: 3, from “Depends on”, “Requirements covered”
- Estimated, not stated: scenario 6, from “Acceptance criteria”
- Estimated, not stated: screen 3, from “Acceptance criteria”, “Requirements covered”
- Estimated, not stated: api 4, from “Provides”
- Risk: sensitive data. Mobile numbers are personal data (from “Applicable NFRs”)
- Risk: performance critical. Check-in under 30s, screens under 1s at ~40K visits (from “Applicable NFRs”)

### F-004 Visit history and audit export

- Estimated, not stated: scenario 3 (2–5), from “F-004: Visit history and audit export”, “Acceptance criteria”
- Risk: performance critical. 300 ms response target with 40,000 visits and database indexes (from “Acceptance criteria”)
- Risk: sensitive data. visitor names and visit data are personal information (from “F-004: Visit history and audit export”)

## Estimator's notes

> F-001 is a setup scaffold with no domain logic — just the two application scaffolds, PostgreSQL 16, Alembic baseline, 2 environments, security controls and NFRs. One gap for unstated "~150 initial hosts" count.
> F-002 is straightforward host CRUD with search; one gap (~150 hosts approximate).
> F-003 is the core feature: visitor check-in with daily badge sequences, in-building list, check-out. Two flags: sensitive_data (mobile numbers) and performance_critical (sub-30s check-in, sub-1s screens at ~40K visits). 4 gaps around mobile visibility, end-of-day boundary, masking strategy and badge concurrency.
> F-004 is visit history with CSV export; two flags: performance_critical (300ms at 40K visits) and sensitive_data (visitor names). No gaps.
> The dependency chain is linear: F-001 -> F-002 -> F-003 -> F-004, so elapsed run time adds the slowest FRD per wave (all waves have one FRD each).

## How this estimate was made

| | |
|---|---|
| Source | BRD-001 Front Desk Visitor Log — Business Requirements, version 1.0 |
| Plan | version 1, this repository, sha256 `a3c991a36c0f` |
| IRIS console | linked: the plan's working days reach the console once its Plan gate is approved |
| Calibration | version 4, fitted 2026-12-17T04:32:52Z |
| Started | 2026-12-30T06:11:17Z |

The FRDs' requirements were counted (screens, entities, integrations, rules and so on) and turned into size points, agent steps per stage, agent and human hours and tokens by the calibration's rates, learned from past IRIS runs. The range combines each source of uncertainty (the counts, the step model, the rates and the human-time constants) rather than taking all of them at their extreme at once.

<details>
<summary>Rates still to be measured on more IRIS runs (324)</summary>

These are default or fitted values. The figures tighten as more runs are recorded.

- `weights`: feature, role, workflow, workflow_state, business_rule, validation_rule, access_rule, scenario, scaffold, screen, form, report, notification, file_upload, document_output, entity, api, migration, search, calculation, background_job, datastore, import_export, reference_data, external_system, identity_provider, payment, messaging, cloud_service, nfr, environment, ci_pipeline, security_control, accessibility, localisation, observability
- `points_per_capability`, `step_scale`, `steps_ratio`, `elapsed_ratio`, `flag_uplift`, `hours_per_working_day`
- `stages.intake`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.analysis`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.design`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.ui`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.preflight`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.build`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.checks`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.deploy`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.qa`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `stages.orchestration`: base, per_capability, per_point.functional, per_point.ui, per_point.data, per_point.integration, per_point.quality, per_gap, per_gate
- `class_steps`: small, medium, large
- `rates.intake`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.analysis`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.design`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.ui`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.preflight`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.build`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.checks`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.deploy`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.qa`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `rates.orchestration`: small.input, small.cache_write, small.cache_read, small.output, small.reasoning, small.seconds, medium.input, medium.cache_write, medium.cache_read, medium.output, medium.reasoning, medium.seconds, large.input, large.cache_write, large.cache_read, large.output, large.reasoning, large.seconds
- `human`: pages_base, pages_per_point, pages_per_hour, hours_per_gap, extra_rounds, hours_per_round, questions_per_gate, minutes_per_question, env_hours_per_point

</details>

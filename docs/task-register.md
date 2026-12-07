# Order Assurance task planning register

Updated 7 December 2026. Mode **COMMERCIAL_GATED**. Gate D **HOLD**. This register is a working index of planned and completed work. [Progress](progress.md) contains detailed checks and handoff. [Requirements](spec/02-mvp-requirements.md) govern functional scope, [acceptance scenarios](spec/03-user-stories-and-acceptance.md) govern test obligations, and [strategy](spec/01-product-strategy.md) and [risk and validation](spec/06-risk-and-validation.md) govern gates. [Sprint playbook](sprint-playbook.md) contains the task breakdown and estimates. A register entry does not authorise work or change those sources.

## Maintenance

At the start of each task, check its prerequisites, gate evidence, applicable requirements, scenarios, and the latest progress. At a checkpoint or completion, update the affected rows with status, evidence links and the next action. Record actual commands and results in progress or a linked evidence record. Use **PASS**, **FAIL**, **DEFERRED**, or **NOT RUN** for individual scenarios, and identify the exact deferred portion and target sprint. Unknown results remain NOT RUN. Preserve prior decisions and append a dated audit entry for material changes to scope, objectives, decisions or status. Link the founder decision and updated requirements and tests where needed. Record proposals as proposals until authorised. Retain Git history and do not edit the supplied specification suite silently.

Task statuses mean **DONE** for a completed task with evidence, **ACTIVE** for work under way, **HOLD** for a blocked prerequisite or gate, and **PLANNED** for future work. A task can be done while its associated commercial gate remains on hold.

## Current and past

| Task | Status | Scope and references | Evidence and next action |
|---|---|---|---|
| D0 research handoff | DONE | Gate D gaps and synthetic mock, [strategy](spec/01-product-strategy.md), [validation](spec/06-risk-and-validation.md) | [Gate checklist](discovery/gate-d.md) and [five-order report](discovery/five-order-mock-report.md). No buyer discovery or commercial approval recorded. |
| D0 discovery follow-up | PLANNED | Validate actual buyer problem, export feasibility and economics, and assess substitutes using [E1–E3](spec/06-risk-and-validation.md) | Run the [proposed buyer conversation](discovery/gate-d.md). Record evidence and founder decision. No conversation has been recorded. |
| Gate D | HOLD | Requirements and founder decision in [risk and validation](spec/06-risk-and-validation.md) | Evidence, score and approval remain missing. The current 57.5 score is a hypothesis. See [gate checklist](discovery/gate-d.md). |
| P1 foundation | HOLD | F01, B01/B03 primitives, B05, S01.a/b and S01.c boundary predicate. [Requirements](spec/02-mvp-requirements.md), [scenarios](spec/03-user-stories-and-acceptance.md) | Requires Gate D pass or explicit separate synthetic portfolio authorisation. All targeted scenarios NOT RUN. [Progress](progress.md). |

## Future work

All entries are PLANNED and conditional. Read the [playbook](sprint-playbook.md) and [roadmap](spec/05-implementation-roadmap.md) before execution. The requirement and scenario IDs below are traceability pointers, not acceptance claims.

| Task | Scope and acceptance focus | Prerequisites and dependencies |
|---|---|---|
| P2 | Safe PDF and atomic CSV ingestion. F02/F04, B02/B04/B09, S02/S03/S06/S07 input cases | Authorised, reviewed P1. Remaining key conflicts and aggregation continue in P3/P4. |
| P3 | Structured extraction, evidence and confirmation. F03/B01/B08/B09, S04/S05, remaining S03 | P2. Fake provider for routine tests. |
| P4 | Exact matching and decimal comparison. F05/F06, B01/B03/B04/B06, S08/S09/S11 and S07.c | P3. |
| P5 | Revision, coverage, grace and precedence. F07/F08, B02/B05–B09, S10/S12–S16 and S01.c counts | P4. Clarify `as_of` equality as recorded in [progress](progress.md). |
| P6 | Evidence report and evaluation. F09/Q01/Q03, S17/S29/S31 P and S01 display | P5. Commercial evidence remains separately required. |
| Gate P | Assess commercial evidence for M | P technical checks, buyer and substitute evidence, paid or signed priced pilot, and founder approval as specified in [validation](spec/06-risk-and-validation.md). |
| M1–M8 | Persistence/auth, versions, jobs, review/export, deletion, telemetry, hardening and release. S18–S28, S30 and M portions of S29/S31 | Gate P pass and ordered M dependencies. See the [playbook](sprint-playbook.md) for each slice and exact acceptance focus. |
| Gate R | Real-data readiness | Applicable M tests and readiness evidence, permissions and customer acceptance in [validation](spec/06-risk-and-validation.md). |

## Audit log

| Date | Change and reason | Evidence or decision |
|---|---|---|
| 2026-12-07 | Discovery handoff completed; P1 remains held. | [Gate checklist](discovery/gate-d.md), [progress and actual checks](progress.md). |
| 2026-12-07 | Created this mutable task register and repository guidance at the founder's request. Recorded planned tasks and existing gate state. | No scope, gate or acceptance criteria changed. |

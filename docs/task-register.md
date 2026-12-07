# Order Assurance task planning register

Updated 7 December 2026. Mode **COMMERCIAL_GATED**. Gate D **HOLD**. This register is a working index of planned and completed work. [Progress](progress.md) contains detailed checks and handoff. [Requirements](spec/02-mvp-requirements.md) govern functional scope, [acceptance scenarios](spec/03-user-stories-and-acceptance.md) govern test obligations, and [strategy](spec/01-product-strategy.md) and [risk and validation](spec/06-risk-and-validation.md) govern gates. [Sprint playbook](sprint-playbook.md) contains the task breakdown and estimates. A register entry does not authorise work or change those sources.

## Maintenance

At the start of each task, check its prerequisites, gate evidence, applicable requirements, scenarios, and the latest progress. At a checkpoint or completion, update the affected rows with status, evidence links and the next action. Record actual commands and results in progress or a linked evidence record. Use **PASS**, **FAIL**, **DEFERRED**, or **NOT RUN** for individual scenarios, and identify the exact deferred portion and target sprint. Unknown results remain NOT RUN. Preserve prior decisions and append a dated audit entry for material changes to scope, objectives, decisions or status. Link the founder decision and updated requirements and tests where needed. Record proposals as proposals until authorised. Retain Git history and do not edit the supplied specification suite silently.

Task statuses mean **DONE** for a completed task with evidence, **ACTIVE** for work under way, **HOLD** for a blocked prerequisite or gate, and **PLANNED** for future work. A task can be done while its associated commercial gate remains on hold.

## Current and past

| Task | Status | Scope and references | Evidence and next action |
|---|---|---|---|
| D0 research handoff | DONE | Gate D gaps and synthetic mock, [strategy](spec/01-product-strategy.md), [validation](spec/06-risk-and-validation.md) | [Gate checklist](discovery/gate-d.md) and [five-order report](discovery/five-order-mock-report.md). No buyer discovery or commercial approval recorded. |
| D0 discovery follow-up | DONE | Review new records and prepare the first buyer experiment using [E1–E3](spec/06-risk-and-validation.md) | [Dated review](discovery/gate-d.md), [25-minute guide](discovery/buyer-interview-guide.md) and [checks](progress.md). The research prep is complete. |
| First buyer experiment | PLANNED | Test for a recurring escape and a feasible exact check before dispatch | Pending one completed, permissioned, de-identified record. Verify the most recent escape, what the incumbent covers, recurrence and same-cohort export timing. Incumbent and both substitutes are UNTESTED. [Interview guide](discovery/buyer-interview-guide.md) |
| Gate D | HOLD | Requirements and founder decision in [risk and validation](spec/06-risk-and-validation.md) | The 7 December review verified `origin/main` at `170e9c3` and found no completed buyer record or dated founder decision. The observed score is unknown. [Criterion decisions](discovery/gate-d.md#criterion-decisions--7-december-2026) |
| P1 foundation | HOLD | F01, B01/B03 primitives, B05, S01.a/b and S01.c boundary predicate. [Requirements](spec/02-mvp-requirements.md), [scenarios](spec/03-user-stories-and-acceptance.md) | Start in a separate session after a recorded founder-approved Gate D pass or explicit, separately scoped `SYNTHETIC_PORTFOLIO_ONLY` authorisation. P1 is unimplemented and S01.a–c are NOT RUN. [Progress](progress.md) |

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
| 2026-12-07 | Completed the discovery follow-up review and prepared the first buyer experiment. | [Gate D remains HOLD](discovery/gate-d.md). The [buyer guide](discovery/buyer-interview-guide.md) is ready and the interview is pending. Founder approval remains open. |
| 2026-12-07 | Reviewed the submitted buyer interview template. All fields were blank. | [Evidence review](discovery/gate-d.md) records the missing inputs. Gate D remains HOLD and the first buyer experiment has no documented result. |
| 2026-12-07 | Recovered the handoff from `24c1f28` and reviewed the repository and session material for completed notes and a dated founder decision. | Gate D remains HOLD and P1 remains blocked. The first buyer experiment still needs one completed de-identified evidence record. [Dated results](discovery/gate-d.md) · [Session checks](progress.md) |
| 2026-12-07 | Reviewed the latest `main` (`1b92ffb`) and checked available sources for a completed buyer record. | Recurrence and pre-dispatch feasibility remain unknown. Gate D and P1 stay on HOLD. [Criterion decisions](discovery/gate-d.md) · [Session checks](progress.md) |
| 2026-12-07 | Verified `main` at `170e9c3` and reviewed the first buyer experiment against all Gate D criteria. | The blank submission leaves the buyer experiment pending. Buyer-specific feasibility, comparisons and economics have no observed result. Gate D and P1 remain on HOLD, with no dated founder decision supplied. [Criterion decisions](discovery/gate-d.md) · [Session checks](progress.md) |

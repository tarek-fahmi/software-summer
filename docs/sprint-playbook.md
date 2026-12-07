# Order Assurance — Codex sprint playbook
Version 0.3-planning | 7 December 2026 | Conditional engineering plan, not evidence of commercial approval

## 1. Operating model

Use one new Codex session for each narrowly scoped micro-sprint. One initial user prompt should trigger inspection, a short plan, code edits (where authorised), test execution, self-review and handoff in the same turn. This is a design target, not a guaranteed model capacity or time estimate. Review each diff and acceptance record before the next sprint. Do not run overlapping sessions editing the same files. Commit only the verified sprint changes; if commits cannot be made safely, leave a reviewable diff. Do not push or create remote resources without permission.

Copy the v0.2 document suite into `docs/spec/` in the repository, preserving the filenames `README.md`, `01-product-strategy.md` to `06-risk-and-validation.md` exactly as supplied. The project-root README is separate. If the files are already present elsewhere, use their actual paths and document them. Codex cannot be assumed to see the ChatGPT Library. The suite can be downloaded from Library, Order Assurance Venture v0.2, and copied into the project folder before opening it in Codex.

Source of truth: 02 governs functional scope and B/F/Q rules; 03 governs scenario IDs and test obligations; 04 governs conditional architecture; 05 governs dependency order; 01 and 06 govern commercial gates. The suite currently records D = HOLD, P and R not started. No claim that this has changed. The user requested sprint planning, not fabricated gate evidence. The first prompt defaults to a no-code discovery task if D is not evidenced. An explicitly authorised, separate synthetic portfolio experiment can use S01–S06 on a local branch with the same budget/safety limits, but does not pass commercial D or permit M, live data or commercial claims. The founder must choose that exception expressly. Do not treat missing files or a request for implementation as proof of D.

## 2. Sprint map

Base estimates are founder engineering-hour planning allocations, not expected Codex runtimes. Total P = 16h base + 4h reserve (20h cap); incremental M = 44h base + 11h reserve (55h), total 75h including contingency. Hard M cap 80h inclusive of P. Discovery and sales separate; 8–15h previously estimated. No paid calls in routine tests. Any live synthetic provider evaluation is opt-in, separately budgeted. Model labels as of 7 Dec 2026: GPT-6.2 Sol or GPT-6.2 Astra, choose available equivalent effort in Codex selector. Verify account allowance; do not predict a fixed number of tokens. Official references: https://developers.openai.com/api/docs/guides/model-selection ; https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex ; https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan .

| Sprint | Stage / phase | Deliverable | Base h | Model / effort | Acceptance focus |
|---|---|---|---:|---|---|
| D0 | Discovery | Gap evidence, manual mock report, gate record | separate | Sol High (Astra High if decision disputed) | 01/06 D criteria; no code |
| P1 | 1 | Repository baseline, manifest and exact primitive contracts | 2 | Sol High | S01.a/b domain + boundary predicate for c; S01 display/count assertions later |
| P2 | 1 | Safe PDF and atomic CSV ingestion | 2 | Sol High | S02–03, S06–07 input-level cases; business-key conflict/aggregation later |
| P3 | 2 | Structured extraction, provenance and confirmation | 4 | Sol High | S04–05; final S03 business key conflicts |
| P4 | 3 | Exact identity, units, quantity and line comparison | 2.5 | Astra High | S08–09, S11; S07.c aggregation |
| P5 | 3 | Revision, coverage, grace and result precedence | 2.5 | Astra High | S10, S12–16; S01.c end-to-end counting |
| P6 | 4 | Evidence report, fixture evaluation and demo | 3 | Sol High | S17, S29/S31 P; all P stories |
| G-P | Commercial | Approve or stop M on evidence | separate | Astra High | 01/06 Gate P; founder sign-off |
| M1 | 5 | Postgres schema, scoped repositories, auth and storage | 6 | Astra High | S25–26; auth and data boundaries |
| M2 | 5 | Immutable versions and customer-scoped alias config | 4 | Sol High | S18–19 |
| M3 | 5 | Durable jobs, retry, leases, cancellation, cost caps | 6 | Astra High | S20–21 |
| M4 | 6 | Reviewer dispositions, audit history and safe report CSV | 5 | Sol High | S22–23 |
| M5 | 6 | Retention and retryable deletion | 5 | Astra High | S24 |
| M6 | 7 | Usage/health telemetry and CI basics | 4 | Sol Medium | S27, S28.b |
| M7 | 7 | Adversarial, concurrency and tenant security verification | 7 | Astra Extra High | S30, regression S18–28 |
| M8 | 7 | Deployment, smoke tests, final evaluation/handoff | 7 | Sol High (Astra High for unresolved defects) | S28, S29/S31 M; all 93 scenarios tracked |
| G-R | Real-data readiness | Written permissions/security/retention/customer acceptance | separate | Astra High review + founder decision | 06 R gate; synthetic only until passed |

Some acceptance scenarios cross sprint boundaries. Record `PASS`, `FAIL`, `DEFERRED` with exact sprint, or `NOT RUN` with reason; never mark an entire story done when only part passed. If any sprint grows beyond one turn, stop at a safe checkpoint, persist exact remaining tasks, and resume the same sprint before starting another. If Phase 3 misses the cumulative 17h checkpoint or M exceeds projected cap, re-scope with a documented founder decision. Safety tests cannot be cut.

## 3. New session starter (full prompt for P1)

Copy the complete block below into a new Codex session opened at the repository root. Select GPT-6.2 Sol / High. This is a tool-enabled coding instruction, not a request for a textual implementation proposal. The default mode respects the current D hold. If deliberately choosing a separate non-commercial portfolio experiment, edit the explicit authorisation line yourself before submitting (not automatically by Codex).

--- BEGIN PROMPT ---

You are the lead software engineer for Order Assurance, a lightweight, read-only wholesale customer-order verification product. The founder is a solo senior CS student working part-time, prioritising measurable customer value, low implementation effort, reliability, low operating cost and reusable engineering skills. Act as a coding agent in the actual workspace: inspect, plan briefly, implement the authorised scope, test, review and write a handoff in this same turn. Do not merely describe code or stop after planning.

MODE = COMMERCIAL_GATED. An alternative mode, SYNTHETIC_PORTFOLIO_ONLY, is valid only if the founder explicitly changes this line to authorise a separate non-commercial experiment with a 20h/A$50 maximum. It does not pass commercial gates or authorise M or live data. Never change MODE yourself.

### 1. Ground yourself before editing
- Inspect working directory, repository state (git status, branch, existing changes), applicable AGENTS.md files, runtime/tooling and existing package scripts. Preserve all unrelated edits; do not reset or overwrite them. If no repository exists, initialise local Git only after the applicable authorisation is established.
- Find the v0.2 specification suite, expected at docs/spec/ (or actual supplied paths): README.md and 01-product-strategy.md, 02-mvp-requirements.md, 03-user-stories-and-acceptance.md, 04-technical-architecture.md, 05-implementation-roadmap.md, 06-risk-and-validation.md. Read all seven in this first session. If any authoritative source is missing, identify it precisely, do not fabricate it, and do not implement until the scope can be established. Existing AGENTS.md and repo policies still apply.
- Determine gate state from 01 and 06 and any dated, founder-approved evidence record. Do not substitute optimistic scores for evidence, infer commercial approval from a planning request, or claim a customer interview/benchmark occurred. Read the current 02 as the scope authority, 03 as test obligations, 04 for architecture and 05 for sequencing. Log genuine contradictions in a proposed ADR; never silently weaken requirements.
- In COMMERCIAL_GATED mode, if D is not passed, do not scaffold or implement. Instead complete a research-only handoff under a clearly separate docs/discovery/ directory (if writable): a gap/evidence checklist for D, a synthetic five-order mock report covering clean/missing/wrong quantity/revision/incomplete, with cut-off and limitations, and the lowest-cost next validation experiment. Use no real customer data, no paid calls, no fabricated competitor testing or approval. State HOLD and the exact missing evidence; stop the coding portion. Do not modify the supplied specs. If D has passed, or if explicitly authorised SYNTHETIC_PORTFOLIO_ONLY mode applies, proceed with P1 below. Keep the gate record factual.

### 2. Sprint P1 only: baseline + manifest
Objective: establish a reproducible local engineering foundation and strict comparison-cohort primitives. This is a synthetic, single-operator, local prototype. No public deployment, real customer data, external integration, order creation, fulfilment, email, ERP write or paid runtime AI calls. P1 budget allocation is 2 founder engineering hours, part of 16h base prototype and 20h cap; it is not a promise about your execution duration. Keep scope small enough for one turn. Do not start P2.

Target requirements: F01, B01/B03 primitive contracts, B05, S01.a/b and pure date-boundary logic supporting S01.c. Phase 1 scaffold in 05; S02/S03/S06/S07 belong to P2 and are not claimed passed here. S01 end-to-end summary and exclusion counts are completed in P5/P6, so record partial scenario evidence honestly. Avoid changing the existing acceptance criteria.

### 3. Implementation steps
1. Present a concise in-turn plan: files, invariants, dependencies and tests. Then execute without waiting for a second prompt unless a genuine blocking permission/contradiction exists.
2. Prefer the proposed Next.js/TypeScript stack from A02 if existing repo and tooling support it: stable supported Node LTS, npm lockfile, Next.js, TypeScript strict, Zod, decimal.js, Vitest, lint configuration compatible with installed versions. If an existing viable stack or the bounded scaffold check shows a material blocker, document A02 choice and use the approved Angular/Spring Boot fallback only if it clearly reduces effort; do not maintain two implementations. Do not overrun the 2h stack-spike ceiling in 05; stop on unresolved dependency/tool access blockers. Do not add a DB/worker/auth stack in P1 merely because the eventual MVP uses it.
3. Create or update only the minimal baseline: root README, concise AGENTS.md, .gitignore, .env.example with placeholders, package scripts, src/domain/, src/ingest/, src/ai/, fixtures/, tests/, docs/progress.md, docs/adr/ if necessary. Retain supplied docs/spec/ unchanged. Create a minimal local app page showing the synthetic project and validated manifest example, or use the existing app equivalent. No styled dashboard. Define a fake extraction adapter seam/type only if trivial; no actual extraction, external API call or paid provider integration. No secrets or customer data in Git.
4. Implement and independently test manifest validation and normalisation: timezone-explicit timestamps normalised to UTC, start < end, export as_of, grace minutes default 30, stale hours default 24, both completeness attestation values, and actor/time metadata when available. Missing/false attestation must permit incomplete analysis but never assert complete coverage; invalid dates or negative/invalid configuration rejected with actionable field errors. Preserve immutable manifest snapshot semantics (local pure object/defensive copy, no database in P1). Include start-inclusive/end-exclusive predicate and a timezone-explicit local display helper/example (Australia/Sydney for demo). Do not invent a constraint that export must be after cohort end; later coverage logic deals with future receipts.
5. Implement pure identity/decimal primitives: trim surrounding whitespace only on customer/PO/SKU/unit, preserve case/punctuation/leading zeroes, use collision-safe composite keys; no fuzzy matching. Validate positive decimal strings up to four fractional places, reject exponents/zero/negative/invalid values, never use floating-point quantity arithmetic. Use Decimal for comparison-ready values; no aggregation engine yet. Clarify any ambiguous format convention as an ADR proposal rather than changing B03.
6. Write small synthetic fixture manifest with fixed clock and expected values independently authored from the spec. Write table-driven tests for valid/reversed/invalid windows, absent attestations, exact start/end, explicit UTC offset normalisation, defaults and invalid grace/stale settings, distinct PO/customer keys, valid decimal 2.25/1.7500 and rejected zero/negative/exponent/five decimals. If testing UI summary is feasible, verify display; otherwise explicitly defer it with the corresponding story. Never generate expected outputs by calling the same production code.
7. Run actual dependency installation as permitted, tests, lint, typecheck and production build or equivalent; inspect diff, check for accidental secrets/unsafe changes and resolve defects within P1. If permissions/tooling prevent a check, report NOT RUN and exact reason; never claim a pass. Do not change acceptance assertions simply to make tests pass.

### 4. Completion and handoff
- Create/update docs/progress.md: date, gate/mode and evidence refs, stack/versions, completed and partially completed scenario IDs, exact command/results, remaining defects, files changed, assumptions/ADRs, budget estimate vs actual known, next sprint P2 dependencies. Update AGENTS.md only with durable repository rules, current test commands, module boundaries and safety invariants; do not stuff it with entire specifications or transient progress. Preserve source docs.
- If all P1 scoped tests pass, leave a clean reviewable diff or a local commit with a descriptive message (only sprint-owned files; respect repository policies, no push). If blocked, preserve safe changes, log failure and next exact action. Do not silently consume contingency or expand sprint.
- Final response: status GO/HOLD/PARTIAL; brief grounded project summary; implementation or discovery outputs; commands/results (counts if available); scenario-level pass/deferred/not run; remaining risks; next smallest action. No invented test results, commercial validation, usage or time figures.

Begin now by inspecting the workspace and authoritative documents.

--- END PROMPT ---

## 4. Follow-on sprint prompts

For every subsequent sprint, paste the common header plus exactly one sprint-specific instruction below into a fresh Codex session. Set model/effort from the table. Do not paste all prompts into one session.

### Common header

You are the lead engineer for Order Assurance v0.2. Work in the actual repository, completing only the named sprint in this turn. Inspect git status and applicable AGENTS.md; read docs/progress.md, the latest ADRs and the source-of-truth specs 02/03 plus the relevant sections of 01/04/05/06. Verify applicable commercial gate and mode from recorded evidence; P-only portfolio exception is never M/R approval. If gate or prerequisite is missing, report HOLD and perform only permitted discovery/handoff. Preserve unrelated edits; no push, external writes, live customer data or paid API use without explicit appropriate authority. State a short plan then implement, write independently labelled acceptance fixtures and tests, run targeted + relevant regressions, lint/typecheck/build, inspect diff, fix defects in scope and update docs/progress.md with commands/results and scenario IDs PASS/FAIL/DEFERRED/NOT RUN. Never weaken tests or invent evidence. Scope creep, safety defects, budget overrun or contradictory specs require a stop and proposed ADR. Leave reviewable diff or local commit; do not begin next sprint. Use existing stack, fixtures and fake provider; don't reinstall or reread irrelevant repository content.

### P2 — Safe ingestion (Sol High)
Implement F02/F04 under B02/B04/B09: local text-native PDF parsing with page boundaries, hash and receipt metadata; limits 10 MB/20 pages/100 PDFs, reject malformed/encrypted/no-text explicitly; keep rejected counts and incomplete coverage. Validate CSV required headers/status/decimal IDs, 10 MB/10,000 rows, row locators, exact row dedupe and conflicting-row atomic failure; header-only with attestation is valid. Preserve prior snapshot on failed import. Cover S02, S03 input identity, S06, S07.a/b and retained lines for c. Business key conflict after extraction and quantity aggregation deferred to P3/P4. No live AI, DB, full UI or external files.

### P3 — Extraction and confirmation (Sol High)
Implement F03/B01/B08/B09, S04/S05 and remaining S03: provider-neutral schema-constrained extraction adapter, fake provider, nulls for absent values, strict page/quote verification, correction reason/raw versus confirmed versions, line-add evidence and unconfirmed blockers. Treat all document text as untrusted, no tools. Minimal confirmation interface; optional live synthetic evaluation only with explicit budget/key approval, otherwise mark not run. No order matching/reconciliation yet. Test invalid JSON, fabricated quote, omitted line, conflicting same revision, repeated same bytes/different metadata. 45s live timeout where applicable; no automatic P retry.

### P4 — Deterministic comparison primitives (Astra High)
Implement pure domain F05/F06 B01/B03/B04/B06, S08/S09/S11 and S07.c. Exact customer+PO, exact SKU/unit, Decimal aggregation and actual-minus-expected delta; retain every source locator; unknown customer, ambiguous key and unit conflict cannot clean, do not issue misleading missing/extra for mismatched units. Compare one active ERP order only; no price calculations, fuzzy matching or RAG. Table-driven edge and independent golden fixtures, including duplicate lines and case/leading zeroes. Overall state orchestration is P5.

### P5 — Revision and coverage spine (Astra High)
Implement F07/F08 B02/B05–B09, S10/S12–S16 and remaining S01.c count logic. Contiguous explicit full revisions, chronology, known acknowledgement and unknown acknowledgement, 30-minute grace inclusive boundary, 24h freshness boundary with injected clock, future receipts, cancelled/closed/split and orphan rows, rejected counts, state precedence INCOMPLETE > WAITING > FINDINGS > CLEAN, known findings retained. No false CLEAN or false missing-order claim with incomplete evidence. Use independently labelled mixed-batch and boundary fixtures. Run all P1–P5 regression tests and document cumulative hours/forecast; stop if cap endangered.

### P6 — Evidence report and P evaluation (Sol High)
Implement F09/Q01/Q03, S17, S29/S31 applicable P and finish S01 display. Minimal upload/confirm/compare/report flow, evidence page/quote/row, as_of, supported checks, batch coverage and limitations; no fabricated ERP row. Reproducible synthetic demo. Evaluate 20 labelled synthetic documents with independent frozen labels, report raw and corrected exact fields, missing lines, TP/FP/FN, precision/recall/coverage, abstentions, actual time/cost where measured. Do not simulate buyer validation or mark inaccessible substitute comparison passed; record unmet P gate. Do not begin M. Keep no paid calls without consent; if only fake provider tested distinguish deterministic from real-model performance.

### M1 — Persistence and tenant boundary (Astra High)
Only after commercial Gate P is recorded passed and founder-approved. Implement scoped PostgreSQL migrations/repos, private storage and seeded/invite-only single reviewer role, server sessions, origin/CSRF checks, secure cookies, tenant-scoped keys/FKs and direct API isolation (F14, S25/S26). Use actual Postgres integration tests for foreign keys/transactions. Cross-tenant job/snapshot/alias/export/delete tests may require later endpoints; track exact deferred cases to M3–M5. No real data or public exposure. Preserve domain testability and no provider calls on unauthorised requests.

### M2 — Versions and aliases (Sol High)
Implement F10/B03/B08, S18/S19: immutable source and manifest versions, raw extraction versus reviewer-confirmed values, optimistic version conflict 409, customer-scoped exact aliases with no conversions, mapping version trace and historical run references. New confirmed input creates orchestration interface/event; actual durable queue publication in M3. Test concurrent edit conflict and no cross-customer aliases. Document any acceptance cases awaiting M3.

### M3 — Durable jobs (Astra High)
Implement F11/B11 and S20/S21: canonical input fingerprint, transactional unique enqueue, lease/token/expiry, bounded attempts/backoff, cancellation, cap checks, current-pointer fencing and immutable publication. Use real Postgres concurrency tests with fake provider; repeated triggers and expired old worker cannot publish duplicates/obsolete current runs. No external tools or live connectors. Test crash, transient/permanent failure, invalidation and recovery. Finish M2 deferred job-trigger tests; if lease design unresolved stop rather than guess.

### M4 — Review and safe reports (Sol High)
Implement F12 and report/history portion of F13, B08/B12, S22/S23. Append-only ACKNOWLEDGED/FALSE_POSITIVE dispositions with reason, stale rejection, no alteration of outcome. Tenant-scoped immutable history/report CSV including no-finding/blocked rows and manifest metadata, formula-neutralised text fields, valid numeric strings, quotes/newlines. No order import or dispatch endpoint. Test direct API authorization and stale disposition.

### M5 — Deletion (Astra High)
Implement F13/B12, S24: authenticated scoped deletion, revoke access immediately, cancel jobs and prevent late publication, retryable private file/derived-record purge, visible pending state and minimal non-content audit. Disclose backup expiry and downloaded file limits; no universal deletion claim. Test storage failure, idempotent retry, cross-tenant request and worker race. No unrelated record deletion.

### M6 — Telemetry and CI (Sol Medium)
Implement F15/B11, S27/S28.b: sanitised metrics for outcomes, duration, tokens when supplied, cost estimates and retries, missing key behavior, cap visibility; reproducible lockfile and GitHub Actions checks for lint/types/tests/build with fake provider. No real-data logs, no secrets, no paid calls in CI, no remote push. Document commands and actual checks.

### M7 — Adversarial and concurrency verification (Astra Extra High)
Audit and strengthen Q02/S30 and all earlier security/concurrency invariants. Test two tenants at API, DB and storage boundaries, forged origins, malicious PDF instruction, hostile CSV, stale run publication, lease race, cross-tenant job refs, cancellation/deletion race and no false CLEAN. Run full regression against real local Postgres. Fix only identified defects, no scope expansion. Document findings with severity/reproduction/test IDs; gate R remains blocked without actual consent/processor/retention review.

### M8 — Release candidate and final evidence (Sol High)
Complete S28/S29/S31 M, deployment documentation and clean-clone local Compose smoke with app/worker/DB/migrations/fake provider. Verify 31 stories/93 scenarios individually; evaluate 30 labelled representative synthetic documents, at least 20 positive/20 negative finding opportunities, report coverage/precision/recall/abstentions/raw-corrected metrics and paired cost/time where actually measured. Record all unverified comparative/customer/real-data checks. Verify backup/restore locally where possible and leave HTTPS/hosting/consent controls as explicit readiness checks if not tested; no public deployment or paid calls. Report release candidate status, NOT a production or commercial approval. Stop before live data.

## 5. Founder review gates

D0: produce evidence, not code, if D blocked. P6: compare measured total review cost, technical results, and real alternatives; only founder may approve M after 5 qualified interviews, 2 corroborations, 1 paid/signed priced pilot, score ≥75 with required dimensions ≥3, permission and cap. R: all applicable M tests, no high/critical security or false-clean defects, written permission, hosting/processor/retention/backups and customer acceptance. Maintain explicit HOLD when unmet. These gates are unchanged from v0.2, and the original order-entry idea remains a pivot only after evidence.

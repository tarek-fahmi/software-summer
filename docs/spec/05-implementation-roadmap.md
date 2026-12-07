# 05 — Gated implementation roadmap and developer protocol
**v0.2 · 7 December 2026 · CONDITIONAL; no coding authorised yet**

## 1. Time and budget envelope
Founder has existing full-stack skills and is considering a part-time summer project. Estimates include learning, tests and deployment; no guarantee. P ≤20h including contingency, ≤A$50 cash. M total ≤80h including P and 25% contingency, not 80 additional hours. Commercial discovery separate 8–15h; live pilot support separate and measured. Total planning base 60h engineering + 15h contingency = 75h; P base 16h +4h contingency =20h; M incremental base44h +11h contingency =55h. Stop if cap will be exceeded, narrow scope and revalidate gates; never remove isolation, evidence or safety checks. Actual elapsed time depends on model limits, PDF variability, and stack learning. Confirm founder budget before spending.

## 2. Dependency-ordered vertical slices
| Phase | Base h | Dependency / concrete steps | Exit evidence / stories |
|---|---:|---|---|
| 0 Discovery | 8–15 (not engineering) | Read 01/06, resolve founder decisions, research two substitutes, create manual sample report, establish plausible economics and D gate. No code before D. | Signed founder decision record or HOLD |
| 1 Inputs and scaffold | 4 | 2h maximum TS vs familiar stack spike; lock one; create repo, AGENTS.md, scripts, fake provider, golden fixtures; parse manifest/PDF/CSV atomically; seed local tenant. | S01–03,06–07; input fixtures pass |
| 2 Extraction and confirmation | 4 | Zod schema, page evidence validator, stub extraction, then limited live synthetic calls; review/correct/confirm UI; failure cases. | S04–05; gold raw accuracy measured |
| 3 Deterministic spine | 5 | Pure functions exact keys, Decimal aggregation, revision selection, grace, stale coverage, findings/unsupported cases; unit tests first. | S08–16; 100% deterministic fixtures |
| 4 Prototype report/evaluation | 3 | One-page evidence drill-down, seeded demo, paired timing and labelled evaluation report; document limits. | S17,29,31 P; P 16h base +4 contingency; demonstrate only if D/technical checks pass |
| Gate P Commercial | separate | 5 qualified interviews, 2 exact corroborations, paid/signed priced pilot, actual substitute comparison, confirmed data access, score ≥75; no M before pass. | Record evidence/decision in 06; otherwise stop/pivot |
| 5 Persistent workflows/auth | 16 | SQL migrations, server sessions, tenant-scoped repositories/private files; version/correction/alias history; job lease/idempotency/cancel/caps; integration tests with actual Postgres. | S18–21,25–26 |
| 6 Review, reports and deletion | 10 | Disposition, history, stable safe CSV, tenant-scoped deletion and retryable cleanup; UI/API failure paths. | S22–24 |
| 7 Hardening/deployment | 18 | Cost/health logs, CI, compose, HTTPS readiness, backup restore, adversarial and cross-tenant tests, labelled M evaluation, clean-clone browser test, customer acceptance checklist. | S27–31 M, all 93 scenarios tracked; M 60h base +15 contingency |
| Gate R Real data | separate | Signed permission, processor/privacy/retention/security review, pilot scope, actual cost and acceptance; not production SLA. | All checks passed or HOLD; synthetic only until then |

M hours are aggressive for a solo developer; stack choice, parser performance and authentication are largest uncertainties. Review actual vs planned after every slice. If phase 3 not complete by cumulative 17h including contingency, remove UI polish or narrow *supported* input categories with explicit revised criteria; never claim broad MVP. If projected M >80h, pause and decide service/pivot; no automatic extensions. No agent frameworks, connectors or RAG as optional time-fill.

## 3. First task only after gate D
Create private repository with `README.md`, `AGENTS.md`, `.env.example`, `.gitignore`, `docs/` copy of suite, `fixtures/` synthetic inputs/expected JSON, `src/domain`, `src/ingest`, `src/ai`, `tests`. Choose stable stack via time-boxed scaffold spike; pin package versions, install from lockfile, set lint/typecheck/test commands and build smoke. No credentials in repo. Implement manifest validation and exact decimal/key contracts before model calls. First commit baseline with story IDs S01/S02/S06; no extra UI features.

## 4. AI-assisted methodology
Spec-driven vertical slices, outside-in acceptance criteria, deterministic TDD, smallest incremental PRs/commits, manual review of generated code and migrations. Keep current 02 authoritative and 03 test IDs traceable. Use capable coding model at moderate reasoning by default; lightweight model for boilerplate; stronger model only for difficult invariants/security. Verify actual account usage; no assumed fixed Plus token budget. Keep prompts narrow (story, files, rules, tests); don't repeatedly send entire repo. Fake LLM adapter for normal tests; limit paid eval to labelled samples. Track actual hours and usage in `docs/progress.md`.

Reusable implementation-agent instruction:
> Read README, 02, 03 and relevant ADR. Implement only story IDs [IDs] after confirming applicable gate and dependencies. State affected files and invariants; write failing acceptance tests using independently labelled fixtures; implement minimal code; run targeted plus relevant regression tests, lint/typecheck and build. Inspect diff for missing validation, tenant leaks, floating arithmetic, false CLEAN, stale inputs and unbounded calls. Never alter criteria to force green tests; record results, limitations, time/cost and commit. Stop on ambiguity or safety failure; propose ADR rather than silently changing scope. Do not use real customer data or external write tools.

Quality gates: unit tests pure comparison, parser integration with fixture provider, DB/transaction tests real Postgres, auth direct API tests (not just UI), browser smoke upload-to-report, measured real model eval separately. Each story done only when applicable scenarios pass and evidence recorded. CI excludes paid calls by default. Track failing tests as blockers, not removed checks. M acceptance checklist includes all requirements in 02, all P/M stories in 03, risk mitigations in 06, repeatable setup and no unresolved critical/high defects.

## 5. Scope adaptation and learning sequence
Learn in implementation order: TypeScript/Next.js only if selected (2h spike), structured outputs and schema/provenance (phase 2), exact matching/decimal and versioning (phase 3), evaluation (phase 4), durable job orchestration and tenancy (phase 5), security/operational readiness (phase 7). Learning included in estimates; additional tutorials are not prerequisites. Existing Angular/Spring Boot experience is a fallback if TS learning threatens cap. Do not add generic RAG, vector search, multiple agents or new frameworks merely for résumé breadth.

Future options, not P/M: read-only authorised mail/ERP connectors and scheduled monitoring, explicit amendment patch support, validated fuzzy match suggestions, catalogue drift or order-entry automation pivot. Use evidence-led WSJF (customer value + urgency + risk reduction divided by effort) only after paid demand; score and prioritise individually, create new stories and budget. Keep common domain modules reusable without building speculative multi-vertical architecture.

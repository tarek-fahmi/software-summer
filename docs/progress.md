# Order Assurance progress

**7 December 2026 · Sprint P1 requested, held at discovery · COMMERCIAL_GATED**

## Status

Gate D remains **HOLD**. The v0.2 suite records a 57.5/100 planning hypothesis against a ≥70 threshold and no commercial approval. The initial Git checkout had only the historical README and licence, with no application, dependency files, repository instructions, or gate evidence. No later evidence, founder approval, or portfolio-only mode change was supplied. The authorised research handoff is complete. [Gate checklist and next experiment](discovery/gate-d.md) · [Five-order mock](discovery/five-order-mock-report.md)

## Acceptance and implementation

| Scope | Status |
|---|---|
| F01, B05 | **NOT RUN / unimplemented.** Manifest validation, immutable snapshot, default grace/freshness, coverage and cut-off display are blocked with P1. |
| B01 and B03 primitives | **NOT RUN / unimplemented.** Exact composite identity and positive decimal quantity validation are blocked with P1. |
| S01.a | **NOT RUN.** Immutable saved manifest is blocked with P1. End-to-end local-time summary display is due by P6. |
| S01.b | **NOT RUN.** Incomplete-analysis semantics and invalid-window field errors are blocked with P1. |
| S01.c | **NOT RUN.** Start-inclusive/end-exclusive predicate is blocked with P1. End-to-end exclusion counts and reasons are due in P5/P6. |
| S02, S03, S06, S07 | **DEFERRED** to P2 or later as mapped in the sprint playbook. |

There are zero application acceptance passes and zero observed application test failures. The manually assigned mock outcomes illustrate rules, with no execution of S01, S10–S17 or other acceptance scenarios.

## Checks

- `unzip -t <supplied archive>` and Python byte comparison of the seven copied files against the ZIP members. Archive integrity and all seven byte-identical copies verified.
- `pdfinfo docs/discovery/mock-source-orders.pdf` and `pdftotext -layout docs/discovery/mock-source-orders.pdf -`. The packet opens as a six-page, text-native PDF. A one-off Python check verified citations against the PDF/CSV, window and grace calculations, Sydney cut-off, exact customer/PO distinction, quantity delta, revision acknowledgement and five-key totals.
- A Python check verified all 23 relative Markdown file links in the added documents.
- `git diff --cached --check` and staged diff review checked whitespace and verified the changes are limited to documentation and mock evidence.
- Dependency install, application tests, lint, type checking and build were not run. Gate D prevented scaffolding, and the repository has no application or dependency scripts.

## Files added

- `docs/spec/` contains the seven original v0.2 documents under their supplied filenames.
- `docs/discovery/gate-d.md` records the evidence gaps and lowest-cost follow-up.
- `docs/discovery/five-order-mock-report.md`, `docs/discovery/mock-source-orders.pdf` and `docs/discovery/mock-erp-snapshot.csv` form the research handout. The PDF is a combined, human-readable source packet with one page per version.
- `docs/progress.md` records the gate, scenario status, checks and dependencies.

## Architecture and outstanding decisions

- The conditional A01–A08 decisions remain in force for future work. Stack selection and version pinning are deferred until P1 is authorised. The proposed baseline is a TypeScript/Next.js modular monolith with pure domain functions, Zod, decimal.js and Vitest. Database, provider and deployment work belong to later sprints. [Architecture](spec/04-technical-architecture.md)
- Proposed clarification for P5. B05 describes receipts before `as_of` as eligible and receipts after `as_of` as waiting, with no explicit classification for equality. Preserve the inclusive start/exclusive end of the separate cohort window. Clarify exact `as_of` equality and test both default and zero grace before enabling missing-order logic. A conservative proposal is to defer an absence claim at equality pending a later snapshot. No rule was changed. [Requirements](spec/02-mvp-requirements.md) · [Scenarios](spec/03-user-stories-and-acceptance.md)
- Roadmap accounting needs founder confirmation before M. Its phase table labels 60h base + 15h contingency as M while the envelope and sprint map count that as total including P. Proposed reading is 44h + 11h incremental M, 75h planned total, 80h total hard cap. There is no effect on the P1 allocation. [Roadmap](spec/05-implementation-roadmap.md)
- The outstanding commercial risks are unmeasured recurring pain and net value, unknown differentiation and unverified complete exports. Application defects cannot be assessed until implementation. [Risk register](spec/06-risk-and-validation.md)

## Effort and P2 prerequisites

P1 has a 2-hour founder engineering estimate. No P1 engineering was performed. Founder discovery hours, elapsed research effort and platform charges were not tracked. This handoff used no paid runtime AI, customer data or deployment. The roadmap separately estimates 8–15 hours for commercial discovery.

Before P2, record a dated founder-approved Gate D pass or an explicit founder decision for a separate local synthetic portfolio experiment within 20 hours/A$50. Complete and review P1 in that authorised mode. P2 requires a pinned supported runtime and lockfile, working offline synthetic checks for manifest immutability, invalid input and cohort boundaries, exact identifier and decimal validation, and documented scenario status and module boundaries. Keep P2 to F02/F04 and B02/B04/B09 input contracts for safe PDF and atomic CSV ingestion, with S02/S03/S06/S07 traced to the correct slices. [Requirements](spec/02-mvp-requirements.md) · [Roadmap](spec/05-implementation-roadmap.md)

# Order Assurance progress

**7 December 2026 · D0 first buyer experiment review · COMMERCIAL_GATED**

## Status

Gate D remains **HOLD**. Verified Software Summer `origin/main` at `170e9c30bcc5b177c739a0e5569dc4aa20ecbf34`. The first buyer experiment is pending a completed, permissioned, de-identified record. Recurrence, incumbent coverage and feasibility of the exact check before dispatch remain unknown. The planning score is **57.5/100** and the observed score is unknown. [Dated gate review](discovery/gate-d.md) · [Interview guide](discovery/buyer-interview-guide.md) · [Five-order mock](discovery/five-order-mock-report.md)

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

## Synthetic spreadsheet benchmark · 7 December 2026

The basic lookup classified 3/5 orders correctly and the guarded spreadsheet classified 5/5 on the same synthetic cohort. The guard checks were exercised with six input mutations and the workbook formulas were verified after a LibreOffice round trip. Use the guarded sheet as a candidate substitute; the buyer's incumbent and practical alternatives still need a paired test. No application acceptance status or Gate D decision changed. [Benchmark results and follow-up](discovery/spreadsheet-benchmark.md)

## First buyer experiment review · 7 December 2026

- `git status --short --branch`, `git diff --name-only` and `git diff --cached --name-only` showed a clean initial checkout on `work` at `599a85e`. The first `git fetch origin main` could not reach the proxy from the command sandbox. The approved retry succeeded. `git rev-parse origin/main FETCH_HEAD`, `git ls-remote --symref origin HEAD 'refs/heads/*'` and GitHub's commit comparison verified the same base, `170e9c3`, with no advance since the supplied baseline.
- `git worktree add --detach /workspace/software-summer-d0 origin/main` provided a clean review checkout. `git merge-base --is-ancestor 24c1f28 HEAD` confirmed that the other advertised branch, `order-assurance`, was already included. `git show --stat HEAD`, `git ls-tree -r --name-only HEAD`, `git log --all --oneline -- docs/discovery` and `git grep` checked the tree and discovery history. The latest commit updates the prior review. The material supplied with this request and the shared, scratch and library file locations contained no completed buyer record or dated founder decision.
- Reviewed the five-order walkthrough as synthetic evidence. The incumbent remains **UNTESTED** and both substitutes still need to be identified and tested. No buyer economics were calculated. S01.a–c remain **NOT RUN** and P1 is unimplemented. [Criterion decisions](discovery/gate-d.md#criterion-decisions--7-december-2026)
- `git diff --check` passed. A Python check verified 88 relative links and their heading anchors, the nine criterion rows, the 57.5/100 planning score, the A$597/month planning benefit floor and the 1.26-month payback at that floor. `git diff --name-only` and `git status --short` showed only the gate record, progress and task register changed in the review worktree.

## Prior commit and buyer evidence check · 7 December 2026

- `git ls-remote --symref origin HEAD 'refs/heads/*'` confirmed `main` at `1b92ffb` and `order-assurance` at `24c1f28`. Fetched both refs and based the local review branch `d0-buyer-evidence-review` on `main`. The initial `work` branch is preserved. `git show` and `git ls-tree -r --name-only HEAD` confirmed the latest commit changes three discovery records and adds no evidence file.
- The session material, workspace file locations and targeted Drive filename search yielded no completed buyer record or dated founder approval. The review records the missing inputs for the incumbent, two substitutes, buyer economics and the observed rubric. Application acceptance remains **NOT RUN**. [Gate D results](discovery/gate-d.md)
- `git diff --check` passed. A Python check verified 73 relative links, all nine dated criterion rows, the 57.5/100 planning rubric arithmetic and the A$597/month planning benefit threshold. The local diff covers only the gate record, progress and task register.

## Prior D0 session review · 7 December 2026

- The fresh local checkout was clean on `work` at `599a85e`. Git status, staged and unstaged diffs, refs, reflog, stash list and object checks showed no local handoff. Recovered it from `origin/order-assurance` at `24c1f28`, one commit beyond `80a54aa`, and checked it out on a new local `order-assurance` branch. The original `work` branch is preserved.
- Checked repository files, history and the session attachment list for completed notes and dated founder decisions. The synthetic packet supports a discovery walkthrough. The last submitted record remains blank. A buyer-specific comparison and economics assessment remain unrun. Updated the dated criterion decisions, task register and this progress entry. [Gate D evidence](discovery/gate-d.md)
- Checked relative links in the three edited documents, verified the carried-forward 57.5/100 rubric total and A$597/month planning threshold, and reviewed the local diff with `git diff --check`. Verified the specifications, mock fixtures and scenario records against the recovered baseline. S01.a–c remain **NOT RUN** and application defects cannot be assessed.

## Prior buyer evidence review · 7 December 2026

Reviewed the supplied template and checked the task attachments. No completed interview notes were available. The only documented comparison is the manual synthetic mock. The buyer's recurring incident, current control gap, export feasibility and economics remain unknown. A buyer-specific benchmark is pending a completed evidence record. Updated the gate record, task register and this progress note. [Evidence review](discovery/gate-d.md)

## D0 follow-up checks

- Checked Git status, staged and unstaged diffs, applicable repository guidance and history from `8a6a150` to `80a54aa`. Software Summer's discovery branch fast-forwarded to the verified `main` tip. Reviewed the four intervening commits for gate evidence and found planning and navigation updates.
- Compared the seven specification files and the three mock files byte-for-byte with their versions in `8a6a150`. Re-read the discovery handoff and checked the existing PDF and CSV against the walkthrough with `pdfinfo`, `pdftotext -layout` and Python. Verified six PDF pages, four CSV data rows, five distinct in-window source keys, exact key separation, the quantity delta, the revision acknowledgement and the Sydney cut-off and grace arithmetic.
- Python verified 97 relative Markdown links across 15 files, the 25-minute agenda and three-minute walkthrough, the A$597/month planning threshold and the 57.5/100 rubric arithmetic. Final diff review and `git diff --check` passed for the four discovery documentation files.
- Application tests, lint, type checking and build were **NOT RUN**. P1 remains held and the repository has no application scaffold.

## Original handoff checks

- `unzip -t <supplied archive>` and Python byte comparison of the seven copied files against the ZIP members. Archive integrity and all seven byte-identical copies verified.
- `pdfinfo docs/discovery/mock-source-orders.pdf` and `pdftotext -layout docs/discovery/mock-source-orders.pdf -`. The packet opens as a six-page, text-native PDF. A one-off Python check verified citations against the PDF/CSV, window and grace calculations, Sydney cut-off, exact customer/PO distinction, quantity delta, revision acknowledgement and five-key totals.
- A Python check verified all 23 relative Markdown file links in the added documents.
- `git diff --cached --check` and staged diff review checked whitespace and verified the changes are limited to documentation and mock evidence.
- Dependency install, application tests, lint, type checking and build were not run. Gate D prevented scaffolding, and the repository has no application or dependency scripts.

## D0 follow-up files

- [Gate D](discovery/gate-d.md) records the evidence search, dated criterion decisions and next experiment.
- [Buyer interview guide](discovery/buyer-interview-guide.md) expands the original outline with a timed script, evidence record and benchmark worksheet.
- [Task register](task-register.md) reconciles completed preparation with the pending buyer experiment and held gate.
- This progress record documents the checks and authorisation dependencies.

## Original handoff files added

- `docs/spec/` contains the seven original v0.2 documents under their supplied filenames.
- `docs/discovery/gate-d.md` records the evidence gaps and lowest-cost follow-up.
- `docs/discovery/five-order-mock-report.md`, `docs/discovery/mock-source-orders.pdf` and `docs/discovery/mock-erp-snapshot.csv` form the research handout. The PDF is a combined, human-readable source packet with one page per version.
- `docs/progress.md` records the gate, scenario status, checks and dependencies.

## Architecture and outstanding decisions

- The conditional A01–A08 decisions remain in force for future work. Stack selection and version pinning are deferred until P1 is authorised. The proposed baseline is a TypeScript/Next.js modular monolith with pure domain functions, Zod, decimal.js and Vitest. Database, provider and deployment work belong to later sprints. [Architecture](spec/04-technical-architecture.md)
- Proposed clarification for P5. B05 describes receipts before `as_of` as eligible and receipts after `as_of` as waiting, with no explicit classification for equality. Preserve the inclusive start/exclusive end of the separate cohort window. Clarify exact `as_of` equality and test both default and zero grace before enabling missing-order logic. A conservative proposal is to defer an absence claim at equality pending a later snapshot. No rule was changed. [Requirements](spec/02-mvp-requirements.md) · [Scenarios](spec/03-user-stories-and-acceptance.md)
- Roadmap accounting needs founder confirmation before M. Its phase table labels 60h base + 15h contingency as M while the envelope and sprint map count that as total including P. Proposed reading is 44h + 11h incremental M, 75h planned total, 80h total hard cap. There is no effect on the P1 allocation. [Roadmap](spec/05-implementation-roadmap.md)
- The outstanding commercial risks are unmeasured recurring pain and net value, unknown differentiation and unverified complete exports. Application defects cannot be assessed until implementation. [Risk register](spec/06-risk-and-validation.md)

## Exact next action

Obtain one completed, permissioned, de-identified record for a qualified Sydney packaging or hygiene wholesaler. Use existing notes or a founder-led conversation within an agreed outreach time box. Capture the most recent escape, discovery relative to dispatch, what existing controls catch, recurrence and impact, and whether both sources can cover the same cohort with exact identifiers in time for review. Use the benchmark worksheet only if the record supports a recurring gap and plausible export path. [25-minute interview guide](discovery/buyer-interview-guide.md) · [Gate D decisions](discovery/gate-d.md)

## Effort and P2 prerequisites

P1 has a 2-hour founder engineering estimate. No P1 engineering was performed. Founder discovery hours, elapsed research effort and platform charges were not tracked. This handoff used no paid runtime AI, customer data or deployment. The roadmap separately estimates 8–15 hours for commercial discovery.

Before P2, record a dated founder-approved Gate D pass or an explicit founder decision for a separate local synthetic portfolio experiment within 20 hours/A$50. Complete and review P1 in that authorised mode. P2 requires a pinned supported runtime and lockfile, working offline synthetic checks for manifest immutability, invalid input and cohort boundaries, exact identifier and decimal validation, and documented scenario status and module boundaries. Keep P2 to F02/F04 and B02/B04/B09 input contracts for safe PDF and atomic CSV ingestion, with S02/S03/S06/S07 traced to the correct slices. [Requirements](spec/02-mvp-requirements.md) · [Roadmap](spec/05-implementation-roadmap.md)

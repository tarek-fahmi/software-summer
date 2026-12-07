# 06 — Founder risk register and commercial validation
**v0.2 · 7 December 2026 · HOLD on build; GO for research-only experiments**

No demand, competitor benchmark, customer data access, or paid pilot validated. All likelihood/impact ratings, numeric targets and costs are provisional assumptions. Founder owns decisions; buyer and domain reviewer are not presumed available. Preserve original discovery mandate and record as historical references. No coding until D gate is authorised; writing these conditional specs does not pass D.

## 1. Assumptions and pre-mortem
Imagine the venture fails after summer: wholesalers already have enough native controls, checking requires a second export and manual verification, errors are rare, the founder spends weeks chasing integrations, and no one pays. Counter this by measuring the exact job before building and selling a scoped diagnostic instead of promising full automation.

| ID | Assumption / importance | Cheap falsification / evidence required |
|---|---|---|
| H01 | Missed orders or mismatches are recurrent, costly (critical) | Ask for last 3 actual examples, counts, time, contribution margin or rework; verify current controls catch/not catch them. No invented error rate. |
| H02 | Independent check preferable to native tools (critical) | Compare same task to two practical alternatives and incumbent/manual baseline; buyer confirms measurable preference. |
| H03 | Export complete, stable and fresh before fulfilment (critical) | Observe sample export/receipt cohort with permission; measure prep time and cut-off. Synthetic only until approved data controls. |
| H04 | Customer IDs/PO/SKU/units available (critical) | Count exact match coverage and unsupported cases; do not fix poor master data as a speculative feature. |
| H05 | Will pay recurring fee (critical) | Specific priced pilot agreement, not positive feedback. Ask if current solution already sufficient. |
| H06 | Repeatable ≤60min onboarding and ≤2h customer code (high) | Time setup on two distinct representative workspaces; no bespoke fork. |
| H07 | AI actually beats template/CSV baseline (high) | Same labelled docs, compare raw extraction, total review, omissions, cost; omit LLM if deterministic adequate. |
| H08 | Reachable market supports growth (high) | Bottom-up qualifying-account sample from directories, identify buyer and realistic outreach; no industry turnover TAM. |
| H09 | Founder can dedicate ≤80 engineering hours (high) | Track actual available time, estimate and contingency; time-box stack spike. |

## 2. Risk register
L/I = qualitative likelihood/impact. No empirical probability claim. Trigger → response; evidence of mitigation required at applicable gate.
| ID | Risk | L/I | Trigger | Response / test |
|---|---|---|---|---|
| R01 | No meaningful recurring loss or manual savings | H/H | 3 of 5 qualified interviews have no relevant repeated pain | Stop assurance; test entry diagnostic if observed pain, otherwise pivot away. O2/H01. |
| R02 | Native ERP/AI already sufficient | H/H | 2 alternatives match desired outcome at lower total cost | Recommend alternative; no build. O6/H02. |
| R03 | False missing-order claim due to incomplete/stale exports | H/H | any false CLEAN or definitive absence without valid coverage | Fail closed, manifest, grace and timestamps; S01/S10/S14/S16; block release. |
| R04 | Incompatible IDs or split orders | H/H | <90% supported cohort coverage in labelled sample | Narrow ICP, explicit unsupported, validate aliases only; S08/S09/S15/S19. No speculative integration. |
| R05 | Revision ambiguity | H/H | frequent patch or unnumbered amendments | Require full version chain; exclude/stop if economics fail; S12/S13. |
| R06 | Extraction omissions or fabricated evidence | H/H | key fields <95% or omitted lines make clean | Independent labels, source confirmation, quote verification, parser/model comparison; S04/S05/S29. |
| R07 | Excessive review/export effort | H/H | benefit <3× fee after all review and prep | Measure paired full workflow, change offer or stop; S31. |
| R08 | Private data unavailable | H/H | prospect cannot share due to policy | Use synthetic demo, obtain written permission/data handling terms before R; don't upload private records to consumer tools. |
| R09 | Tenant leak/prompt injection | M/H | any unauthorized record access or external action | Stop pilot immediately, isolate, investigate, retest S20/S25/S26/S30. |
| R10 | Incorrect fulfilment reliance | M/H | reviewer treats clean as dispatch approval | UI explicit as-of/coverage, report not order import, pilot contract boundaries; S16/S17/S22. No dispatch endpoint. |
| R11 | Runaway spend/retry | M/M | cost exceeds cap or recurring retries | Reserve budgets, timeouts, bounded retries, cancel; S21/S27. Re-estimate actual rates. |
| R12 | Duplicate/stale jobs or edits | M/H | obsolete run published current, duplicate finding/run | version fingerprints, leases, transaction tests; S18/S20/S21. |
| R13 | Support-heavy custom deployments | H/H | >2h code/customer or >1h recurring support/account/mo | standard mapping, price as service if profitable, or reject; no per-customer code forks. |
| R14 | Schedule overrun/learning | H/H | P >20h or M projected >80h | stop at slice gate, narrow verified scope or stop; retain safety. |
| R15 | Outreach non-compliance or reputation damage | M/H | contact lacks applicable permission, opt-out, complaint | Check ACMA rules, manual targeted outreach, suppression list; stop unwanted contact; no bulk automation. |
| R16 | Security and hosting readiness | M/H | no retention/processor/HTTPS/restore review | synthetic only, block R; S24/S28/S30. |
| R17 | Weak recurring SaaS economics | H/H | pilot accepts only one-off audit or churns | price as one-off service, measure labour and contribution; no forced SaaS. |
| R18 | Data deletion failure | M/H | inaccessible-but-not-purged data or backup unknown | revoke access, retry cleanup, disclose backup expiry and local exports; S24. |

## 3. Lean validation playbook (research-only now)
### Experiment E1 — competitor and problem diagnostic (2–3h)
Compare native ERP audit/agent, a suitable commercial order automation tool, and current spreadsheet/manual workflow. Read product docs and test demos/trials only with permission. Ask about export support, revisions, coverage, setup and total cost, not just AI features. Microsoft Business Central, LeonAI, Norvello and Yes AI are starting points (links in 01), not proven worse products. Record actual availability, price quote date, workflow supported, blockers and evidence. If two substitutes cannot be tested, record UNKNOWN; no unsupported superiority claim.

### E2 — tangible no-build demo (2–3h)
Create synthetic 5-order PDF/CSV fixture with 1 clean, 1 missing, 1 wrong quantity, 1 revision, 1 incomplete. Manually produce a 3-minute sample report with evidence, cut-off and limits. No software build, no claim of actual customer's errors. User prefers a prototype before pitching; this tangible mock report is lowest-risk first demo while D blocked. If D passes, use P prototype for further demos. No real customer data before R readiness; permissioned de-identified/synthetic examples can be reviewed outside the app under an agreed safe protocol.

### E3 — local buyer discovery (5–10h; adjust with founder)
Target Sydney packaging/hygiene distributors first, then similar SKU-driven businesses. Use public business directories to identify 25 qualified company-level prospects, not personal contact harvesting. Manually approach suitable publicly listed business channels only after checking applicable rules; no automated cold-call bot or bulk email. ACMA: [avoid sending spam](https://www.acma.gov.au/avoid-sending-spam), [telemarketing](https://www.acma.gov.au/say-no-to-telemarketers), [consent guidance](https://www.acma.gov.au/articles/2024-06/consent-expectations-businesses-using-direct-marketing). A published email does not automatically establish consent. Follow relevant calling rules, identify yourself, honour opt-outs and obtain permission for follow-up material; no recording without appropriate consent and legal review.

Discovery script: "How do you check emailed purchase orders against the sales orders already entered before dispatch? Could you walk me through the last time an order was missed or changed incorrectly?" Ask frequency, order count, current tools, actual review time, export availability, how revisions are handled, who approves spend and whether current checks catch these errors. Ask to show the mock report; do not lead with AI. If there is a verified problem, ask whether a fixed-scope diagnostic or a A$149–299/month pilot with agreed setup fee would be worth paying for. Record verbatim buyer claims with consent and separate from observed workflow. Ask for anonymised examples only via safe agreed process. No prospect contact occurred in writing this suite.

Discovery log columns: account/segment, buyer role, consent/follow-up, current tools, order volume, baseline time, examples and attributable losses, export prep/format, IDs/revisions/unsupported fraction, native alternative, priced offer, response, date, evidence level, decision. Minimise personal data; no unnecessary contact PII in shared docs. Seek ≥5 qualified conversations, ≥2 independent corroborations of the same unmet need, ≥1 signed priced or paid pilot conditional on R. Five interviews are a minimum, not market proof. Stop after 25 qualified approaches/5 demos with no meaningful evidence and revisit segment/offer; do not equate nonresponse with no need.

### E4 — prototype/evaluation (only after D)
Use 20 labelled synthetic or lawfully usable de-identified fixture PDFs (P), at least 30 M, with positive/negative opportunities as in 02. Freeze labels before code; include held-out layouts and negative controls, capture raw versus corrected results. Compare manual, rules-only, AI-assisted and two alternatives where access allowed. Metrics: TP/FP/FN, precision=TP/(TP+FP), recall=TP/(TP+FN) including missed expected findings on abstentions, coverage=eligible supported orders with complete checks / eligible supported orders, exact key-field accuracy by field, missing lines, cost per success including failures, median and range of full process time. Zero denominator => undefined, not 100%. No false CLEAN for incomplete evidence fixtures; all deterministic cases pass. Save dataset ID, source permission, model/version, rule version, prompts, raw counts and limitations. No production performance claim from small fixtures.

### E5 — pilot economics (only after appropriate authorisation)
Measure paired manual and assisted review on the same allowed cohort, alternate order where possible to reduce learning bias, include export/prep and human corrections; separate genuine avoided loss from already caught errors. Apply 01 formula, setup payback and contribution. Obtain signed scope with named buyer, fee, retention, no external write, supported types, expected availability and support limits. Customer approves operational decisions outside app. Start with bounded read-only test, not dispatch dependency. Reassess after 2–4 weeks of pilot usage; recurrence/retention unknown until observed.

## 4. Gate record and stop rules
| Gate | Required evidence | Current result |
|---|---|---|
| D — authorise synthetic software P | Named buyer/job; lawful sample; benchmarkable specific advantage vs 2 substitutes; plausible ≥3× fee and ≤3mo setup payback; ≤20h/A$50; no live sensitive data/irreversible actions/migration; time-boxed outreach; founder approval; score ≥70, all dimensions ≥2 | **FAIL/HOLD:** 57.5 hypothesis score; differentiation, real value and data access unverified; budget not confirmed. E1–E3 only. |
| P — authorise M | P applicable tests passed; ≥5 qualified buyer conversations, ≥2 corroborations, ≥1 paid/signed priced pilot, data permission, tested superiority, evidence-supported score ≥75, benefit/diff/data ≥3; M ≤80h incl contingency, pre-pilot ≤A$200 | **NOT STARTED** |
| R — real-data pilot | M tests all pass, no critical/high security or false-clean defect; processor/hosting/permissions/retention review, HTTPS, backup restore, support/cost cap, pilot contract, customer's explicit acceptance | **NOT STARTED** |
| Scale | Paid repeatability/retention, onboarding and support caps achieved, positive unit contribution, no unresolved high risk | **NOT STARTED** |

Re-run score using actual evidence, mark unknown U rather than optimistic midpoint. Vary sales/risk/effort weights independently ±25% and renormalise if ranking materially affects decision. Stop on non-compensatory failure even with high score. Pivot if error problem weak but entry job is costly AND incumbent gap verified, or if one-off diagnostic profitable without software. Do not authorise M based on portfolio merit alone; separate career project decision if desired.

## 5. Founder decisions still needed
1. Confirm total available summer hours and max cash loss including outreach; accept ≤20h/A$50 P and ≤80h/A$200 total pre-pilot engineering?
2. Are you willing to do the 5–10h targeted buyer discovery and offer a fixed-price diagnostic before full SaaS? A synthetic prototype remains conditional on D.
3. Is the primary success threshold first paying pilot, recurring revenue, or portfolio evidence even if business fails? If portfolio-only, approve separately with a capped budget.
4. Are consented customer exports acceptable after appropriate safeguards, and will you narrow to businesses with stable PO/SKU data rather than build missing integrations?

## 6. Weekly decision template
Date | actual hours/cash | hypothesis | evidence source | score/unknowns | acceptance IDs run | defects | forecast remaining effort | decision GO/HOLD/PIVOT/STOP | next cheapest experiment | founder approval. Update 01 and 02 only when evidence changes the decision; retain version history and linked acceptance cases. No source, pilot, or test results fabricated. No substantive implementation has begun.

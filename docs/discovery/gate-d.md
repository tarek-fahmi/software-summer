# Gate D evidence and next experiment

**7 December 2026 · COMMERCIAL_GATED · HOLD**

The 7 December 2026 review verified `origin/main` at `170e9c3`. The first buyer experiment is **pending**. Buyer evidence and dated founder approval are still missing. The **57.5/100** planning score falls below the 70-point threshold, and the observed score is unknown. Gate D remains **HOLD**. P1 requires a separate session after a recorded founder-approved Gate D pass or explicit, separately scoped `SYNTHETIC_PORTFOLIO_ONLY` authorisation. Commercial Gate D remains on HOLD under that separate authorisation. [Strategy and rubric](../spec/01-product-strategy.md) · [Gate record](../spec/06-risk-and-validation.md) · [Roadmap](../spec/05-implementation-roadmap.md)

## Evidence reviewed

| Source and date | Evidence type | What it supports |
|---|---|---|
| `8a6a150`, 7 Dec 2026, incorporating the mock dated 2 Dec 2026 | Recorded provenance and manual synthetic observation | The five-order report and its PDF/CSV use fictional records. Their locators, quantities, revisions and cut-off can be checked for the demo. Representative buyer data, actual export access and operating performance are unknown. [Mock report](five-order-mock-report.md) |
| `ece628e` and `9078545`, 7 Dec 2026 | Planning and repository documentation added since handoff | Conditional sprint boundaries and navigation. No founder gate approval, buyer statement, budget decision, new sample provenance or substitute comparison. [Sprint playbook](../sprint-playbook.md) · [Project status](../../README.md) |
| `1bd5e8c` and `80a54aa`, 7 Dec 2026 | Task register and repository instructions added since handoff | The register carries forward HOLD and the proposed conversation. The guidance describes how to keep evidence and the plan current. [Task register](../task-register.md) · [Repository guidance](../../AGENTS.md) |
| v0.2 strategy, 7 Dec 2026 | Vendor claims | Microsoft Business Central describes email intake and amendments. Other vendor references concern intake or order entry. Buyer access and performance on the verification job are unknown. [Strategy](../spec/01-product-strategy.md) |
| v0.2 strategy, 7 Dec 2026 | Planning assumptions | A$199/month, A$500 setup and 57.5/100 are inputs to the existing planning case. [Strategy](../spec/01-product-strategy.md) |
| `24c1f28` and `1b92ffb`, 7 Dec 2026 | Prior review records and blank interview template | Record the unfilled submission and the questions for founder-led discovery. [Progress](../progress.md) · [Interview guide](buyer-interview-guide.md) |
| `170e9c3`, 7 Dec 2026 | Verified upstream baseline and prior evidence review | Records the earlier search, including a Drive filename search with no matches. Main is still at this commit and contains the only other advertised branch, `order-assurance` at `24c1f28`. [Baseline commit](https://github.com/tarek-fahmi/software-summer/commit/170e9c30bcc5b177c739a0e5569dc4aa20ecbf34) |

The current review checked the repository tree and discovery history, the material supplied with this request and the workspace file locations. No completed, permissioned, de-identified buyer summary or dated founder decision was available. [Session checks](../progress.md)

## Buyer interview evidence review · 7 December 2026

The last submitted interview template contained only prompts. The interview date and whether the interview took place are unknown.

- **Buyer-reported evidence.** No statements about an incident, recurrence, impact, mock feedback, exports or current controls were supplied.
- **Direct observations.** The reviewed material includes the existing synthetic mock. No buyer workflow, dispatch decision or export was observed in the supplied material.
- **Unknowns.** Buyer qualification, role and reviewer, the last escaped incident and its consequence, when and how it surfaced relative to dispatch, and the period and order and incident counts needed to assess recurrence. It is unknown what the incumbent caught in time or whether it already covers the proposed check.

**Recurring control gap — unknown.** The synthetic cases illustrate possible errors. The available evidence gives no basis to determine whether a qualifying buyer experiences repeated escapes or whether the incumbent already catches them. [Interview guide](buyer-interview-guide.md)

**Pre-dispatch feasibility — unknown.** The fictional packet illustrates an exact customer ID and PO match, exact SKU and unit comparison, and a full revision check against the snapshot's recorded acknowledgement. For the buyer, identify the owner of each source and who can attest that both cover the same accepted-PO cohort, including full revisions and sales orders entered outside the PO receipt window. Verify accepted receipt times, exact identifier coverage and exclusions, which full revisions were acknowledged, and whether the snapshot cut-off and ready time leave enough time for prep and review before the dispatch deadline. [Mock report](five-order-mock-report.md) · [Requirements B01–B08](../spec/02-mvp-requirements.md)

## Criterion decisions · 7 December 2026

| Criterion | Result | Evidence still needed |
|---|---|---|
| Named buyer and specific verification job | **Unmet.** Strategy defines the job and target role. Buyer identity, qualification and a specific escaped incident are unknown after review of the blank submission. [Strategy](../spec/01-product-strategy.md) · [Interview guide](buyer-interview-guide.md) | Obtain a permissioned summary with the qualified buyer's role, the most recent incident, what the incumbent caught, the consequence and recurrence over a defined period. Keep business identity in the permissioned record if shared notes require a de-identified account code. |
| Lawful sample and path to complete, timely exports with exact identifiers | **Partially evidenced.** The fictional sample is available for discovery. Buyer export feasibility is unknown. [Mock report](five-order-mock-report.md) | Get the two source owners' cohort and completeness accounts, identifier coverage and revision acknowledgement. Confirm the cut-off, ready time and prep and review time against dispatch. Keep underlying buyer and customer records outside the repository. |
| Specific, benchmarkable advantage against two practical substitutes | **Unmet.** The incumbent, substitute 1 and substitute 2 are each **UNTESTED**. Buyer access and existing coverage are unknown. Vendor accounts are documented claims. [Strategy](../spec/01-product-strategy.md) · [Benchmark worksheet](buyer-interview-guide.md#follow-up-benchmark-and-economics) | If the buyer supports a recurring gap and a plausible export path, name two alternatives the buyer can use. Run one paired benchmark using the same synthetic cohort and cut-off for all three methods. Record actual actionable findings, misses, false alarms, incomplete coverage and total time to a usable result. Keep unavailable and unrun methods **UNTESTED**. |
| Monthly benefit ≥3× fee and setup payback ≤3 months | **Unmet.** Buyer benefit and agreed prices are unknown. At the planning fees of A$199/month and A$500 setup, the benefit floor is A$597/month and payback at that floor is about 1.26 months. [Buyer economics](../spec/01-product-strategy.md#4-buyer-economics-and-offer) | Value time saved at the loaded wage after prep, confirmation, review, false-alarm handling and retained checks. Add only incremental avoidable loss before dispatch and count each benefit once. Use setup fee ÷ (monthly benefit − monthly fee) for a positive denominator. |
| Prototype within ≤20h and A$50 | **Unmet.** The roadmap plans 16h plus 4h contingency with a cash cap of A$50. Founder commitment to hours and cash is unknown. [Roadmap](../spec/05-implementation-roadmap.md) | Record founder approval of the time and cash allocation. |
| Bounded prototype scope | **Documented for the proposal.** The proposed prototype is local, synthetic and read-only, with live sensitive data, irreversible actions and migration excluded. [Validation gates](../spec/06-risk-and-validation.md#4-gate-record-and-stop-rules) · [Sprint playbook](../sprint-playbook.md) | Carry these boundaries into any subsequent founder authorisation. |
| Time-boxed outreach | **Unmet.** The 25-minute guide is a proposed interview agenda. An agreed founder outreach time box is unknown. [Interview guide](buyer-interview-guide.md) · [E3](../spec/06-risk-and-validation.md#e3--local-buyer-discovery-510h-adjust-with-founder) | Record the founder's agreed outreach limit before a new conversation. |
| ≥70/100 and every dimension ≥2 | **Unmet.** The planning score is 57.5/100. Observed ratings are unknown for benefit, differentiation, sales/trust, founder effort, data/adoption, risk and reach/recurrence. [Rubric](../spec/01-product-strategy.md#3-weighted-founder-fit-rubric-from-master-discovery-prompt) | Rate each supported dimension when evidence arrives. The observed total remains unknown while dimensions are unsupported. |
| Dated founder approval | **Unmet.** No dated founder gate decision was supplied or found in the verified history. [Session checks](../progress.md) | Ask the founder to date and record the decision after reviewing the evidence. |

Five qualified interviews, two independent corroborations and a paid or signed priced pilot are Gate P criteria. Gate R governs real-data readiness. [Gate definitions](../spec/06-risk-and-validation.md)

## Smallest next experiment

Obtain one completed, permissioned, de-identified record from a qualified Sydney packaging or hygiene wholesaler. Use existing notes if available, or agree a founder outreach time box and use the 25-minute guide. Date and source each item. Start with the last escaped incident, discovery relative to dispatch, what the incumbent catches, recurrence and impact. Confirm whether both sources can cover the same cohort with exact identifiers before dispatch and how much prep and review time is available. [25-minute guide](buyer-interview-guide.md) · [Experiments E1–E3](../spec/06-risk-and-validation.md)

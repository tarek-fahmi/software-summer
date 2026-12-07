# Gate D evidence and next experiment

**7 December 2026 · COMMERCIAL_GATED · HOLD**

The 7 December 2026 review found a synthetic example of the proposed verification job. Buyer evidence and dated founder approval are still missing. The recorded **57.5/100** remains a planning hypothesis and the observed score is unknown. The Phase 0 exit decision remains **HOLD**. Phase 1 requires a recorded founder-approved Gate D pass or separate, explicit `SYNTHETIC_PORTFOLIO_ONLY` authorisation. Neither is recorded. [Strategy and rubric](../spec/01-product-strategy.md) · [Gate record](../spec/06-risk-and-validation.md) · [Roadmap](../spec/05-implementation-roadmap.md)

## Evidence reviewed

| Source and date | Evidence type | What it supports |
|---|---|---|
| `8a6a150`, 7 Dec 2026, incorporating the mock dated 2 Dec 2026 | Recorded provenance and manual synthetic observation | The five-order report and its PDF/CSV use fictional records. Their locators, quantities, revisions and cut-off can be checked for the demo. Representative buyer data, actual export access and operating performance are unknown. [Mock report](five-order-mock-report.md) |
| `ece628e` and `9078545`, 7 Dec 2026 | Planning and repository documentation added since handoff | Conditional sprint boundaries and navigation. No founder gate approval, buyer statement, budget decision, new sample provenance or substitute comparison. [Sprint playbook](../sprint-playbook.md) · [Project status](../../README.md) |
| `1bd5e8c` and `80a54aa`, 7 Dec 2026 | Task register and repository instructions added since handoff | The register carries forward HOLD and the proposed conversation. The guidance describes how to keep evidence and the plan current. [Task register](../task-register.md) · [Repository guidance](../../AGENTS.md) |
| v0.2 strategy, 7 Dec 2026 | Vendor claims | Microsoft Business Central describes email intake and amendments. Other vendor references concern intake or order entry. Buyer access and performance on the verification job are unknown. [Strategy](../spec/01-product-strategy.md) |
| v0.2 strategy, 7 Dec 2026 | Planning assumptions | A$199/month, A$500 setup and 57.5/100 are inputs to the existing planning case. [Strategy](../spec/01-product-strategy.md) |
| Recovered handoff at `24c1f28`, 7 Dec 2026 | Prior review record and blank interview template | Records the previous HOLD review, the unfilled submission and the questions for founder-led discovery. [Progress](../progress.md) · [Interview guide](buyer-interview-guide.md) |

The prior review covered Software Summer `main` at `80a54aa` and recorded a targeted Drive filename search with no matches. This review checked the available repository files and history through `order-assurance` at `24c1f28`, confirmed `main` still pointed to `80a54aa`, and checked the session material and attachment list. These sources yielded no completed de-identified interview notes or dated founder decision authorising Phase 1.

## Buyer interview evidence review · 7 December 2026

The last submitted interview template contained only prompts. The interview date and whether the interview took place are unknown.

- **Buyer-reported evidence.** No statements about an incident, recurrence, impact, mock feedback, exports or current controls were supplied.
- **Direct observations.** The reviewed material includes the existing synthetic mock. No buyer workflow, dispatch decision or export was observed in the supplied material.
- **Unknowns.** Buyer role and segment, one recent escaped incident, how it was discovered relative to dispatch, what the incumbent catches, recurrence and impact. Whether both sources can cover the same cohort at a known cut-off before dispatch is also unknown, along with exact customer, PO, SKU and unit coverage, prep and review time, and access to alternatives.

The strongest supported finding is that the five-order packet illustrates the verification job on fictional orders. Whether a specific error repeatedly escapes the buyer's controls and whether both exports can support a pre-dispatch check remain unknown. The evidence review stops here. The incumbent and both substitutes are **untested**. Buyer economics are unknown. [Mock report](five-order-mock-report.md) · [Interview guide](buyer-interview-guide.md)

## Criterion decisions · 7 December 2026

| Criterion | Result | Evidence still needed |
|---|---|---|
| Named buyer and specific verification job | **Unmet.** An owner or sales operations manager at a Sydney packaging or hygiene wholesaler is the target. The job is checking accepted POs and revisions against existing sales orders before dispatch. | Named business and buyer role with a specific recent incident, current control and consequence. |
| Lawful sample and path to complete, timely exports with exact identifiers | **Partially evidenced.** The synthetic packet is available for discovery. Buyer export feasibility is unknown. | Identify who can attest both sources for the same cohort, the export and dispatch cut-offs, revision acknowledgement, and exact customer, PO, SKU and unit coverage. Keep customer records outside this experiment. |
| Specific, benchmarkable advantage against two practical substitutes | **Unmet.** The candidate advantage is evidence-linked detection of an actionable exception missed by current controls while making coverage gaps visible. | Identify two options actually available to the buyer and benchmark the same task against them and the incumbent. All comparisons are **untested**. |
| Monthly benefit ≥3× fee and setup payback ≤3 months | **Unmet.** Buyer inputs and an agreed price are unknown. A$199/month implies A$597/month in benefit before fee under the planning case. | Estimate incremental value after prep and review, then calculate setup payback using benefit after the monthly fee. |
| Prototype within ≤20h and A$50 | **Unmet.** The cap is documented and founder budget approval is missing. | Record approved hours and cash. |
| Bounded prototype scope | **Documented for the proposal.** The plan specifies a local, synthetic, read-only prototype and excludes live sensitive data, irreversible actions and migration. This review remained within discovery. | Include those boundaries in any later founder decision. [Roadmap](../spec/05-implementation-roadmap.md) |
| Time-boxed outreach | **Unmet.** The guide proposes a 25-minute conversation. An agreed outreach time box is unknown. | Record the time box agreed by the founder. |
| ≥70/100 and every dimension ≥2 | **Unmet.** The planning hypothesis remains 57.5/100. Observed ratings are unknown for benefit, differentiation, sales/trust, founder effort, data/adoption, risk and reach/recurrence. | Rate only where evidence supports it. |
| Dated founder approval | **Unmet.** A founder-approved Gate D pass is absent from the reviewed sources. | Record the dated founder decision once evidence supports it. |

Five qualified interviews, two independent corroborations and a paid or signed priced pilot are Gate P criteria. Gate R governs real-data readiness. [Gate definitions](../spec/06-risk-and-validation.md)

## Smallest next experiment

Complete one de-identified evidence record for a qualified Sydney packaging or hygiene wholesaler, using existing interview notes or a founder-led conversation within an agreed outreach time box. Capture the last escaped incident, discovery relative to dispatch, what the incumbent catches, recurrence and impact. Record whether both exports can cover the same cohort with exact identifiers before dispatch and the estimated prep and review time. [25-minute guide](buyer-interview-guide.md) · [Experiments E1–E3](../spec/06-risk-and-validation.md)

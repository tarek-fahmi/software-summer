# Gate D evidence and next experiment

**7 December 2026 · COMMERCIAL_GATED · HOLD**

The 7 December 2026 review found no new commercial evidence that changes Gate D. The recorded **57.5/100** remains a planning hypothesis. A founder-approved Gate D pass is required to enter Phase 1 in commercial mode. Separate, explicit founder authorisation for `SYNTHETIC_PORTFOLIO_ONLY` would permit only that capped experiment. It would leave Gate D on hold. [Strategy and rubric](../spec/01-product-strategy.md) · [Gate record](../spec/06-risk-and-validation.md) · [Roadmap](../spec/05-implementation-roadmap.md)

## Evidence reviewed

| Source and date | Evidence type | What it supports |
|---|---|---|
| `8a6a150`, 7 Dec 2026, incorporating the mock dated 2 Dec 2026 | Recorded provenance and manual synthetic observation | The five-order report and its PDF/CSV use fictional records. Their locators, quantities, revisions and cut-off can be checked for the demo. Representative buyer data, actual export access and operating performance are unknown. [Mock report](five-order-mock-report.md) |
| `ece628e` and `9078545`, 7 Dec 2026 | Planning and repository documentation added since handoff | Conditional sprint boundaries and navigation. No founder gate approval, buyer statement, budget decision, new sample provenance or substitute comparison. [Sprint playbook](../sprint-playbook.md) · [Project status](../../README.md) |
| `1bd5e8c` and `80a54aa`, 7 Dec 2026 | Task register and repository instructions added since handoff | The register carries forward HOLD and the proposed conversation. The guidance describes how to keep evidence and the plan current. [Task register](../task-register.md) · [Repository guidance](../../AGENTS.md) |
| v0.2 strategy, 7 Dec 2026 | Existing vendor capability claims and planning assumptions | Microsoft Business Central describes email intake and amendments. Other vendor references concern intake or order entry. Availability for this buyer, a like-for-like assurance comparison and comparative results are untested. A$199/month and A$500 setup are planning figures. [Strategy](../spec/01-product-strategy.md) |

No buyer statement or observed buyer workflow was available in the reviewed records. The review used the Git history and files through Software Summer `main` at `80a54aa`, plus a targeted Drive filename search on 7 Dec 2026 that returned no matches.

## Buyer interview evidence review · 7 December 2026

The submitted interview template contained only prompts, and no completed notes were attached. The interview date and whether the interview took place are unknown.

- **Buyer-reported evidence.** No statements about an incident, recurrence, impact, mock feedback, exports or current controls were supplied.
- **Direct observations.** The reviewed material includes the existing synthetic mock. No buyer workflow, dispatch decision or export was observed in the supplied material.
- **Unknowns.** Buyer role and segment, what the incumbent caught or missed, effect before dispatch, recurrence and rework, cut-off and export completeness, exact identifiers, prep and review time, and access to alternatives.

There is insufficient evidence to select a recurring problem or define a buyer-specific benchmark. A missed or incorrectly amended accepted PO that escapes current controls before dispatch remains the hypothesis to check. The incumbent and both substitutes remain **untested**. The criterion decisions and 57.5/100 hypothesis score still apply. [Interview guide](buyer-interview-guide.md)

## Criterion decisions · 7 December 2026

| Criterion | Result | Evidence still needed |
|---|---|---|
| Named buyer and specific verification job | **Unmet.** An owner or sales operations manager at a Sydney packaging or hygiene wholesaler is the target. The job is checking accepted POs and revisions against existing sales orders before dispatch. | Named business and buyer role with a specific recent incident, current control and consequence. |
| Lawful sample and path to complete, timely exports with exact identifiers | **Partially evidenced.** The synthetic packet is available for discovery. Buyer export feasibility is unknown. | Identify who can attest both sources for the same cohort, the export and dispatch cut-offs, revision acknowledgement, and exact customer, PO, SKU and unit coverage. Keep customer records outside this experiment. |
| Specific, benchmarkable advantage against two practical substitutes | **Unmet.** The candidate advantage is evidence-linked detection of an actionable exception missed by current controls while making coverage gaps visible. | Identify two options actually available to the buyer and benchmark the same task against them and the incumbent. All comparisons are **untested**. |
| Monthly benefit ≥3× fee and setup payback ≤3 months | **Unmet.** Buyer inputs and an agreed price are unknown. A$199/month implies A$597/month in benefit before fee under the planning case. | Estimate incremental value after prep and review, then calculate setup payback using benefit after the monthly fee. |
| Agreed outreach time box and founder approval for ≤20h/A$50 local synthetic prototype | **Unmet.** The cap is a planning constraint. The 25-minute conversation is proposed. | Record the agreed outreach time box, approved hours and cash, and dated founder approval for the local synthetic, read-only scope. |
| ≥70/100 and every dimension ≥2, with dated founder approval | **Unmet.** The planning hypothesis remains 57.5/100. Observed ratings are unknown for benefit, differentiation, sales/trust, founder effort, data/adoption, risk and reach/recurrence. No dated founder approval was found. | Rate only where observations support it, then record the founder's decision. |

Five qualified interviews, two independent corroborations and a paid or signed priced pilot are Gate P criteria. Gate R governs real-data readiness. [Gate definitions](../spec/06-risk-and-validation.md)

## Smallest next experiment

Complete one de-identified evidence record for a qualified Sydney packaging or hygiene wholesaler. Start with the last incident that escaped the incumbent check, when it was caught and whether it recurs. Include impact, what the mock would change, and whether the exact identifiers and complete export are available before dispatch. Use existing interview notes if available. If the conversation is still pending, agree the outreach time box and use the [25-minute guide](buyer-interview-guide.md). Keep buyer identities and order records outside the public repository. Select a benchmark once the record supports a specific recurring gap and a plausible export path. [Experiments E1–E3](../spec/06-risk-and-validation.md)

# 01 — Product strategy and value criteria
**v0.2 · 7 December 2026 · Research-only hypothesis; not build approval**

## 1. Proposition
**20 words:** Detect missed customer orders, incorrect quantities and overlooked amendments before fulfilment, without replacing existing order management software or established workflows.

Working name: Order Assurance. Buyer: owner or sales operations manager at an independent packaging, hygiene or other repeat-SKU wholesaler in Sydney. User: order desk reviewer. Target hypothesis: 300–1,000 manually handled monthly orders, stable customer/PO/SKU identifiers, digital PDF orders, and exportable complete sales-order snapshots. Not all wholesalers qualify. Geographic expansion: other Australian distributors, then equivalent international workflows; no claim of market size or product-market fit.

**Job to be done:** Before dispatch, verify that accepted customer orders and revisions agree with the records already entered, without rechecking every line by hand. Trigger: cut-off time before dispatch or updated source/ERP snapshot. Output: prioritised, evidence-linked exceptions and explicit coverage gaps. Current alternative: staff recheck inbox/ERP, spreadsheets, automation software or do nothing. The product supplements rather than replaces these tools. The term 'before fulfilment' is conditional on fresh inputs arriving before dispatch; no continuous coverage or prevented loss guarantee.

## 2. Comparative assessment
| Alternative | Advantage | Disqualifying/uncertain issue |
|---|---|---|
| Full order entry | Recurring labour saving; strong portfolio | Existing AI competitors; catalogue mapping, pricing and ERP integration burden |
| Managed order entry | Service fees; hands-on onboarding | Norvello already markets this exact model; support limits scalability |
| Supplier-price intelligence | Straightforward data comparison | Direct substitutes already identified in original discovery record |
| Catalogue quality diagnostic | Public-data demo and low trust barrier | Recurrence and distinct advantage unproved |
| Independent order assurance | Read-only, can check orders produced manually or by other AI | Two private data sources, uncertain error frequency, possible duplicate work and existing auditing features |
| No-build process diagnostic | Lowest sunk cost; reveals which job actually hurts | Service not yet recurring; labour must be priced |

**Competitive hypothesis, not moat:** an independent audit from portable exports across systems, with explicit snapshot coverage, source citations, exception-only review and no ERP write access. Test against the incumbent workflow plus two available alternatives. A lower price or a new UI is insufficient. If the native system can deliver the same coverage/accuracy at lower total cost, recommend that instead. No claim that vendors lack these functions absent hands-on testing.

Current counterevidence (vendor documentation, checked 7 Dec 2026): [Microsoft Business Central Sales Order Agent](https://learn.microsoft.com/dynamics365/business-central/sales-order-agent) automates email-based intake and amendments; [LeonAI Priority ERP order guide](https://www.leonai.io/en/guides/priority-email-orders) addresses missed orders and mapping; [Norvello](https://norvello.ai/) markets managed order intake for smaller distributors; [Yes AI Australia](https://ai-automation.au/resources/automate-sales-order-entry-from-email) describes ERP-connected intake. Claims are not independently benchmarked. International evidence is not proof of Sydney demand. Prior source record `01-venture-discovery-decision-record.md` remains context, not evidence of a gap.

## 3. Weighted founder-fit rubric (from master discovery prompt)
Scores 0–4; observed score unknown where buyer or benchmark evidence absent. Hypothesis ratings below are deliberately conservative, not probabilities. Total = sum(weight × rating/4). A hard failure overrides score.

| Dimension | Weight | 0 / 1 / 2 / 3 / 4 anchors | Assurance H |
|---|---:|---|---:|
| Annual incremental customer benefit before fees |20| <500 / 500–1499 / 1500–3999 / 4000–9999 / ≥10000 AUD |3|
| Differentiation |20| identical / generic cheap-AI / plausible gap / tested against 2 substitutes / paid preference |2|
| Sales/trust |15| inaccessible / long procurement / reachable but private data / direct buyer + 3-min low-friction trial / repeatable paid acquisition |2|
| Founder effort |15| >120 / 81–120 / 61–80 / 41–60 / ≤40 hours including contingency |2|
| Data/adoption |10| inaccessible / bespoke integrations / private manual export / common formats ≤1h setup / public demo + ≤30min setup |2|
| Risk |10| irreversible regulated / unmitigated / bounded substantial review / read-only recoverable / proven safe deterministic |3|
| Reach/recurrence |10| tiny one-off / episodic / recurring unclear reach / credible ≥1000 reachable accounts globally / paid retention |2|

Assurance hypothesis = **57.5/100** (revised conservative rating: effort includes security and tests; real data required for genuine demo; reachable account count not established). Earlier 65/100 was a more optimistic preliminary estimate. Observed score not computable. If effort 61–80h -> 41–60h, data improves to common formats ≤1h, and sales becomes direct low-friction, score rises to 67.5; differentiation tested at 3 raises to 72.5. No automatic gate pass; every change needs evidence. The original generic order automation remains a possible portfolio fallback, not a validated business. No-build discovery is the least-regret current action.

## 4. Buyer economics and offer
Annual benefit before fee = 12 × (net manual review hours saved × loaded hourly wage + verified incremental avoided loss); count only avoided contribution margin/rework, not gross order revenue and not already prevented errors. Setup and monthly fees separate. At A$199/month and A$500 setup, target monthly benefit ≥A$597 and payback setup/(benefit−fee) ≤3 months. Example at A$45/h, 300 orders/month, 1 minute net saved per order = A$225; no avoided loss fails. Base at 600 orders × 1.5 minutes × A$45/60 + A$150 verified loss = A$825; 4.15× fee; setup payback 0.80 months. Upside 1000 × 2min × A$45/60 + A$300 = A$1800; 9.05× fee. All hypothetical, net time includes export prep and false-positive review. Customer's workflow may already catch errors; avoided loss can be zero. Don't assume base case.

Offer experiment: fixed-price A$250–500 audit of a permissioned historical sample, fee credited toward a pilot if agreed; A$149–299/mo subscription only when repeat value established; one-off service if monthly value too low. At A$199 minus A$25 API/storage and A$40 support (1h × A$40), illustrative contribution A$134/account/month before fixed overhead, sales, tax. 70h × A$30 opportunity cost + A$200 cash = A$2300; ~18 account-months before fixed costs. 3 accounts with A$50 monthly fixed costs yield A$352/month, ~6.5 months to recover. Not forecasts. Test support ≤1h/account/mo and onboarding ≤1h, customer-specific code ≤2h. Pricing and buyer's data access are open decisions.

Bottom-up market scenario, not validated TAM: 100 / 500 / 2000 qualifying reachable accounts × A$199 ×12 = A$238,800 / A$1.194m / A$4.776m potential annual revenue at 100% penetration, not expected sales. At 5% adoption, A$11,940 / A$59,700 / A$238,800 ARR. Count real businesses through industry directories/ABN/business websites; sample whether they use repeat identifiers, digital POs and exportable records, then estimate qualifying share with uncertainty. Do not use industry turnover as software TAM. Sydney-first outreach then national/international only after paid repeatability.

## 5. Business objectives and non-compensatory gates
| ID | Objective / target |
|---|---|
| O1 | Detect genuine missed or incorrect orders; ≥95% precision and recall on supported labelled findings, deterministic cases 100%; zero false clean results for incomplete evidence fixtures. |
| O2 | Save net reviewer effort or attributable losses; ≥3× monthly fee and ≤3-month setup payback, paired measurements. |
| O3 | Low adoption and repeatability: ≤60 min setup; ≤2h customer-specific code; no required live integrations. |
| O4 | Safe bounded automation: no external writes; zero cross-tenant disclosure; auditable evidence; unknown ≠ pass. |
| O5 | Solo scope: P ≤20h/A$50; M ≤80h incl. 25% contingency; pre-pilot cash ≤A$200; fixed monthly cost target ≤A$100; actual usage tracked. |
| O6 | Commercial differentiation: 2 practical alternatives tested; 5 qualified interviews, 2 corroborate unmet need, 1 paid/signed priced pilot; credible repeat demand and data permission. |

D: before coding, lawful synthetic/public sample, benchmarkable gap, named buyer/job, plausible 3× value/≤3-month payback, founder budget approval, time-boxed outreach and ≥70 hypothesis score with all ratings ≥2. Currently **not passed**. P: prototype technical checks and O6 evidence, ≥75 evidence-supported score with value/differentiation/data ≥3; before full MVP. R: all M tests, live-data controls, written pilot scope, retention, provider/hosting review, cost cap; before real-data operation. See 06. No irreversible external action at any gate.

## 6. Iteration and pivot rules
If verification adds duplicate work, offer a measured intake diagnostic; pivot to order entry only if current tools cannot meet a specific need and the same gates pass. If missing IDs or complete exports are common, narrow segment or stop rather than build a generic ERP connector. If revisions are too complex, disable that supported subtype transparently, rerun economics and obtain acceptance. If no recurring loss, consider one-off diagnostics or abandon. If no paid preference, do not build. Maintain shared code only after evidence (extract/normalise/match); avoid speculative platform abstractions.

# Buyer discovery guide · 25 minutes

Test whether a recurring order error escapes existing controls and whether the buyer can run an exact, read-only check before dispatch. Interview one owner or sales operations manager at a Sydney packaging or hygiene wholesaler that handles accepted repeat-SKU POs and already records sales orders. Use the synthetic [report](five-order-mock-report.md), [PDF packet](mock-source-orders.pdf) and [CSV snapshot](mock-erp-snapshot.csv). Ask for a verbal account and aggregate estimates. Leave customer records, live screens, order identifiers, recordings and personal contact details out of the evidence record.

| Time | Questions and actions |
|---|---|
| 0–2 min | Confirm the segment, role and who checks orders before dispatch. Ask permission to take summary notes. |
| 2–10 min | “Walk me through the last accepted PO that was missed or amended incorrectly.” When did the team discover it relative to dispatch, how did it surface, and what happened next? What did the existing check catch in time and what slipped through? Ask for up to two other examples, then a recent period, order volume and counts by error type, including errors already caught. Ask about rework time, direct costs or attributable contribution margin using ranges. If there is no example, record that answer. |
| 10–13 min | Run the three-minute walkthrough below. Ask the buyer to point to one result that would change their next action and one their controls already cover. |
| 13–20 min | Ask the buyer to talk through a real dispatch deadline without showing records. Where do accepted receipts and full amendments live, and who can account for every accepted PO in the window? Can the export include all sales orders for that cohort regardless of entry date, with a known snapshot cut-off before dispatch? How late can exports arrive and who can attest completeness on each side? Ask about exact customer ID and PO across both sources, exact SKU and unit, accepted receipt timestamps, explicit full replacements and recorded ERP revision acknowledgement. Ask what gets excluded and how often. |
| 20–25 min | Estimate current check time per batch and batches per month. Ask separately for export prep, source confirmation, exception review and false-alarm follow-up minutes per batch, including any incumbent steps that would still be needed. Ask about one-time setup and restrictions on exports or tools. Confirm the check worth comparing, available alternatives and who decides on spend. Read back the summary and confirm which figures are estimates. |

## Three-minute walkthrough

1. **0:00–1:00.** Show the report manifest and identify the PDF and CSV. Six source pages represent five keys. The declared receipt window ends at 11:00 AEDT on 2 December, the export cut-off is 13:00 and the mock review is 13:15. Explain the two fictional completeness attestations and the 30-minute grace period. The comparison covers only this cohort and cut-off.
2. **1:00–2:00.** Point to PDF page 2. `C02 / PO-001` has no row in the covered export, and CSV row 2 is for `C01 / PO-001`, which is clean on supported checks. Then show page 3 and row 3 for the 10-to-8 quantity difference. Ask what the reviewer would check before dispatch.
3. **2:00–3:00.** Show pages 4–5 and row 4. The latest full replacement is v2 and the snapshot acknowledges v1 despite the matching quantity. Page 6 and row 5 illustrate why matching quantities still leave an unconfirmed line incomplete. Ask which result adds information and which duplicates a current control. The synthetic report records candidates for review as of the export. Dispatch decisions stay with the buyer. [Rules B01–B08](../spec/02-mvp-requirements.md)

## Blank evidence record

Record the source and date with each item. Use **observation** for something witnessed, **buyer statement** for a reported event or estimate, **vendor claim** for documentation, **planning assumption** for a proposed input and **unknown** for missing evidence. Capture business name and buyer role if agreed. Use an account code if the business name cannot be recorded in shared notes and flag the named-buyer criterion as unresolved there.

| Field | Evidence, source and date |
|---|---|
| Interview date, business name or account code, sector, Sydney qualification, buyer role, note permission | |
| Specific verification job, reviewer, dispatch deadline and incumbent workflow | |
| Last missed or incorrectly amended PO, when/how discovered, what the control caught before dispatch and what escaped | |
| Other examples, period, order count, incidents by type, caught count, escaped count and confidence | |
| Incremental rework/direct cost or attributable contribution margin for escaped cases, with range and basis | |
| Export owner, format, accepted-PO window, ERP as-of time, ready time, dispatch deadline, completeness and attestation on each side | |
| Exact customer/PO/SKU/unit coverage, receipt times, revision format and acknowledgement, exceptions and estimated exclusions | |
| Current minutes per batch and batches per month, proposed prep, confirmation, review, false-alarm handling and retained incumbent steps, loaded hourly cost and one-time setup | |
| Mock result that changes action, result already covered, reviewer action and evidence needed | |
| Available substitutes, licence/access limits, price source and date, spend authority | |
| Unknowns, contradictory evidence and smallest follow-up | |

## Follow-up benchmark and economics

Run a paired comparison only if the buyer identifies a recurring gap and a plausible export path. Use the same synthetic cohort, cut-off and inputs for the buyer's incumbent workflow and two accessible substitutes. The first candidates are a native ERP report or audit and a spreadsheet reconciliation using the same exports. If either is the incumbent or unavailable, identify a distinct option the buyer can access, such as an existing order-intake tool with applicable verification features. Record vendor documentation as claims with a source and date. Mark any method that cannot run the same task **untested** and record why. The manual mock is the answer key for the comparison, with no measured product performance. [Experiment E1](../spec/06-risk-and-validation.md)

| Method | Cut-off, eligible coverage and gaps | Revision handling | Setup, prep and review minutes | Usable evidence for the reviewer | Cost and access limits | Status |
|---|---|---|---|---|---|---|
| Incumbent workflow | | | | | | Untested |
| Substitute 1 | | | | | | Untested |
| Substitute 2 | | | | | | Untested |

Compare correct actionable findings, missed and spurious findings, and cases left incomplete. Check whether reviewers can trace each result to the source and export or manifest and whether they reach a usable answer before dispatch. An advantage requires evidence of better detection, coverage or total review effort on that same check.

Use buyer inputs to estimate **monthly benefit before fee** as net labour savings plus incremental avoidable loss. Net labour savings are the difference between current labour and total proposed labour (prep, confirmation, review, follow-up and any retained checks), valued at the loaded wage. Incremental loss includes only the attributable contribution margin or rework that the proposed check could avert before dispatch beyond what current controls already prevent. Count each cost once. Use ranges for uncertain inputs and leave unsupported inputs unknown. Compare the result with **3 × monthly fee**. Calculate **setup fee ÷ (monthly benefit before fee − monthly fee)** only when the denominator is positive and check for **≤3 months**. Capture buyer-side setup effort separately. No buyer estimate is available yet. [Strategy and buyer economics](../spec/01-product-strategy.md)

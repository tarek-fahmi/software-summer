# Synthetic spreadsheet benchmark

**7 December 2026 · D0 discovery evidence only**

Compared a basic quantity lookup and a guarded spreadsheet on the same synthetic cohort and export cut-off as the [five-order mock](five-order-mock-report.md). The input was the [six-page PO packet](mock-source-orders.pdf) and [four-row ERP snapshot](mock-erp-snapshot.csv). Expected outcomes were set by the manual mock before scoring. No buyer records were used.

The basic sheet compares the exact customer/PO and SKU/unit, then checks quantity. The guarded sheet also checks accepted-source window membership, export coverage and receipt grace before treating an absent order as missing, compares the ERP's acknowledged revision against the latest accepted full replacement, and withholds clearance for an unconfirmed source quantity. A reviewer still has to confirm the extracted source fields, identify full replacements, attest coverage, and act on exceptions.

| Customer / PO | Expected | Basic lookup | Guarded spreadsheet |
|---|---|---|---|
| C01 / PO-001 | CLEAN | CLEAN | CLEAN |
| C02 / PO-001 | MISSING_ORDER | MISSING_ORDER | MISSING_ORDER |
| C01 / PO-002 | WRONG_QUANTITY (−2 EA) | WRONG_QUANTITY | WRONG_QUANTITY |
| C01 / PO-003 | REVISION_MISMATCH (v2 expected, v1 acknowledged) | CLEAN | REVISION_MISMATCH |
| C01 / PO-004 | INCOMPLETE (source quantity unconfirmed) | CLEAN | INCOMPLETE |

The basic sheet classified **3/5** correctly and surfaced **2/3** actual findings, with one missed finding, two false clears, and no false findings. The guarded sheet classified **5/5** correctly, surfaced all three findings, and produced no false clears or false findings in this cohort. The basic lookup's miss and false clear on PO-003 are two descriptions of the same outcome, not two independent order errors.

The workbook formulas were recalculated and checked after a LibreOffice round trip. Six controlled input changes exercised coverage, revision acknowledgement, source confirmation, quantity, grace period, and the exclusive end of the receipt window. No human workflow duration or buyer benefit was measured.

## What this changes

Use the guarded sheet as a candidate substitute in the first buyer comparison. Show the matching-quantity stale revision (PO-003) and ask whether the buyer's current method reliably catches that case before dispatch. If there is a recurring gap and an export is available in time, compare the actual incumbent and two practical substitutes on the same cohort, including export preparation, source review, time to an actionable answer, and false alerts.

This synthetic comparison does not establish differentiation, buyer demand, export feasibility, or economics. The buyer-specific incumbent and substitutes are unverified. Gate D remains **HOLD**; P1 is not authorised, and application acceptance tests remain **NOT RUN**.

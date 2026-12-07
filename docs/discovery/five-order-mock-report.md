# Five-order mock assurance report

**Synthetic research handout · manual comparison · 2 December 2026**

Comparing the source orders with the sales-order snapshot surfaced three exceptions worth reviewing. One order passed the supported checks and one needs source confirmation. The evidence refers only to this declared cohort and snapshot.

| Manifest item | Declared value |
|---|---|
| Batch | SYN-D0-001 |
| Accepted PO receipt window | `2026-12-01T00:00:00Z` inclusive to `2026-12-02T00:00:00Z` exclusive. Sydney local time is 1 Dec 11:00 to 2 Dec 11:00 AEDT. |
| Export cut-off (`as_of`) | `2026-12-02T02:00:00Z` (2 Dec 13:00 AEDT) |
| Mock review clock | `2026-12-02T02:15:00Z` (2 Dec 13:15 AEDT). Snapshot age 15 minutes, within the 24-hour freshness threshold. |
| Receipt grace period | 30 minutes as of export |
| Source and export cohort attestations | Both explicitly declared complete by the fictional demo operator at the mock review clock. These declarations cover the supplied cohort. The reviewer confirms source line contents separately. |
| Inputs | [Synthetic PO packet](mock-source-orders.pdf) and [synthetic sales-order snapshot](mock-erp-snapshot.csv). CSV row numbers below include the header on row 1. |

Six supplied source versions represent **five in-window order keys**. Counts are **1 CLEAN · 3 FINDINGS · 1 INCOMPLETE · 0 WAITING**. No out-of-window or rejected source pages are in this example. The two versions of `C01 / PO-003` count as one order.

| Exact customer / PO | Result | Evidence as of export | Suggested reviewer action |
|---|---|---|---|
| `C01 / PO-001` | **CLEAN** | Source p. 1, “LINER-01 EA 10.0000”; CSV row 2 records the same exact SKU, unit and quantity for revision 1. | No discrepancy on the supported checks. |
| `C02 / PO-001` | **FINDINGS · MISSING_ORDER** | Source p. 2 records the accepted order at `2026-12-01T23:00:00Z`, 180 minutes before export. Both attestations are present. The snapshot has no row for this exact customer and PO. Row 2 belongs to `C01`. | Check the order desk and ERP for this accepted order. This is a point-in-time absence from the supplied export. |
| `C01 / PO-002` | **FINDINGS · WRONG_QUANTITY** | Source p. 3, “LINER-01 EA 10.0000”; CSV row 3 has `8.0000 EA`. Actual minus expected is `−2.0000 EA`. | Confirm the intended quantity with the order desk. |
| `C01 / PO-003` | **FINDINGS · REVISION_MISMATCH** | Source pp. 4–5 show accepted versions 1 and 2 in receipt order. Page 5 identifies v2 as a full replacement. CSV row 4 acknowledges v1, although the quantity equals the expected `12.0000 EA` on v2. | Verify whether the amendment was acknowledged in the ERP. |
| `C01 / PO-004` | **INCOMPLETE** | Source p. 6 shows “TAPE-03 EA 5.0000” with line quantity unconfirmed. CSV row 5 also shows `5.0000 EA`. Source confirmation is still required before that quantity check can pass. | Confirm the source line and reassess. |

The supported checks illustrated here use exact customer/PO and SKU/unit identifiers, decimal quantities and explicit revision acknowledgement. Missing or false cohort attestation would block the missing-order conclusion. The example establishes no inbox-wide coverage, lost revenue, dispatch authorisation, processing accuracy, or review time savings. It contains no customer data and was prepared by hand. [Business rules B01–B07](../spec/02-mvp-requirements.md)

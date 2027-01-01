# DTOS Test Cases — Core Platform, Security & Regression Suite

**Document ID:** TC-DTOS-CORE-001  
**Automated Sources:** `tests/dtos.test.ts` and `firestore.rules.test.ts`  
**Latest Run:** **18 / 18 Pass** (3 suites, 0 failed)

These test cases run automatically on every build verification cycle to prevent regressions while individual role levels undergo manual QA (Cycles 2–6).

---

## 1. Billing Exact Decimal Math (`BIL`)

| TC ID | Req ID | Test Scenario | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-BIL-001 | REQ-BIL-07 | Worked example (`1700 - 10% discount = 1530, +10% tax = 1683`) | `discountAmount: 170`, `taxableSubtotal: 1530`, `taxAmount: 153`, `total: 1683` | Pass |
| TC-BIL-002 | REQ-MNU-04 | Post-tax dish prices without floating-point drift | `1000 @ 10% = 1100`; `19.99 @ 8.25% = 21.64` | Pass |
| TC-BIL-003 | REQ-BIL-08 | Reject fixed discount exceeding subtotal | Throws validation error (`101` on subtotal `100`) | Pass |
| TC-BIL-004 | REQ-BIL-11 | Optional service charge on taxable subtotal | `1000 + 10% tax + 5% service charge = 1150` | Pass |

---

## 2. Multi-Tenant Isolation & Separated Staff RBAC (`AUT` / `STF`)

| TC ID | Req ID | Test Scenario | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-RBAC-001 | REQ-AUT-09 | Cross-tenant access blocked | Waiter from `spice-garden` requesting `harbor-roast` tables receives `403` | Pass |
| TC-RBAC-002 | REQ-STF-06 | Owner-only endpoints blocked for Waiter & Cashier | Order history, reports, and staff management return `403` | Pass |
| TC-RBAC-003 | REQ-STF-06 | Waiter blocked from billing & cashier summary | `/bills` and `/cashier/summary` return `403` for Waiter | Pass |
| TC-RBAC-004 | REQ-STF-06 | Cashier blocked from cleaning tables | `/tables/:id/clean` returns `403` for Cashier | Pass |
| TC-RBAC-005 | REQ-STF-06 | Kitchen blocked from billing, reports, and settings | `/bills`, `/settings`, and `/reports` return `403` for Kitchen | Pass |

---

## 3. QR Ordering, Stock, Kitchen Display, Billing & Tables (`ORD` / `KIT` / `TBL` / `BIL`)

| TC ID | Req ID | Test Scenario | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-ORD-001 | REQ-ORD-10 | Zero-stock dish blocked from ordering | Ordering `dish_sg_kebab` (0 stock) returns `409` | Pass |
| TC-ORD-002 | REQ-ORD-05 | Customer order response hides `internalNo` | `order.internalNo === undefined` | Pass |
| TC-TBL-001 | REQ-TBL-03 | Waiter cannot clean table with unpaid orders | Table 4 clean returns `409` while unpaid; succeeds (`200`) after payment | Pass |
| TC-BIL-005 | REQ-BIL-12 | Cashier discount cap enforced server-side (`%` and fixed) | Exceeding `cashierMaxDiscountPercent: 10` returns `403` | Pass |
| TC-BIL-006 | REQ-BIL-13 | Void unpaid bill keeps orders payable & blocks paying voided bill | Void returns `200`; paying voided bill returns `409` | Pass |
| TC-BIL-007 | REQ-BIL-09 | Prevent duplicate payment on paid bill | First pay returns `200`; second pay returns `409` | Pass |
| TC-BIL-008 | REQ-BIL-14 | Cashier Z-report reflects paid & voided counts | `voidedTodayCount >= 1` and `paidBillCount >= 1` | Pass |
| TC-KIT-001 | REQ-KIT-03 | Forward-only kitchen transitions | Jumping `pending → completed` returns `409`; `pending → making → completed` returns `200` | Pass |
| TC-TBL-002 | REQ-STF-07 | Table deletion permissions & occupied guard | Waiter gets `403`; occupied Table 4 returns `409`; unused Table 9 deletes (`200`), disables QR (`404`), and allows re-creation | Pass |
| TC-RPT-001 | REQ-RPT-01 | Owner sales report endpoint | Returns numeric `netRevenue`, `serviceChargeTotal`, and `topItems` array | Pass |

---

## 4. Secure File Uploads (`BRD` / `NFR-SEC`)

| TC ID | Req ID | Test Scenario | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-UPL-001 | REQ-NFR-SEC-06 | Unauthenticated & Waiter logo uploads blocked | Unauthenticated returns `401`; Waiter returns `403` | Pass |
| TC-UPL-002 | REQ-NFR-SEC-06 | SVG and disguised fake PNG bytes rejected | Returns `400` for both invalid uploads | Pass |
| TC-UPL-003 | REQ-NFR-SEC-06 | External logo URL rejected on restaurant update | `https://example.com/logo.png` returns `400` | Pass |
| TC-UPL-004 | REQ-BRD-02 | Valid PNG upload served safely with `nosniff` | Returns `201`, local UUID path, served with `image/png` and `X-Content-Type-Options: nosniff` | Pass |
| TC-UPL-005 | REQ-NFR-SEC-07 | Path traversal & malformed logo filenames rejected | `..%2F..%2Fserver.ts` and `not-a-uuid.svg` return `400` | Pass |

---

## 5. Firestore Security Rules Verification ("Dirty Dozen")

| TC ID | Req ID | Test Scenario | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-SEC-001 | REQ-NFR-ISO-01 | Enforces `rules_version = '2'` and default-deny catch-all first | Verified by `firestore.rules.test.ts` + ESLint | Pass |
| TC-SEC-002 | REQ-NFR-ISO-01 | Covers every collection declared in `firebase-blueprint.json` | Verified by `firestore.rules.test.ts` | Pass |
| TC-SEC-003 | REQ-NFR-SEC-01 | Blocks unverified email spoofing, blanket reads, and role self-escalation | Verified by `firestore.rules.test.ts` | Pass |
| TC-SEC-004 | REQ-NFR-ISO-02 | Enforces immutable `slug`, terminal bill/order locks, server timestamps, `existsAfter` | Verified by `firestore.rules.test.ts` | Pass |
| TC-SEC-005 | REQ-PLT-14/16 | Status allowlist updated to `['active', 'inactive', 'due', 'suspended', 'archived']` | Verified by ESLint and deployed via `fax.DeployRules` | Pass |

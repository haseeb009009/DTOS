# DTOS Master QA Test Plan (V-Model)

**Document ID:** TP-DTOS-001  
**Version:** 2.0 (Cycle 1.2 — Super Admin v2 & Subscription Lifecycle Complete)  
**Methodology:** V-Model — Continuous Verification & Validation  
**Last Updated:** December 31, 2026  
**Related Specs:** [Functional Requirements](../../docs/02-requirements/04-functional-requirements.md), [Traceability Matrix](../../docs/02-requirements/07-traceability-matrix.md), [Bug & Change Log](../bug-reports/01-super-admin-qa-bugs-and-changes.md)

---

## 1. Objective

Validate DTOS **level by level** as a production-ready multi-tenant restaurant management SaaS portal, verifying functional correctness, role-based access control (RBAC), tenant isolation, automated subscription lifecycles, exact billing arithmetic, and security rules simultaneously with every development cycle.

---

## 2. Test Environment

| Item | Value |
| --- | --- |
| Development Portal | `<private-dev-environment>` |
| Shared QA Portal | `https://ais-pre-ndkzdpzdippeg5kdrepnav-1001906864888.asia-southeast1.run.app` |
| Runtime Stack | React + Vite + TypeScript + Express 5 + Node.js (`0.0.0.0:3000`) |
| Cloud Persistence | Firebase Firestore (configured locally via `firebase-applet-config.json`; see `firebase-applet-config.example.json`) |
| Auth Providers | Email / Restaurant Username + Password (`scrypt`), Registered-Only Google Sign-In |
| Automated Runner | `node:test` via `npx tsx --test` + ESLint (`@firebase/eslint-plugin-security-rules`) |

---

## 3. Scope

### In Scope (Cycles 1, 1.1 & 1.2 — Completed & Verified)
- **Authentication & Google Eligibility:** Registered-only Google Sign-In, email verification enforcement, identifier mismatch checks, deactivated user block, generic login error messages, dismissible notification popup (`X`).
- **Super Admin Restaurant Management & Lifecycle:** Mandatory `*` field indicators, searchable world currency combobox, `inactive` default status on creation, per-restaurant IANA `timezone`, ISO `country`, `taxId`, archiving (unique username reserved), restore, ownership transfer, archived GDPR JSON export, slug-confirmed permanent purge, server-side pagination/sorting, and bulk actions (`suspend`, `send_reminder`, `export_csv`).
- **Subscription Plans & Change Governance:** Custom plan CRUD (`trial` 7 days, `monthly`, `yearly`, `custom`), per-plan feature flags (`qrOrdering`, `kitchenDisplay`, `reports`, `multiBranch`, `customBranding`), subscriber count badges, delete `409` guard when active subscribers exist, **Migrate & Delete** workflow, and per-restaurant `planHistory` viewer.
- **Billing, Partial Payments, Refunds & Voids:** Clickable status badge → plan/discount/due modal, partial installment payments, full `payments` ledger per invoice, refund & void controls with required void reasons, optional `taxId` stamping, and clean printable/shareable invoices.
- **Multi-Currency Revenue Normalization:** Configurable base currency & editable FX rates (`GET/PATCH /api/platform/fx-rates`), normalized KPIs (`MRR`, `ARR`, `collected`, `refunded`, `pending`, `overdueAging`, `trialConversionPercent`, `churnPercent`, `expiringNext7Days`, `inGracePeriod`, `expiredInactive`), plus per-currency native breakdown.
- **Automated Subscription Lifecycle & Monitor UI:** Scheduled monitor sending timezone-aware 3-day expiry reminders (once per cycle), 1-day grace period with full dashboard access, automatic deactivation after grace ends, dedicated `InactiveAccountScreen` with Contact Support button, renewal/reactivation preserving historical data, monitor health bar with manual run trigger, expiring watchlist, and manual grace extension (`+days`).
- **Audited Support Impersonation:** Modal requiring ticket ref, reason, access mode (`read_only` vs `write`), and duration (`15`/`30`/`60` min); backend enforces `403 IMPERSONATION_READ_ONLY` on mutations in read-only mode; live workspace banner with mode/ticket/expiry and session end on Exit.
- **Support Directory & Inbound Ticketing Queue:** Read-only support info card + owner ticket submission/view; Super Admin queue filtering by status/priority/search, replies, status/priority updates, SLA age indicator, and private per-restaurant support notes.
- **Searchable Audit Log & Targeted Announcements:** Server-side audit search/filter/pagination, expandable JSON `details`, formula-injection-safe CSV export, and announcements targeted by plan, status, country, `startsAt`, and `expiresAt`.
- **Accessibility Polish:** `Escape` closes modals, `role="dialog"` / `aria-modal="true"` / `aria-label` on modals and icon buttons, clear focus rings.

### Deferred / Out of Scope for Dev QA Phase
- Production-only hardening: durable SQL/cloud DB migration replacing in-memory demo store, disabling `demo-login`, removing `previewResetToken`, and integrating external SMTP/SMS providers.
- Deep functional QA for Owner/Admin, Cashier, Waiter, Kitchen, and Customer QR screens (Cycles 2–6).
- Final visual/aesthetic redesign (Cycle 7).

---

## 4. Test Strategy & Levels (V-Model Right Side)

| Test Level | Focus | Tool / Method | Location |
| --- | --- | --- | --- |
| Unit Testing | Exact minor-unit decimal billing math, timezone-aware calendar boundary math | Automated (`node:test`) | `tests/dtos.test.ts`, `tests/subscription.test.ts` |
| Static Security Verification | Firestore rules AST lint (`rules_version = '2'`, default deny, RBAC, status allowlists) | Automated (`eslint` + `node:test`) | `firestore.rules`, `firestore.rules.test.ts` |
| Integration / API & RBAC Testing | Tenant isolation, auth, plans, migration, partial payments/refunds/voids, FX metrics, impersonation read-only locks, tickets, targeted announcements, GDPR export/purge, CSV formula safety | Automated (`node:test` + HTTP fetch) | `tests/dtos.test.ts`, `tests/subscription.test.ts`, `tests/superadmin_v2.test.ts` |
| System / UI Exploratory QA | Forms, searchable combobox, notifications, print/PDF invoice, monitor UI, bulk actions, modal keyboard accessibility | Manual QA portal testing | `testing/test-cases/01-super-admin-test-cases.md` |
| Regression Testing | Re-run all 4 automated test files + build + type-check before closing each cycle | Automated CLI | Root scripts |

---

## 5. Entry & Exit Criteria

### Exit Criteria (Cycle Sign-Off)
- **100%** of automated tests pass (**32 / 32** passing in Cycle 1.2).
- Build (`npm run build`), TypeScript (`tsc --noEmit`), and Firestore rules lint (`npx eslint firestore.rules`) exit `0`.
- **0** open `S1` (Critical/Blocker) or `S2` (Major) defects.
- All QA change requests are implemented, retested, and documented in `bug-reports/`.
- Dev server restarted and healthy after final edits.

---

## 6. Cycle 1–1.2 Requirements-to-Test Traceability

| Requirement ID | Feature / Change Request | Linked Test Cases | Status |
| --- | --- | --- | --- |
| REQ-PLT-01..16 | Restaurant CRUD, isolation, quotas, currency search, `*` markers, inactive default, archive, KPI strip | TC-PLT-001..016 | Pass |
| REQ-PLT-17 *(CR-012)* | Per-restaurant IANA `timezone`, ISO `country`, `taxId`, ownership transfer, GDPR export & slug-confirmed purge | TC-SA2-007, TC-SA2-008 | Pass |
| REQ-PLT-18 *(CR-013)* | Server-side pagination/sorting & bulk actions (`suspend`, `send_reminder`, `export_csv`) | TC-SA2-009, TC-SA2-010 | Pass |
| REQ-PLN-01..05 | Custom subscription plans (`trial` 7d, `monthly`, `yearly`, `custom`) | TC-PLN-001..005 | Pass |
| REQ-PLN-06..07 *(CR-014)* | Plan feature flags, subscriber count, delete `409` guard, **Migrate & Delete**, `planHistory` | TC-SA2-004 | Pass |
| REQ-INV-01..04 | Status modal → plan, discount `%`, due/pending, print/PDF/share | TC-INV-001..008 | Pass |
| REQ-INV-05..06 *(CR-015)* | Partial installments, `payments` ledger, refund/void with reason, `taxId` stamping, FX normalization & KPIs | TC-SA2-001, TC-SA2-002 | Pass |
| REQ-SUB-01..06 *(CR-011)* | 3-day reminder (timezone-aware), 1-day grace period, auto-deactivation, `InactiveAccountScreen`, renewal/reactivation, Monitor UI & grace extension | TC-SUB-001..009, TC-SA2-003 | Pass |
| REQ-AUD-01..02 *(CR-016)* | Server-side audit search/filter/pagination, expandable JSON details, formula-safe CSV export | TC-SA2-005 | Pass |
| REQ-IMP-01..02 *(CR-017)* | Support impersonation modal (`read_only` vs `write`, ticket ref, reason, expiry), backend `403` enforcement, exit endpoint | TC-SA2-006 | Pass |
| REQ-SUP-01..03 | Customer support info directory (Super Admin edit + owner read) | TC-SUP-001..004 | Pass |
| REQ-SUP-04..05 *(CR-018)* | Support ticketing queue (owner submit + Super Admin filter/reply/priority/status) & private notes | TC-SA2-011, TC-SA2-012 | Pass |
| REQ-ANN-01 *(CR-019)* | Targeted announcements (`targetPlans`, `targetStatuses`, `targetCountries`, `startsAt`, `expiresAt`) | TC-SA2-013 | Pass |
| REQ-SET-08..09 | Super Admin profile, email, change password & forgot password | TC-SET-001..005 | Pass |
| REQ-AUT-01..09 | Email/username/password + strict registered-only Google Sign-In | TC-AUT-001..010 | Pass |
| REQ-NFR-ISO-01..05 | Multi-tenant isolation & Firestore security rules | TC-SEC-001..005 | Pass |
| REQ-NFR-ACC-01 *(CR-020)* | Modal `Escape` close, `role="dialog"`, `aria-modal`, `aria-label`, focus polish | TC-SA2-014 | Manual Check |

---

## 7. Sign-Off Record

| Role | Cycle | Status | Notes |
| --- | --- | --- | --- |
| Automated CI / Engineering Check | Cycles 1, 1.1 & 1.2 (Super Admin v2) | **PASS** | 32/32 tests, `tsc --noEmit`, `npm run build`, `eslint firestore.rules`, dev server restarted |
| Manual QA Tester | Cycle 1.2 (Super Admin v2) | Pending browser spot-check | Ready to verify on dev/shared portal and advance to Cycle 2 (Owner/Admin) |

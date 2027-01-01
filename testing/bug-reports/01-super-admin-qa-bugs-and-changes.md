# DTOS QA Bug Reports & Change Request Log — Cycles 1, 1.1 & 1.2 (Super Admin)

**Document ID:** BR-DTOS-SA-002  
**Cycles:** 1 (Core), 1.1 (Subscription Lifecycle), 1.2 (Super Admin v2)  
**Last Updated:** December 31, 2026

This document tracks every defect discovered during development/QA, every change request raised for the **Super Admin** and subscription lifecycle levels, and verification status.

---

## 1. Summary

| Category | Total | Closed / Fixed | Open |
| --- | --- | --- | --- |
| Bugs (`BUG-*`) | 12 | 12 | 0 |
| Change Requests (`CR-*`) | 20 | 20 | 0 |
| Deferred Production / Next-Cycle Items | 4 | 0 | 4 (Deferred by design) |

---

## 2. Resolved Bug Reports

| Bug ID | Severity | Priority | Summary | Root Cause | Resolution | Linked TC / Req | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **BUG-001** | S1 | P1 | Firestore `PERMISSION_DENIED` writing `users/{uid}/private/profile` | Duplicate/blind profile writes triggered during `onAuthStateChanged` before auth claim/doc readiness | Guarded with `inFlightProfileEnsures` + `ensuredProfileUids` and removed blind write from `onAuthStateChanged`; deployed rules | TC-SEC-003 / REQ-NFR-ISO-01 | Closed (Verified) |
| **BUG-002** | S1 | P1 | Strict enforcement needed so only registered DTOS emails/usernames can use Google Sign-In | Need explicit server-side eligibility checks covering registration, email verification, mismatch, deactivation, and restaurant status | Implemented strict eligibility verification in `server/firebaseAuth.ts` + dismissible `NotificationPopup` with `X` | TC-AUT-001..010 / REQ-AUT-01 | Closed (Verified) |
| **BUG-003** | S2 | P1 | Selecting ambiguous currency (e.g. `USD`) in `CurrencyCombobox` could resolve to first symbol match (`ARS` for `$`, `£`, `Rs`) | Lookup matched solely on `symbol` without storing the selected ISO `code` | Stored `selectedCode` in component state and added `PREFERRED_SYMBOL_CODE` fallback map | TC-PLT-003 / REQ-PLT-12 | Closed (Verified) |
| **BUG-004** | S3 | P2 | Printing/saving Invoice PDF showed dark modal backdrop behind invoice | Modal overlay `bg-black/45` and scroll constraints were not reset in `@media print` | Added `.print-modal-backdrop` and `.print-only-card` print CSS overrides | TC-INV-007 / REQ-INV-04 | Closed (Verified) |
| **BUG-005** | S3 | P2 | Plan enable/disable and delete actions in `PlansTab` lacked error UI | `toggleActive` and `deletePlan` had no `try/catch` or visible error banner | Wrapped both calls in `try/catch` and added dismissible inline `actionError` banner | TC-PLN-004..005 / REQ-PLN-04..05 | Closed (Verified) |
| **BUG-006** | S2 | P1 | `POST /api/platform/restaurants/:id/subscription` referenced `owner` before declaration | Missing `ownerMember` / `owner` lookup before building JSON response | Added `ownerMember` and `owner` lookup prior to returning `res.status(201).json(...)` | TC-INV-002 / REQ-INV-02 | Closed (Verified) |
| **BUG-007** | S2 | P2 | Automated owner-login creation test failed with `403 RESTAURANT_INACTIVE` after CR-005 | Newly created restaurants intentionally start as `inactive` until a plan is activated | Updated test to assert `inactive` + `403 RESTAURANT_INACTIVE`, activate via paid trial, then test logins | TC-PLT-005..007 / REQ-PLT-16 | Closed (Verified) |
| **BUG-008** | S3 | P2 | Super Admin settings test used `user.name` and hardcoded password | API uses `fullName` and seeds random admin password unless env var set | Updated test to assert `fullName`, `401` on wrong password, and full reset → relogin → rotate token flow | TC-SET-001..004 / REQ-SET-08..09 | Closed (Verified) |
| **BUG-009** | S2 | P1 | `PlansTab` Migrate & Delete modal sent `{ targetPlanId }` while backend expects `{ migrateToPlanId }` | Frontend/backend payload key mismatch discovered by `tests/superadmin_v2.test.ts` | Updated `handleMigrateAndDelete` in `src/components/PlansAndInvoicesTabs.tsx` to send `migrateToPlanId` | TC-SA2-004 / REQ-PLN-07 | Closed (Verified) |
| **BUG-010** | S3 | P2 | `PlatformAdminView` KPI cards referenced `mrrBase`/`arrBase`/`pendingBase` instead of `normalizedMrr`/`normalizedArr`/`normalizedPending` | Field name mismatch caught by `tsc --noEmit` | Updated KPI bindings in `src/views/PlatformAdminView.tsx` to exact `PlatformMetrics` field names | TC-SA2-002 / REQ-INV-06 | Closed (Verified) |
| **BUG-011** | S3 | P2 | `SubscriptionModal` referenced non-existent `PlanChangeRecord.changeType` | Type mismatch caught by `tsc --noEmit` | Removed `changeType` display badge in `src/components/SubscriptionModal.tsx` | TC-SA2-004 / REQ-PLN-07 | Closed (Verified) |
| **BUG-012** | S2 | P2 | UTC midnight-boundary test in `tests/subscription.test.ts` failed after seeded restaurants gained `timezone: 'Asia/Karachi'` | In `Asia/Karachi` (UTC+5), `2027-01-07T23:55Z` is already Jan 8 (2 days away, not 3) | Set `r1.timezone = 'UTC'` and `r2.timezone = 'UTC'` explicitly in the UTC boundary test while adding a dedicated UTC vs `Asia/Karachi` test in `superadmin_v2.test.ts` | TC-SUB-008, TC-SA2-003 / REQ-SUB-06 | Closed (Verified) |

---

## 3. QA Change Requests (`CR-*`)

### Cycle 1 — Super Admin Core (`CR-001`–`CR-010`)
| CR ID | Req ID | Summary | Linked TCs | Status |
| --- | --- | --- | --- | --- |
| **CR-001** | REQ-PLT-12 | Searchable world currency dropdown with prefix-first matching (`~160` ISO 4217 currencies) | TC-PLT-002..003 | Done & Verified |
| **CR-002** | REQ-PLT-13 | Red `*` markers on mandatory fields across Super Admin forms | TC-PLT-001 | Done & Verified |
| **CR-003** | REQ-PLT-14 | Archive restaurant (preserve data, permanently unique username) + Restore | TC-PLT-008..010, TC-PLT-012 | Done & Verified |
| **CR-004** | REQ-PLT-15 | Remove `Total staff` counter from Super Admin KPI strip | TC-PLT-011 | Done & Verified |
| **CR-005** | REQ-PLT-16 | Newly created restaurants default to `inactive` status | TC-PLT-007 | Done & Verified |
| **CR-006** | REQ-INV-01..04 | Status click → plan, amount, discount `%`, due/pending, print/PDF/share invoice | TC-INV-001..008 | Done & Verified |
| **CR-007** | REQ-PLN-01..05 | Custom subscription plans (`trial` 7d, `monthly`, `yearly`, `custom` quotas) | TC-PLN-001..005 | Done & Verified |
| **CR-008** | REQ-SUP-01..03 | Customer Support contact tab (Super Admin edit + owner read, safe URL validation) | TC-SUP-001..004 | Done & Verified |
| **CR-009** | REQ-SET-08..09 | Super Admin Settings (profile, email, change password, forgot password) | TC-SET-001..005 | Done & Verified |
| **CR-010** | REQ-NFR-USE-05 | Clean professional live QA portal wording | Manual UI review | Done & Verified |

### Cycle 1.1 — Automated Subscription Lifecycle (`CR-011`)
| CR ID | Req ID | Summary | Linked TCs | Status |
| --- | --- | --- | --- | --- |
| **CR-011** | REQ-SUB-01..06 | Automated 3-day expiry reminder, 1-day grace period, auto-deactivation, dedicated `InactiveAccountScreen` with Contact Support button, scheduled idempotent monitor, and renewal/reactivation | TC-SUB-001..009 | Done & Verified |

### Cycle 1.2 — Super Admin v2 Upgrade (`CR-012`–`CR-020`)
| CR ID | Req ID | Summary | Linked TCs | Status |
| --- | --- | --- | --- | --- |
| **CR-012** | REQ-PLT-17 | Per-restaurant IANA `timezone`, ISO `country`, `taxId`, ownership transfer, archived GDPR JSON export, slug-confirmed permanent purge | TC-SA2-007..008 | Done & Verified |
| **CR-013** | REQ-PLT-18 | Server-side pagination/sorting on Restaurants + bulk actions (`suspend`, `send_reminder`, `export_csv`) | TC-SA2-009..010 | Done & Verified |
| **CR-014** | REQ-PLN-06..07 | Plan feature flags, subscriber count, delete `409` guard, **Migrate & Delete** modal, and per-restaurant `planHistory` | TC-SA2-004 | Done & Verified |
| **CR-015** | REQ-INV-05..06 | Partial installment payments, `payments` ledger, refund/void controls, `taxId` stamping, editable FX rates & normalized multi-currency KPIs (`MRR`, `ARR`, `pending`, `byCurrency`) | TC-SA2-001..002 | Done & Verified |
| **CR-016** | REQ-AUD-01..02 | Server-side searchable/filterable/paginated Audit Log with expandable JSON `details` and formula-injection-safe CSV export | TC-SA2-005 | Done & Verified |
| **CR-017** | REQ-IMP-01..02 | Audited support impersonation modal (`ticketRef`, `reason`, `read_only`/`write`, `15`/`30`/`60`m), backend `403` lock on `read_only` mutations, live banner, and session end | TC-SA2-006 | Done & Verified |
| **CR-018** | REQ-SUP-04..05 | Inbound support ticket queue (owner submit + Super Admin filter/reply/priority/status/SLA age) and private internal notes per restaurant | TC-SA2-011..012 | Done & Verified |
| **CR-019** | REQ-ANN-01 | Targeted & scheduled announcements (`targetPlans`, `targetStatuses`, `targetCountries`, `startsAt`, `expiresAt`) filtered server-side | TC-SA2-013 | Done & Verified |
| **CR-020** | REQ-NFR-ACC-01 | `Escape` closes modals, `role="dialog"`, `aria-modal="true"`, `aria-label` on modals and icon buttons, clean focus states | TC-SA2-014 | Done & Verified |

---

## 4. Deferred / Open Items for Production & Upcoming Cycles

| Item ID | Area | Notes | Target Cycle |
| --- | --- | --- | --- |
| **OPEN-001** | Production Auth & Persistence Hardening | Migrate in-memory store to durable DB, disable `demo-login`, remove `previewResetToken` | Release / Phase 07 |
| **OPEN-002** | External Email / SMS Delivery | Connect transactional email/SMS provider for password resets, expiry reminders, and ticket replies | Release / Phase 07 |
| **OPEN-003** | Owner, Cashier, Waiter, Kitchen & Customer QR QA | Level-by-level manual QA sign-off after Super Admin completion | Cycles 2–6 |
| **OPEN-004** | Final Visual Design Polish | Aesthetic redesign after functional sign-off of all role levels | Cycle 7 |

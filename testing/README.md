# DTOS Testing & QA Documentation (V-Model)

**Methodology:** V-Model (Simultaneous Verification & Validation)  
**Product:** DTOS (DineTree OS) — Multi-Tenant Restaurant Management SaaS  
**Current QA Stage:** Cycle 1.2 — **Super Admin v2 & Automated Subscription Lifecycle (Completed & Verified)**  
**Next QA Stage:** Cycle 2 — Owner/Admin Level (Pending Tester Review)  
**Last Updated:** December 31, 2026

---

## 1. V-Model Alignment

In the V-Model, every specification phase on the left side pairs directly with a testing phase on the right side so QA documentation evolves alongside implementation:

```text
  Requirements & QA Specs (docs/02-requirements/)      Acceptance Testing (testing/test-cases/)
       \                                                     /
        System Design & RBAC (docs/03-design/)        System & Security Testing (firestore.rules.test.ts)
             \                                             /
              API & Module Design (server/, server.ts) Integration Testing (tests/*.test.ts)
                   \                                     /
                    Implementation (src/, server/)   Unit Testing (Billing Math & Timezone Monitor)
```

---

## 2. Folder Structure

| Path | Purpose |
| --- | --- |
| [test-plans/01-dtos-qa-test-plan.md](test-plans/01-dtos-qa-test-plan.md) | Master QA test plan, scope, environments, entry/exit criteria, severity matrix, and V-Model traceability summary |
| [test-cases/01-super-admin-test-cases.md](test-cases/01-super-admin-test-cases.md) | Super Admin test cases covering Cycle 1 core, Cycle 1.1 automated subscription lifecycle, and Cycle 1.2 Super Admin v2 features |
| [test-cases/02-tenant-and-core-test-cases.md](test-cases/02-tenant-and-core-test-cases.md) | Automated & regression test cases for RBAC, tenant isolation, billing math, QR ordering, KDS, uploads, and Firestore rules |
| [bug-reports/01-super-admin-qa-bugs-and-changes.md](bug-reports/01-super-admin-qa-bugs-and-changes.md) | Resolved defects (`BUG-001`–`BUG-012`), QA change requests (`CR-001`–`CR-022`), and deferred production items |

---

## 3. Latest Verification Snapshot (Cycle 1.2)

| Verification Gate | Command / Check | Result |
| --- | --- | --- |
| Production Build | `npm run build` (`compile_applet`) | **Pass** |
| TypeScript Type Check | `tsc --noEmit` (`lint_applet`) | **Pass** (0 errors) |
| Firestore Rules Static Audit | `npx eslint firestore.rules` | **Pass** (0 errors) |
| Automated Test Suites | `npx tsx --test tests/dtos.test.ts tests/subscription.test.ts tests/superadmin_v2.test.ts firestore.rules.test.ts` | **32 / 32 Pass** (5 suites, 0 failed) |
| Dev Server Restart | `restart_dev_server` | Healthy |

### Automated Suites Breakdown
- **DTOS Firestore Rules Security Verification (Dirty Dozen):** 4 / 4 Pass
- **DTOS Billing Exact Decimal Math:** 4 / 4 Pass
- **DTOS Security, Tenant Isolation & Core Flows:** 10 / 10 Pass
- **Automated Restaurant Subscription Expiry, Reminder & Auto-Deactivation:** 6 / 6 Pass
- **Super Admin v2 Upgrade Suite:** 8 / 8 Pass

---

## 4. QA Level-by-Level Roadmap

| Cycle | Level / Scope | Status |
| --- | --- | --- |
| Cycle 1 | **Super Admin Core** (auth, restaurants, currency search, archive, plans, invoices/dues, support, settings) | **Completed & Verified** |
| Cycle 1.1 | **Automated Subscription Lifecycle** (3-day reminder, 1-day grace period, auto-deactivation, inactive screen, renewal/reactivation) | **Completed & Verified** |
| Cycle 1.2 | **Super Admin v2 Upgrade** (partial payments/refunds/voids, FX normalization, monitor UI, plan features/migration/history, audit search/CSV, impersonation modes, timezone/country/taxId, owner transfer, GDPR export/purge, pagination/bulk actions, support tickets, targeted announcements, Escape/ARIA) | **Completed & Verified** |
| Cycle 2 | **Owner / Admin** (branding, menu, staff, tables/QR, quotas, reports, support tickets) | Planned |
| Cycle 3 | **Cashier** (billing, discounts, voids, cash/card payments, Z-report) | Planned |
| Cycle 4 | **Waiter** (floor view, dine-in orders, bill requests, table reset) | Planned |
| Cycle 5 | **Kitchen (KDS)** (station filters, timers, forward-only transitions) | Planned |
| Cycle 6 | **Customer QR Menu** (mobile responsiveness, allergens, cart, join/separate orders) | Planned |
| Cycle 7 | **Production Hardening & Visual Polish** (durable DB migration, disable demo-login, external email/SMS, aesthetic UI redesign) | Planned |

---

## 5. How to Run Automated Tests

```bash
# Run Firestore rules security check + all automated API/unit suites
npx eslint firestore.rules && npx tsx --test tests/dtos.test.ts tests/subscription.test.ts tests/superadmin_v2.test.ts firestore.rules.test.ts

# Type-check frontend & backend
npx tsc --noEmit

# Production build check
npm run build
```

> **Note on Requirement IDs:** Cycle 1–1.2 requirement IDs (`REQ-PLT-12`–`18`, `REQ-PLN-01`–`07`, `REQ-INV-01`–`06`, `REQ-SUB-01`–`06`, `REQ-SUP-01`–`05`, `REQ-AUD-01`–`02`, `REQ-IMP-01`–`02`, `REQ-ANN-01`, `REQ-SET-08`–`09`) are synced across `docs/02-requirements/04-functional-requirements.md`, `docs/02-requirements/07-traceability-matrix.md`, and `testing/`.

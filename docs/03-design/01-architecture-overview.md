# DTOS Architecture Overview

**Milestone:** 03 - System Design
**Version:** 0.1 (proposed, for review)
**Related:** [MVP Scope](../02-requirements/01-mvp-scope.md), [Non-Functional Requirements](../02-requirements/05-non-functional-requirements.md), [Database Design](02-database-design.md), [Tenant Isolation](03-tenant-isolation.md)

## 1. Purpose

This document describes the main pieces of DTOS, how they connect, and why each major technical choice was made. It is the blueprint that development (Phase 05) will follow.

## 2. System context

Three kinds of people use DTOS, all through a web browser. No app download is needed.

```mermaid
flowchart LR
    C["Customer<br/>phone browser"] --> W
    S["Restaurant staff<br/>kitchen, waiter, owner"] --> W
    SA["Platform Super Admin"] --> W
    W["DTOS web application"] --> API["Server logic<br/>checks role + restaurant"]
    API --> DB[("Database<br/>PostgreSQL")]
    API --> FS[["File storage<br/>logos, photos, videos"]]
    DB -. "live updates" .-> W
```

## 3. Main building blocks

| Block | What it does | Related requirements |
| --- | --- | --- |
| Customer app | QR menu, cart, ordering, live order status, bill request. No login. | REQ-QRM-*, REQ-ORD-* |
| Staff app | Role-based screens: kitchen board, table and billing screen, owner admin panel. | REQ-KIT-*, REQ-TBL-*, REQ-BIL-*, REQ-MNU-*, REQ-STF-*, REQ-SET-* |
| Platform admin area | Super Admin creates and suspends restaurants. | REQ-PLT-* |
| Server logic | Enforces roles and restaurant boundaries, calculates prices and totals, handles stock safely. | REQ-AUT-*, REQ-NFR-SEC-*, REQ-NFR-REL-* |
| Database | Stores all data. Every restaurant's rows are tagged with that restaurant's ID. | All modules |
| File storage | Holds logos, dish photos and videos in a separate folder per restaurant. | REQ-BRD-02, REQ-MNU-06, REQ-MNU-07 |
| Live updates | Pushes new orders to the kitchen and status changes to the customer without refreshing. | REQ-KIT-02, REQ-ORD-11 |

## 4. One web app, three areas

A single web application serves everyone. The address decides which area opens.

| Area | Address pattern | Who |
| --- | --- | --- |
| Customer menu | `/m/{qr-token}` | Diner scanning a table QR code |
| Staff and owner app | `/app/{restaurant-slug}/...` | Logged-in restaurant users |
| Platform admin | `/platform/...` | Super Admin |

A restaurant is identified by its slug in the address. Custom domains per restaurant are out of scope for the MVP.

## 5. Key flows in the architecture

### 5.1 Customer places an order

```mermaid
sequenceDiagram
    participant C as Customer phone
    participant S as Server logic
    participant D as Database
    participant K as Kitchen screen
    C->>S: Scan QR, open /m/token
    S->>D: Find table by token, create session ID
    S-->>C: Branded menu with both prices
    C->>S: Place order
    S->>D: Check stock, save order, reduce stock
    D-->>K: Live update: new order, Pending
    K->>S: Move to Making
    S->>D: Save status
    D-->>C: Live update: Making
```

### 5.2 Why the server calculates money

Prices, tax, discounts and totals are always calculated on the server, never trusted from the phone. This keeps the bill equal to what the customer saw (REQ-NFR-REL-05).

## 6. Design decisions

All decisions are **proposed**. Each can be changed, but a change should be recorded here.

| ID | Decision | Why | Alternative considered |
| --- | --- | --- | --- |
| D-01 | Web application only, no native mobile apps | Matches the charter. QR codes open directly in the browser, with nothing to install. | Native apps: more work, no benefit for diners |
| D-02 | One web application with three areas (customer, staff, platform) | One codebase is simpler to build and test for a solo project. | Separate apps per role: more to maintain |
| D-03 | Stack: Next.js (React) for the web app, Supabase for database, login, file storage and live updates | Gives PostgreSQL, built-in authentication, row-level security, file storage and real-time updates in one service. Works well with AI-assisted development and has a free tier for the demo. | Own Node.js server plus separate database: more setup and more to secure |
| D-04 | One shared database, every business table carries `restaurant_id`, protected by row-level security | Simplest way to run many restaurants safely. Detailed in [Tenant Isolation](03-tenant-isolation.md). | Separate database per restaurant: stronger separation but costly and complex for the MVP |
| D-05 | Restaurant identified by a slug in the address (`/app/{slug}`) | Works without custom domains. | Subdomains: more setup, later |
| D-06 | Live updates through database real-time subscriptions, with automatic refresh every 10 seconds as a fallback | Meets the 5 second target (REQ-NFR-PRF-03, 04). | Refresh-only: too slow |
| D-07 | Money stored as exact decimals (2 places), calculated on the server, rounded half-up, one rule everywhere | Avoids rounding mistakes (REQ-NFR-REL-05, 06). | Floating-point numbers: rounding errors |
| D-08 | Dishes and deals are soft-deleted; order lines keep a copy of the dish name and price | Past orders and bills stay correct (REQ-MNU-10, US-MNU-05). | Hard delete: breaks history |
| D-09 | One static QR token per table; every scan creates a new customer session | Matches decision Q5 in the decisions log. | Regenerating QR codes: wastes paper |
| D-10 | Bills are printed using the browser print dialog with a print-friendly layout | No printer integration is needed (REQ-NFR-CMP-04). | Direct receipt-printer integration: later |
| D-11 | Staff log in with email and password through Supabase Auth; roles are stored in our own `restaurant_members` table | Allows one person to belong to several restaurants (REQ-AUT-06). | Role stored on the user: cannot support several restaurants |
| D-12 | Customers have no login. The server validates the session ID on every customer request, and customers never talk to the database directly | Keeps customer access narrow and testable (REQ-NFR-SEC-08). | Anonymous direct database access: harder to secure |

## 7. Environments

| Environment | Purpose |
| --- | --- |
| Local | Development on the developer's computer |
| Production demo | Live demo link for the portfolio |

Both environments use two seeded demo restaurants so that features and tenant isolation can be tested (REQ-NFR-MNT-02).

## 8. Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| A mistake in access rules leaks data between restaurants | Enforce rules in the database (row-level security) and test with dedicated isolation test cases |
| Large dish videos slow the menu | 5 MB limit, load video only when the dish detail opens (REQ-NFR-PRF-06) |
| Two customers order the last unit at once | Stock is reduced in one safe database step that fails if stock is too low (see [Database Design](02-database-design.md)) |
| Reliance on one hosted service | Keep business logic in standard PostgreSQL and normal code so that a move is possible later |

## 9. v1.0 Multi-Level SaaS Architecture Update

- **Role Hierarchy:** `super_admin` (full audited tenant access + SaaS plans/quotas/announcements) → `owner_admin` (tenant management, reports, service charge, branding, granular staff permissions) → separated staff (`cashier`, `waiter`, `kitchen`) → `customer` (QR session).
- **SaaS Plan Quotas:** `starter` (10 tables / 6 staff / 30 dishes), `growth` (25 tables / 15 staff / 80 dishes), and `enterprise` (100 tables / 50 staff / 300 dishes) enforced server-side on creation endpoints.
- **Persistence & Security:** Express API + exact integer minor-unit billing math (`server/money.ts`) + real-time tenant-scoped SSE (`server/realtime.ts`) + device-storage image upload validation (`uploads/logos`) + Firebase Firestore sync & hardened security rules (`firestore.rules`).

## 10. Cycles 1.1–1.2 Super Admin v2 & Subscription Lifecycle Architecture

- **Timezone-Aware Subscription Monitor (`server/subscriptionMonitor.ts`):** Evaluates each restaurant against its own configured IANA `timezone` (`Asia/Karachi`, `America/New_York`, `UTC`, etc.) to trigger idempotent 3-day reminders, 1-day grace periods, post-grace auto-deactivation (preserving all tenant records), and instant reactivation on renewal. Protected API routes and login return structured `403 SUBSCRIPTION_EXPIRED_INACTIVE` payloads feeding `InactiveAccountScreen.tsx`.
- **Super Admin v2 Modular Route Layer (`server/platformV2.ts`):** Cleanly separated Express routes for:
  - FX rate configuration & multi-currency normalization metrics (`computePlatformMetrics`)
  - Partial installment ledgers, invoice refunds, and voids with audit reasons
  - Plan migration (`POST /api/platform/plans/:id/migrate-and-delete`) & per-restaurant `planHistory`
  - Searchable/paginated audit logs & formula-injection-safe CSV exports (`csvSafeCell`)
  - Time-limited support impersonation sessions enforced directly in `resolveTenantAccess` (`403 IMPERSONATION_READ_ONLY` on mutating requests in read-only mode)
  - Ownership transfer, GDPR JSON export, archived-only slug-confirmed permanent purge, and bulk actions
  - Inbound support ticketing queue, private per-restaurant notes, and server-filtered targeted announcements (`announcementMatchesRestaurant`)
- **Modular Admin UI (`src/components/`):** `SubscriptionMonitorTab.tsx`, `AuditAndTicketsTabs.tsx`, `SuperAdminModals.tsx`, upgraded `PlansAndInvoicesTabs.tsx`, `InvoiceModal.tsx`, and `SubscriptionModal.tsx`, all using `Escape` dismissal, `role="dialog"`, `aria-modal="true"`, and accessible icon-button labels.


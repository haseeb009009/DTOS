# DTOS Test Cases — Cycle 1: Super Admin Level

**Document ID:** TC-DTOS-SA-001  
**Cycle:** 1 (Platform Super Admin)  
**Test Environment:** Dev / Shared QA Portal + Automated API Suite (`tests/dtos.test.ts`)  
**Status Legend:** `Pass` = Verified (Automated or Fixed & Compiled) | `Manual Check` = Ready for QA browser confirmation

---

## 1. Authentication & Strict Google Sign-In (`AUT`)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-AUT-001 | REQ-AUT-01 | Reject unregistered Google account | Account `random.stranger@gmail.com` is not in DTOS | Call `POST /api/auth/google-login` with valid Google token for stranger | Returns `403` with code `ACCOUNT_NOT_REGISTERED` and notification popup explains why | Auto | Pass |
| TC-AUT-002 | REQ-AUT-01 | Reject unverified Google email | Google token has `emailVerified: false` | Call `POST /api/auth/google-login` | Returns `403` with code `EMAIL_NOT_VERIFIED` | Auto | Pass |
| TC-AUT-003 | REQ-AUT-01 | Reject identifier mismatch (different email) | Typed `waiter@spicegarden.demo`, signed in with `owner@spicegarden.demo` | Call `POST /api/auth/google-login` with `expectedIdentifier` | Returns `403` with code `IDENTIFIER_MISMATCH` | Auto | Pass |
| TC-AUT-004 | REQ-AUT-01 | Reject identifier mismatch (unassigned restaurant slug) | Waiter belongs to `spice-garden` only | Call `POST /api/auth/google-login` with `expectedIdentifier: 'harbor-roast'` | Returns `403` with code `IDENTIFIER_MISMATCH` | Auto | Pass |
| TC-AUT-005 | REQ-AUT-08 | Block deactivated user via Google Sign-In | `waiter@spicegarden.demo` has `isActive: false` | Call `POST /api/auth/google-login` | Returns `403` with code `ACCOUNT_DEACTIVATED` | Auto | Pass |
| TC-AUT-006 | REQ-PLT-06 | Block login when all assigned restaurants are suspended | `spice-garden` has `status: 'suspended'` | Call `POST /api/auth/google-login` | Returns `403` with code `RESTAURANT_SUSPENDED` | Auto | Pass |
| TC-AUT-007 | REQ-AUT-01 | Allow registered owner with matching `@username` | Owner exists and restaurant is `active` | Call `POST /api/auth/google-login` with `expectedIdentifier: '@spice-garden'` | Returns `200`, valid Bearer token, `preferredSlug: 'spice-garden'` | Auto | Pass |
| TC-AUT-008 | REQ-AUT-01 | Allow verified Platform Admin email as Super Admin | Configured `PLATFORM_ADMIN_EMAIL` is verified | Call `POST /api/auth/google-login` | Returns `200`, `user.isSuperAdmin === true` | Auto | Pass |
| TC-AUT-009 | REQ-AUT-04 | Reject malformed email/username & wrong password | Any user | 1) Login with `bad email!@#` 2) Login with wrong password | 1) Returns `400` (`INVALID_FORMAT`); 2) Returns `401` generic error `Invalid email, username, or password.` | Auto | Pass |
| TC-AUT-010 | REQ-NFR-USE-04 | Dismissible error notification popup with `X` | Login screen open | Trigger any failed login or blocked Google check | Crisp notification popup appears describing the issue with a working close (`X`) button | Manual Check | Ready |

---

## 2. Restaurant Creation, Mandatory Fields & Currency Search (`PLT`)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-PLT-001 | REQ-PLT-13 *(CR-002)* | Mandatory fields marked with red `*` | Super Admin logged in | Open **New restaurant** / **Edit restaurant** modal and inspect labels | Every required field displays a red `*` indicator | Manual Check | Ready |
| TC-PLT-002 | REQ-PLT-12 *(CR-001)* | Searchable world currency dropdown prefix filter | Open Create/Edit Restaurant modal or Plan modal | Click **Currency** input and type `u` | Dropdown shows matching world currencies starting with `U` (`UAH`, `UGX`, `USD`, `UYU`, `UZS`, etc.) with code, name, and symbol directly underneath | Manual Check | Ready |
| TC-PLT-003 | REQ-PLT-12 *(CR-001)* | Selecting ambiguous symbol displays exact chosen currency | Open Currency dropdown | Type `usd` and select **USD — US Dollar (`$`)** | Field retains and displays `$ · USD — US Dollar` (not `ARS` / Argentine Peso) — verified fix for `BUG-003` | Manual Check | Ready |
| TC-PLT-004 | REQ-PLT-09 | Reject new owner creation without initial password | Super Admin logged in | `POST /api/platform/restaurants` with new owner email and omitted `ownerPassword` | Returns `400` refusing creation without initial password | Auto | Pass |
| TC-PLT-005 | REQ-PLT-01, REQ-PLT-09 | Create restaurant with initial password & log in via username / `@username` / email | Super Admin logged in | Create `cedar-courtyard`, activate plan, log in via plain username, `@cedar-courtyard`, and owner email | All three login formats succeed (`200`) with `preferredSlug: 'cedar-courtyard'` | Auto | Pass |
| TC-PLT-006 | REQ-PLT-04 | Edit restaurant basic details | Existing restaurant | Open Edit modal, update details, save | Changes persist and appear immediately in the table | Manual Check | Ready |

---

## 3. Inactive Default, Archive, Unique Username & KPI Strip (`PLT`)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-PLT-007 | REQ-PLT-16 *(CR-005)* | Newly created restaurant starts as `inactive` & blocks login | Super Admin creates `cedar-courtyard` | 1) Inspect created status 2) Attempt owner login before activating | Status is `inactive`; login returns `403` (`RESTAURANT_INACTIVE`) | Auto | Pass |
| TC-PLT-008 | REQ-PLT-14 *(CR-003)* | Archive restaurant without deleting data | Active restaurant `olive-bistro` | Call `POST /api/platform/restaurants/:id/archive` | Status becomes `archived`, `archivedAt`/`archivedBy` recorded, restaurant record preserved in store | Auto | Pass |
| TC-PLT-009 | REQ-PLT-14 *(CR-003)* | Archived restaurant blocks login | `olive-bistro` is `archived` | Call `POST /api/auth/login` for `olive-bistro` | Returns `403` (`RESTAURANT_ARCHIVED`) | Auto | Pass |
| TC-PLT-010 | REQ-PLT-14 *(CR-003)* | Archived username remains permanently unique | `olive-bistro` is `archived` | Call `POST /api/platform/restaurants` reusing `username: 'olive-bistro'` | Returns `400`; duplicate username cannot be reused | Auto | Pass |
| TC-PLT-011 | REQ-PLT-15 *(CR-004)* | `Total staff` KPI removed; summary tracks statuses & pending dues | Super Admin loads dashboard | Call `GET /api/platform/restaurants` | `summary.totalStaff` is `undefined`; summary returns `total`, `active`, `inactive`, `due`, `suspended`, `archived`, `totalPendingAmount` | Auto | Pass |
| TC-PLT-012 | REQ-PLT-14 *(CR-003)* | Filter tabs: `All` hides `archived`, `Archived` shows restore option | At least one archived restaurant | Toggle status filters in **Restaurants** tab | `All` excludes archived rows; `Archived` displays them with a **Restore** action | Manual Check | Ready |
| TC-PLT-013 | REQ-PLT-05, REQ-PLT-06 | Suspend & reactivate restaurant | Active restaurant | Suspend via status modal, attempt menu/login, then reactivate | Suspended restaurant blocks login and customer menu; reactivation restores access | Auto / Manual | Pass |
| TC-PLT-014 | REQ-PLT-11 | Announcements RBAC & lifecycle | Owner + Super Admin tokens | Owner tries `POST /api/platform/announcements`; Super Admin creates, owner reads, Super Admin deletes | Owner gets `403`; Super Admin CRUD succeeds (`201` / `200`) | Auto | Pass |
| TC-PLT-015 | REQ-PLT-10 | Super Admin audited workspace access | Super Admin token | Fetch `/api/restaurants/spice-garden/overview` and `/bills`, then inspect `/api/platform/audit` | Both return `200`; audit trail records `superadmin.*` access entry | Auto | Pass |
| TC-PLT-016 | REQ-PLT-08 | Enforce SaaS plan quotas | `harbor-roast` set to `maxTables: 3` | Attempt to create an extra table exceeding quota | Returns `409` blocking over-quota table creation | Auto | Pass |

---

## 4. Custom Subscription Plans (`PLN`)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-PLN-001 | REQ-PLN-01 *(CR-007)* | Default seeded plans present | Fresh server start | `GET /api/platform/plans` | Returns seeded plans including `7-Day Free Trial`, `Starter Monthly`, `Growth Monthly`, `Pro Yearly` | Auto | Pass |
| TC-PLN-002 | REQ-PLN-02 *(CR-007)* | Create custom plan (`custom` cycle, custom days/price/limits) | Super Admin logged in | `POST /api/platform/plans` (`Custom Bistro 45`, `45` days, `$10000`, `18` tables, `12` staff, `80` dishes) | Returns `201` with exact plan properties saved | Auto | Pass |
| TC-PLN-003 | REQ-PLN-03 *(CR-007)* | Edit existing plan details & quotas | Existing plan | Click **Edit** in **Plans** tab, update price/limits, save | Updated values appear on plan card immediately | Manual Check | Ready |
| TC-PLN-004 | REQ-PLN-04 *(CR-007)* | Enable / Disable plan & surface API errors inline | Existing plan | Click **Disable** / **Enable**; test network failure | Plan dims when disabled; any API error renders inline dismissible error banner (`BUG-005` fix) | Manual Check | Ready |
| TC-PLN-005 | REQ-PLN-05 *(CR-007)* | Delete custom plan | Unused plan | Click delete trash icon on plan card | Plan removed cleanly (or inline error banner shown if deletion fails) | Manual Check | Ready |

---

## 5. Status Click → Subscription, Discounts, Due Payment & Invoices (`INV`)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-INV-001 | REQ-INV-01 *(CR-006)* | Click status badge opens Subscription & Payment modal | Super Admin on **Restaurants** tab | Click any restaurant's status pill (`inactive`, `active`, `due`, etc.) | Subscription modal opens showing plan dropdown, editable amount, discount `%`, payment mode, live total pending, and recent invoices | Manual Check | Ready |
| TC-INV-002 | REQ-INV-02 *(CR-006)* | Assign plan with discount `%` & `due` payment mode | `olive-bistro` (`inactive`), `Custom Bistro 45` (`10000`) | `POST /api/platform/restaurants/:id/subscription` with `discountPercent: 20`, `paymentMode: 'due'` | Server computes `baseAmount: 10000`, `discountAmount: 2000`, `netAmount: 8000`, `pendingAmount: 8000`, invoice `status: 'due'`, restaurant `status: 'due'` | Auto | Pass |
| TC-INV-003 | REQ-INV-02 *(CR-006)* | Due restaurant blocks owner login | `olive-bistro` has `status: 'due'` | Attempt `POST /api/auth/login` | Returns `403` (`PAYMENT_DUE`) | Auto | Pass |
| TC-INV-004 | REQ-INV-03 *(CR-006)* | Record full payment clears pending & auto-activates restaurant | Due invoice of `8000` | `POST /api/platform/invoices/:invoiceId/pay` with `{ amount: 8000 }` | `pendingAmount: 0`, invoice `status: 'paid'`, restaurant `status: 'active'`, owner login now returns `200` | Auto | Pass |
| TC-INV-005 | REQ-INV-03 *(CR-006)* | Paid plan activates newly created restaurant immediately | `cedar-courtyard` (`inactive`) | Assign trial plan with `paymentMode: 'paid'` | Returns `201`, restaurant immediately becomes `active` | Auto | Pass |
| TC-INV-006 | REQ-INV-04 *(CR-006)* | Invoices tab filters (`all`, `due`, `partial`, `paid`) | Multiple invoices exist | Switch filter buttons inside **Invoices** tab | Table displays only invoices matching selected status | Manual Check | Ready |
| TC-INV-007 | REQ-INV-04 *(CR-006)* | Print / Save PDF invoice cleanly | Open any invoice in `InvoiceModal` | Click **Print / PDF** and inspect print preview | Prints crisp white-background invoice with no dark backdrop (`BUG-004` fix) and hides buttons (`no-print`) | Manual Check | Ready |
| TC-INV-008 | REQ-INV-04 *(CR-006)* | Share invoice text / clipboard fallback | Open any invoice in `InvoiceModal` | Click **Share** | Triggers native share sheet or copies formatted invoice summary to clipboard and displays `Copied` | Manual Check | Ready |

---

## 6. Customer Support Tab (`SUP`)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-SUP-001 | REQ-SUP-01 *(CR-008)* | Reject unsafe `javascript:` URL in support settings | Super Admin token | `PATCH /api/platform/support` with `websiteUrl: 'javascript:alert(1)'` | Returns `400` rejecting non-`http:`/`https:` URL | Auto | Pass |
| TC-SUP-002 | REQ-SUP-01 *(CR-008)* | Save valid Customer Support details | Super Admin token | `PATCH /api/platform/support` with email, phone, WhatsApp, hours, valid `https://` URL | Returns `200` and persists updated contact details | Auto | Pass |
| TC-SUP-003 | REQ-SUP-02 *(CR-008)* | Restaurant owner reads support info | Authenticated owner token | `GET /api/restaurants/olive-bistro/support` | Returns `200` containing exact support details saved by Super Admin | Auto | Pass |
| TC-SUP-004 | REQ-SUP-03 *(CR-008)* | Support card visible on owner Support tab & blocked workspace screen | Logged in as owner (active or blocked) | Open **Support** tab inside restaurant workspace | Read-only support card displays email, phone, WhatsApp, website link, and copy buttons | Manual Check | Ready |

---

## 7. Super Admin Settings (`SET`)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-SET-001 | REQ-SET-08 *(CR-009)* | Update Super Admin profile name & email | Super Admin token | `PATCH /api/platform/profile` with `{ fullName: 'Main Super Admin', email: 'super@dtos.platform' }` | Returns `200`; `user.fullName` and `user.email` updated | Auto | Pass |
| TC-SET-002 | REQ-SET-09 *(CR-009)* | Forgot password generates reset token & resets password | Valid email | `POST /api/auth/request-reset` → `POST /api/auth/reset-password` → login with new password | Returns `200` at each step; login succeeds with new password | Auto | Pass |
| TC-SET-003 | REQ-SET-09 *(CR-009)* | Reject password change when current password is wrong | Authenticated Super Admin | `POST /api/platform/profile/password` with wrong `currentPassword` | Returns `401` (`Current password is incorrect.`) | Auto | Pass |
| TC-SET-004 | REQ-SET-09 *(CR-009)* | Valid password change revokes old session & issues working token | Authenticated Super Admin | `POST /api/platform/profile/password` with valid current & new password | Returns `200` with fresh Bearer token; subsequent API calls succeed with new token | Auto | Pass |
| TC-SET-005 | REQ-SET-08 *(CR-009)* | UI shows updated profile name & keeps user signed in after password change | Super Admin on **Settings** tab | Update profile name and change password in browser | Success toast displays; user remains signed in with new token | Manual Check | Ready |

---

## 8. Automated Subscription Expiry, Grace Period & Auto-Deactivation (`SUB` — Cycle 1.1)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-SUB-001 | REQ-SUB-01 | 3-day expiry reminder sent exactly once | Active restaurant expiring in 3 calendar days | Run `syncRestaurantSubscriptionState` / monitor | Returns `action: 'reminder_sent'`, creates `expiry_3_days` notification with expiry date and days remaining | Auto | Pass |
| TC-SUB-002 | REQ-SUB-01 | No duplicate reminder at 2 or 1 days remaining | Reminder already sent at 3 days | Re-run monitor at day 2 and day 1 | No duplicate `expiry_3_days` notification created | Auto | Pass |
| TC-SUB-003 | REQ-SUB-02 | Expiry activates 1-day grace period with full dashboard access | Active restaurant reaches `subscriptionEndsAt` | Run monitor; owner calls dashboard & QR ordering APIs | Grace period starts, prominent warning notification shown, owner retains full access and customers can still order | Auto | Pass |
| TC-SUB-004 | REQ-SUB-03 | After 1-day grace ends, restaurant auto-deactivates preserving data | Grace period expired without renewal | Run monitor | Status becomes `inactive`, `subscriptionDeactivatedAt` recorded, all dishes/tables/orders preserved | Auto | Pass |
| TC-SUB-005 | REQ-SUB-04 | Inactive owner login shows only Inactive Account Screen | Restaurant auto-deactivated | Attempt owner login & protected API calls | Returns `403 SUBSCRIPTION_EXPIRED_INACTIVE` with restaurant name, status, expiry date, and support info; customer orders blocked | Auto | Pass |
| TC-SUB-006 | REQ-SUB-05 | Renewal during grace period continues subscription without deactivation | Restaurant in grace period | Assign/pay renewal plan | Grace cleared, expiry extended, no deactivation occurs | Auto | Pass |
| TC-SUB-007 | REQ-SUB-05 | Renewal after auto-deactivation reactivates account & restores login | Restaurant auto-deactivated | Pay renewal invoice | Status returns to `active`, login restored (`200`), historical data intact, `renewed` notification issued | Auto | Pass |
| TC-SUB-008 | REQ-SUB-06 | Repeated monitor runs across midnight boundaries are idempotent & independent | Two restaurants (`r1` expiring, `r2` 20d out) in UTC | Run monitor repeatedly across day 3, grace, and post-grace | `r1` gets exactly 3 notifications (reminder, grace, deactivated); `r2` untouched; zero duplicates | Auto | Pass |
| TC-SUB-009 | REQ-SUB-04 | `InactiveAccountScreen` displays only permitted fields & Contact Support button | Browser login as deactivated owner | Inspect rendered screen | Shows restaurant name, status, expiry date, grace-ended explanation, and **Contact Support** button; no dashboard nav visible | Manual Check | Ready |

---

## 9. Super Admin v2 Platform Operations (`SA2` — Cycle 1.2)

| TC ID | Req ID | Test Scenario | Preconditions | Steps | Expected Result | Type | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-SA2-001 | REQ-INV-05 | Partial payments, payment ledger, refund, void & `taxId` stamping | Restaurant has `taxId: 'NTN-998877'` | Create partial invoice (`300/900`), pay balance (`600`), refund (`250`), void separate due invoice (`500`) | Ledger records 3 entries (payment, payment, refund), `taxId` stamped on invoice, voided invoice excluded from `pendingAmount` | Auto | Pass |
| TC-SA2-002 | REQ-INV-06 | Multi-currency FX rate update & normalized KPI metrics | Super Admin token | `PATCH /api/platform/fx-rates`, add `Rs 1000` due invoice, call `GET /api/platform/metrics` | Returns `baseCurrency: 'USD'`, `normalizedPending: 4` (at `0.004`), and `byCurrency` native breakdown array | Auto | Pass |
| TC-SA2-003 | REQ-SUB-06 | Timezone-aware 3-day expiry reminder & manual grace extension | `spice-garden` (`UTC`) vs `harbor-roast` (`Asia/Karachi`, UTC+5) expiring `2027-02-10T10:00Z` | Sync at `2027-02-06T21:00Z`; call `POST /api/platform/restaurants/:id/extend-grace` (`4` days) | UTC stays `unchanged` (4d away); `Asia/Karachi` sends reminder (3d away); grace extension reactivates restaurant with `subscriptionGraceEndsAt` set | Auto | Pass |
| TC-SA2-004 | REQ-PLN-06..07 | Plan feature flags, delete `409` guard, **Migrate & Delete**, and `planHistory` | Custom plan assigned to restaurant | Create plan with `features`, try `DELETE /api/platform/plans/:id`, then `POST .../migrate-and-delete` with `migrateToPlanId` | Delete blocked with `409` when linked; migrate-and-delete moves restaurant (`migratedCount: 1`), deletes old plan, records `planHistory` | Auto | Pass |
| TC-SA2-005 | REQ-AUD-01..02 | Searchable audit log & formula-injection-safe CSV export | Audit row contains `=HYPERLINK(...)` and `+SUM(1,1)` | Query `GET /api/platform/audit/search` and `GET /api/platform/audit/export` | Search returns matching rows & pagination count; CSV prefixes leading formula chars with `'` | Auto | Pass |
| TC-SA2-006 | REQ-IMP-01..02 | Impersonation `read_only` blocks mutations; `write` allows; end clears lock | Super Admin token | Start `read_only` session, call `GET overview` and `PATCH settings`, end session, start `write` session and retry `PATCH` | Read returns `200`; `read_only` mutation returns `403 IMPERSONATION_READ_ONLY`; `write` session mutation returns `200` | Auto | Pass |
| TC-SA2-007 | REQ-PLT-17 | Create restaurant with `timezone`/`country`/`taxId` & transfer ownership | Super Admin token | `POST /api/platform/restaurants` with `America/New_York`, `US`, `EIN-12-3456`; call `POST .../transfer-owner` | Metadata persisted on restaurant; ownership transfers cleanly and old owner access is removed | Auto | Pass |
| TC-SA2-008 | REQ-PLT-17 | GDPR JSON export & archived-only slug-confirmed permanent purge | Restaurant active, then archived | Try purge before archive; archive; export JSON; try wrong slug; purge with exact slug | Pre-archive purge returns `409`; export returns full JSON; wrong slug returns `400`; exact slug permanently removes restaurant (`200`) | Auto | Pass |
| TC-SA2-009 | REQ-PLT-18 | Server-side pagination & sorting on Restaurants table | At least 2 seeded restaurants | `GET /api/platform/restaurants?page=1&pageSize=5&sort=name&dir=asc` | Returns `pageSize: 5`, sorted array, `total >= 2`, and `metrics` object | Auto | Pass |
| TC-SA2-010 | REQ-PLT-18 | Bulk actions (`send_reminder`, `export_csv`, `suspend`) | Multiple restaurant IDs selected | `POST /api/platform/restaurants/bulk` | CSV includes selected slugs; reminders increment `affected`; suspend updates non-archived rows | Auto | Pass |
| TC-SA2-011 | REQ-SUP-04 | Owner submits support ticket & Super Admin replies / updates status & priority | Owner & Super Admin tokens | `POST /api/restaurants/:slug/tickets` (`201`) → `POST /api/platform/tickets/:id/messages` (`201`) | Ticket created and reply appended (`messages.length === 2`), status moves `open → in_progress` | Auto | Pass |
| TC-SA2-012 | REQ-SUP-05 | Private internal support notes per restaurant | Super Admin token | `POST /api/platform/restaurants/:id/support-notes` | Returns `201`; visible only to Super Admin in tickets drawer | Auto | Pass |
| TC-SA2-013 | REQ-ANN-01 | Targeted announcements filtered by country/plan/status/schedule | `spice-garden` (`PK`), `harbor-roast` (`AE`) | Create announcement with `targetCountries: ['PK']`, read from both slugs | Visible on `spice-garden` (`200`); excluded from `harbor-roast` (`200`) | Auto | Pass |
| TC-SA2-014 | REQ-NFR-ACC-01 | Modal `Escape` key closing & ARIA dialog attributes | Super Admin in browser | Open Create, Plan, Impersonation, Invoice, Transfer, Purge, and Grace modals and press `Escape` | Every modal closes cleanly on `Escape` and exposes `role="dialog"` / `aria-modal="true"` / close button `aria-label` | Manual Check | Ready |


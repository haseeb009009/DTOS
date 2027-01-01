# DTOS Functional Requirements

**Milestone:** 02 - Requirements Analysis
**Version:** 0.1 (first version, kept simple)
**Related:** [MVP Scope](01-mvp-scope.md), [Roles and Permissions](02-roles-and-permissions.md), [Decisions Log](03-open-questions.md)

## How to read this document

- Each requirement has an ID in the form `REQ-<MODULE>-<NUMBER>`. Test cases will reference these IDs.
- Each requirement is one testable statement. "Shall" means required.
- Priority: **Must** = needed for the MVP. **Should** = useful, can slip if time runs short.

| Module code | Module |
| --- | --- |
| PLT | Platform administration |
| AUT | Authentication and access |
| BRD | White-label branding |
| STF | Staff management |
| MNU | Menu management |
| DLS | Deals and stock |
| QRM | QR digital menu |
| ORD | Customer ordering |
| KIT | Kitchen order management |
| TBL | Table and order management |
| BIL | Billing |
| SET | Admin settings |

## 1. Platform administration (PLT)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-PLT-01 | The Super Admin shall be able to create a restaurant account with a name, contact details and an owner email. | Must |
| REQ-PLT-02 | The system shall create an isolated workspace for every new restaurant. | Must |
| REQ-PLT-03 | The Super Admin shall be able to assign an Owner/Admin to a restaurant, creating the owner account if it does not exist. | Must |
| REQ-PLT-04 | The Super Admin shall be able to edit a restaurant's basic details. | Must |
| REQ-PLT-05 | The Super Admin shall be able to suspend and reactivate a restaurant. | Must |
| REQ-PLT-06 | While a restaurant is suspended, its staff shall be unable to log in and its customer menu shall show an "unavailable" message. | Must |
| REQ-PLT-07 | The Super Admin shall be able to view a list of all restaurants with their status. | Must |

## 2. Authentication and access (AUT)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-AUT-01 | Users shall be able to log in with email and password. | Must |
| REQ-AUT-02 | Users shall be able to log out, which ends their session. | Must |
| REQ-AUT-03 | Users shall be able to reset a forgotten password through an emailed link. | Must |
| REQ-AUT-04 | On failed login, the system shall show a generic error that does not reveal whether the email or the password was wrong. | Must |
| REQ-AUT-05 | After login, each user shall land on the screen for their role. | Must |
| REQ-AUT-06 | An account linked to several restaurants shall be offered a restaurant switcher, and all data shown shall belong to the selected restaurant only. | Must |
| REQ-AUT-07 | The system shall enforce role permissions on the server and return an "access denied" response for any action the role is not allowed to perform. | Must |
| REQ-AUT-08 | A deactivated account shall be unable to log in. | Must |
| REQ-AUT-09 | A user shall not be able to read or change another restaurant's data by changing an ID or URL. | Must |

## 3. White-label branding (BRD)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-BRD-01 | The Owner/Admin shall be able to edit the restaurant profile (name, address, phone). | Must |
| REQ-BRD-02 | The Owner/Admin shall be able to upload a logo in PNG or JPG format, up to 2 MB. | Must |
| REQ-BRD-03 | The Owner/Admin shall be able to set a primary and a secondary theme color. | Must |
| REQ-BRD-04 | The logo and theme colors shall appear on the customer menu, the staff screens and printed bills. | Must |
| REQ-BRD-05 | Branding changes shall apply only to that restaurant and shall show without any new release. | Must |

## 4. Staff management (STF)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-STF-01 | The Owner/Admin shall be able to create a staff account with a name, email and one role (Waiter/Cashier or Kitchen). | Must |
| REQ-STF-02 | The system shall allow only one role per staff account. | Must |
| REQ-STF-03 | The Owner/Admin shall be able to edit a staff member's details and role. | Must |
| REQ-STF-04 | The Owner/Admin shall be able to deactivate and reactivate a staff account instead of deleting it. | Must |
| REQ-STF-05 | Staff shall see only the screens and actions allowed for their role. | Must |

## 5. Menu management (MNU)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-MNU-01 | The Owner/Admin shall be able to create, view, edit and delete menu categories. | Must |
| REQ-MNU-02 | The Owner/Admin shall be able to create, view, edit and delete dishes with a name, description, category, pre-tax price and ingredient list. | Must |
| REQ-MNU-03 | The system shall require a dish name and a pre-tax price greater than zero. | Must |
| REQ-MNU-04 | The system shall calculate the post-tax price from the restaurant's tax rate and show it next to the pre-tax price. | Must |
| REQ-MNU-05 | The Owner/Admin shall be able to tag a dish with allergens from a fixed list. | Must |
| REQ-MNU-06 | The Owner/Admin shall be able to upload one photo per dish. | Must |
| REQ-MNU-07 | The Owner/Admin shall be able to upload an optional short video per dish, up to 5 MB. | Must |
| REQ-MNU-08 | The Owner/Admin shall be able to hide and unhide a dish without deleting its data. | Must |
| REQ-MNU-09 | Price changes shall show on the live customer menu immediately. | Must |
| REQ-MNU-10 | Deleting a dish shall remove it from the menu but keep it in past orders and bills. | Must |

## 6. Deals and stock (DLS)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-DLS-01 | The Owner/Admin shall be able to create, edit and delete deals/combos with a name, included dishes and a price, separately from dishes. | Must |
| REQ-DLS-02 | The Owner/Admin shall be able to hide and unhide a deal. | Must |
| REQ-DLS-03 | A deal shall show as unavailable if any dish in it is unavailable. | Should |
| REQ-DLS-04 | The Owner/Admin shall be able to set an optional stock quantity per dish. A dish with no stock value is always available. | Must |
| REQ-DLS-05 | The system shall reduce a dish's stock by the ordered quantity when an order is placed. | Must |
| REQ-DLS-06 | The system shall mark a dish unavailable automatically when its stock reaches zero. | Must |
| REQ-DLS-07 | The Owner/Admin shall be able to update stock manually, and a dish with restored stock shall become available again unless it is hidden. | Must |

## 7. QR digital menu (QRM)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-QRM-01 | The Owner/Admin shall be able to add tables and generate one printable QR code per table. | Must |
| REQ-QRM-02 | The QR code shall open the restaurant's menu for that table in a phone browser, with no app download. | Must |
| REQ-QRM-03 | The QR code shall stay the same when a table is reset. | Must |
| REQ-QRM-04 | Each scan of a QR code shall create a new session ID in the background. | Must |
| REQ-QRM-05 | The menu shall show categories, dishes and deals with both pre-tax and post-tax prices, in the restaurant's branding. | Must |
| REQ-QRM-06 | The dish detail view shall show the photo, the video if one exists, the ingredients and the allergens. | Must |
| REQ-QRM-07 | The customer shall be able to filter the menu by allergens, hiding dishes that contain the selected allergens. | Must |
| REQ-QRM-08 | The customer shall be able to search dishes by name. | Should |
| REQ-QRM-09 | Unavailable items shall appear greyed out and shall not be addable to the cart. | Must |
| REQ-QRM-10 | Hidden dishes shall not appear on the customer menu. | Must |
| REQ-QRM-11 | An unknown or invalid QR code shall show an error message instead of a menu. | Must |

## 8. Customer ordering (ORD)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-ORD-01 | The customer shall be able to add items to a cart, change quantities and remove items. | Must |
| REQ-ORD-02 | The cart shall show the subtotal, the tax and the total. | Must |
| REQ-ORD-03 | The customer shall be able to place the order, which is sent to the kitchen with the status Pending. | Must |
| REQ-ORD-04 | Each order shall show a customer-visible label in the form "Table 4 - Order 1". | Must |
| REQ-ORD-05 | Each order shall also receive a hidden internal ID that is never shown to the customer. | Must |
| REQ-ORD-06 | When a table already has an active order, a new scanner shall be asked to join the existing order or start a separate one. | Must |
| REQ-ORD-07 | Joining shall add the customer's items to the existing order. | Must |
| REQ-ORD-08 | Starting a separate order shall create a new order under the same table (for example "Table 4 - Order 2"). | Must |
| REQ-ORD-09 | The customer shall be able to add items to an active order after placing it, as new items in the same order. | Must |
| REQ-ORD-10 | If an item is out of stock when the order is placed, the system shall flag it and block the order until the item is removed. | Must |
| REQ-ORD-11 | The customer shall see the live status of their order (Pending, Making, Completed) without refreshing the page. | Must |
| REQ-ORD-12 | The customer shall be able to request the bill, and the Waiter/Cashier shall be notified. | Must |
| REQ-ORD-13 | The customer shall not be able to add items to an order that is already paid and closed. | Must |
| REQ-ORD-14 | Cancelling an order or removing an item after placement shall be possible only for roles the Owner/Admin has allowed in the settings. | Must |

## 9. Kitchen order management (KIT)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-KIT-01 | Kitchen staff shall see active orders with the table number, order label, items, quantities and time placed, oldest first. | Must |
| REQ-KIT-02 | New orders shall appear on the kitchen screen without a manual refresh. | Must |
| REQ-KIT-03 | Kitchen staff shall be able to move an order from Pending to Making to Completed, in that order only. | Must |
| REQ-KIT-04 | A status change shall be visible to the customer and the Waiter/Cashier immediately. | Must |
| REQ-KIT-05 | Items added to an existing order shall be highlighted as new on the kitchen screen. | Should |
| REQ-KIT-06 | When items are added to a Completed order that is not yet paid, the order shall return to Pending until the new items are prepared. | Must |

## 10. Table and order management (TBL)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-TBL-01 | The system shall show each table's status as Free or Occupied. | Must |
| REQ-TBL-02 | The Waiter/Cashier shall be able to mark a table as cleaned, which sets it to Free. | Must |
| REQ-TBL-03 | The system shall not allow a table to be marked cleaned while it has orders that are not marked as paid. | Must |
| REQ-TBL-04 | After a table is marked cleaned, the next order at that table shall start at "Order 1" with a new internal ID. | Must |
| REQ-TBL-05 | All past orders shall stay in the order history with their internal IDs and shall not be deleted automatically. | Must |
| REQ-TBL-06 | The Owner/Admin shall be able to view the order history. | Must |

## 11. Billing (BIL)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-BIL-01 | The Waiter/Cashier shall be able to see all orders of a table with their totals. | Must |
| REQ-BIL-02 | The system shall print a bill per order or one combined bill per table. | Must |
| REQ-BIL-03 | The default bill type shall follow the customer's choice at ordering: joined orders combined, separate orders separate. | Must |
| REQ-BIL-04 | The employee shall be able to override the default and combine or separate bills at print time. | Must |
| REQ-BIL-05 | A bill shall show the restaurant name and logo, table, order labels, items with quantity and price, subtotal, discount, tax, total, date and time. | Must |
| REQ-BIL-06 | Authorized staff shall be able to apply a discount as a fixed amount or a percentage. | Must |
| REQ-BIL-07 | A discount shall reduce the pre-tax subtotal, tax shall be recalculated on the discounted amount, and the discount shall appear on the bill. | Must |
| REQ-BIL-08 | The system shall not accept a discount larger than the subtotal. | Must |
| REQ-BIL-09 | Staff shall be able to mark a bill as paid and record the payment method (cash or card). | Must |
| REQ-BIL-10 | The system shall not process online payments. Payment is collected offline. | Must |

## 12. Admin settings (SET)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-SET-01 | The Owner/Admin shall be able to set the restaurant's tax rate as a percentage. | Must |
| REQ-SET-02 | The Owner/Admin shall be able to choose which roles can cancel orders. | Must |
| REQ-SET-03 | The Owner/Admin shall be able to choose which roles can remove items after an order is placed. | Must |
| REQ-SET-04 | The Owner/Admin shall be able to choose which roles can apply discounts. | Must |
| REQ-SET-05 | The Owner/Admin shall be able to grant and revoke the Super Admin's access to the restaurant's operational data. | Must |
| REQ-SET-06 | The system shall log every grant, revoke and Super Admin access with date and time. | Must |
| REQ-SET-07 | A tax rate change shall apply to new orders only, not to past bills. | Must |

## 13. Summary

| Module | Requirements |
| --- | --- |
| PLT | 7 |
| AUT | 9 |
| BRD | 5 |
| STF | 5 |
| MNU | 10 |
| DLS | 7 |
| QRM | 11 |
| ORD | 14 |
| KIT | 6 |
| TBL | 6 |
| BIL | 10 |
| SET | 7 |
| **Total** | **97** |

## 14. Next documents

- `05-non-functional-requirements.md`: security, tenant isolation, performance, browser and device support.
- `06-user-stories.md`: user stories with Given/When/Then acceptance criteria.
- `07-traceability-matrix.md`: requirement to story to test case.

## 15. v1.0 Multi-Level SaaS & Separated-Role Additions

| ID | Requirement | Role |
| --- | --- | --- |
| REQ-PLT-08 | Super Admin assigns a SaaS plan (`starter`, `growth`, `enterprise`) per restaurant with server-enforced quotas (`maxTables`, `maxStaff`, `maxDishes`). | Super Admin |
| REQ-PLT-09 | Super Admin sets a required initial owner password (with generate/show/hide) during restaurant creation; owner can sign in via username or email. | Super Admin |
| REQ-PLT-10 | Super Admin has full access to enter and manage any restaurant workspace directly; every tenant action is recorded in the audit log. | Super Admin |
| REQ-PLT-11 | Super Admin publishes and removes platform-wide announcements visible inside restaurant workspaces. | Super Admin |
| REQ-STF-06 | Staff roles are separated into `cashier`, `waiter`, and `kitchen`, each with a dedicated workspace screen and strict server-side route checks. | Owner / Admin |
| REQ-STF-07 | Owner/Admin can delete unused dining tables (blocked when active/unpaid orders exist); deleted table QR tokens become inactive while preserving history. | Owner / Admin |
| REQ-KDS-04 | Dishes support prep station routing (`kitchen`, `grill`, `bar`, `dessert`); the Kitchen Display filters active tickets by station. | Kitchen / Owner |
| REQ-KDS-05 | Kitchen Display displays live elapsed prep time per ticket and highlights delayed orders. | Kitchen |
| REQ-BIL-11 | Restaurants can configure a service charge percentage calculated via exact integer minor-unit arithmetic after discount and before or alongside tax. | Owner / Cashier |
| REQ-BIL-12 | Owner sets a maximum discount percentage (`cashierMaxDiscountPercent`) enforced server-side when cashiers apply discounts. | Owner / Cashier |
| REQ-BIL-13 | Unpaid bills can be voided by the Owner (or Cashier when enabled) with a recorded reason and audit entry. | Owner / Cashier |
| REQ-BIL-14 | Cashier view includes a Daily Cash Drawer / Z-Report summary (cash, card, discounts, tax, service charge, voids, total collected). | Cashier / Owner |
| REQ-RPT-01 | Owner and Super Admin can view sales, tax, service charge, discount, payment split, and top-selling dish reports. | Owner / Super Admin |
| REQ-RPT-02 | Sales reports support CSV export directly from the browser. | Owner / Super Admin |
| REQ-RPT-03 | Restaurants store business hours displayed in Settings and tenant profile. | Owner / Super Admin |

## 16. Cycles 1–1.2 Super Admin v2 & Subscription Lifecycle Additions

| ID | Requirement | Role |
| --- | --- | --- |
| REQ-PLT-12 | Searchable world currency combobox (`~160` ISO 4217 currencies) with prefix-first matching and ambiguous-symbol disambiguation. | Super Admin |
| REQ-PLT-13 | Mandatory fields across Super Admin forms display a red `*` indicator. | Super Admin |
| REQ-PLT-14 | Restaurants can be archived instead of deleted; archived data is preserved and usernames/slugs remain permanently unique. | Super Admin |
| REQ-PLT-15 | Super Admin KPI strip replaces `Total staff` with restaurant status counts and normalized financial metrics. | Super Admin |
| REQ-PLT-16 | Newly created restaurants default to `inactive` and block login/public ordering until a plan is activated. | Super Admin |
| REQ-PLT-17 | Restaurants store IANA `timezone`, ISO `country`, and optional `taxId`; Super Admin can transfer ownership, export archived GDPR JSON, and permanently purge archived restaurants with exact slug confirmation. | Super Admin |
| REQ-PLT-18 | Restaurants table supports server-side pagination/sorting/filtering and bulk actions (`suspend`, `send_reminder`, `export_csv`). | Super Admin |
| REQ-PLN-01..05 | Custom subscription plan CRUD (`trial` 7 days, `monthly`, `yearly`, `custom` days/price/currency/quotas) with enable/disable and error reporting. | Super Admin |
| REQ-PLN-06..07 | Plans define feature flags (`qrOrdering`, `kitchenDisplay`, `reports`, `multiBranch`, `customBranding`), track subscriber counts, guard deletion (`409`) when linked, provide **Migrate & Delete**, and record per-restaurant `planHistory`. | Super Admin |
| REQ-INV-01..04 | Clicking a restaurant status opens plan assignment with `%` discount, `due`/`partial`/`paid` modes, live pending balance, and printable/PDF/shareable invoices. | Super Admin |
| REQ-INV-05..06 | Invoices support partial installment payments, full payment ledgers, refunds, voids with required reasons, `taxId` stamping, editable FX rates, and normalized multi-currency KPIs (`MRR`, `ARR`, `pending`, `overdueAging`, `byCurrency`). | Super Admin |
| REQ-SUB-01..06 | Automated daily/scheduled subscription monitor sends timezone-aware 3-day reminders (once per cycle), starts a 1-day grace period with full dashboard access, auto-deactivates after grace ends, shows dedicated `InactiveAccountScreen` with Contact Support, supports manual grace extension, and reactivates on renewal. | System / Owner / Super Admin |
| REQ-SUP-01..05 | Customer Support directory (`http:`/`https:` validated) + inbound owner→Super Admin ticketing queue (priority, status, SLA age, replies) and private internal notes per restaurant. | Super Admin / Owner |
| REQ-AUD-01..02 | Server-side searchable/filterable/paginated Audit Log with expandable JSON `details` and formula-injection-safe CSV export. | Super Admin |
| REQ-IMP-01..02 | Audited support impersonation sessions requiring ticket ref, reason, duration (`15`/`30`/`60`m), and access mode (`read_only` blocking mutations with `403` vs `write`), shown via workspace banner with clean Exit. | Super Admin |
| REQ-ANN-01 | Platform announcements support targeting by plan, status, country, `startsAt`, and `expiresAt`, filtered server-side per restaurant. | Super Admin |
| REQ-SET-08..09 | Super Admin Settings page supports updating profile name/email, password rotation (issuing a fresh session token), and forgot/reset password flow. | Super Admin |
| REQ-NFR-ACC-01 | All Super Admin modals close on `Escape` and expose `role="dialog"`, `aria-modal="true"`, and accessible labels on icon controls. | All Users |
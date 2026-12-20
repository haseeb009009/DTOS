# DTOS MVP Scope

**Milestone:** 02 - Requirements Analysis
**Version:** 0.2
**Sources:** [Project Charter](../01-idea/project-charter.md), [README](../../README.md), [RMS Phase 1 Spec](reference/RMS-Phase1-Spec.pdf)

## 1. Purpose

This document fixes what is inside the MVP and what is not. Every later requirement, user story and test case should trace back to this page.

## 2. Product in one paragraph

DTOS is a white-label, multi-tenant platform. An IT service provider (the Platform Super Admin) onboards many restaurants. Each restaurant gets an isolated, branded workspace where diners order from a QR menu, the kitchen sees live orders, staff handle tables and bills, and the owner controls menu, deals, stock and staff.

## 3. In scope

| ID | Module | MVP capability |
| --- | --- | --- |
| M1 | Platform administration | Super Admin creates, edits, suspends and reactivates restaurant accounts; assigns an owner/admin to each; each restaurant gets an isolated workspace |
| M2 | Authentication and access | Login and logout for Super Admin, Owner/Admin and staff; role-based access control; password reset; restaurant switcher for owners of several restaurants |
| M3 | White-label branding | Per-restaurant logo upload and theme colors applied to the customer menu and staff screens |
| M4 | Staff management | Owner/Admin creates, edits and deactivates staff accounts and assigns a role (Waiter/Cashier or Kitchen) |
| M5 | Menu management | Owner/Admin full CRUD on dishes; photo and short video (max 5 MB); pre-tax and post-tax price; allergen tags; hide/unhide without deleting; price changes reflect immediately |
| M6 | Deals and stock | Deals/combos managed separately from dishes; stock level per dish; dish auto-marked unavailable at zero stock |
| M7 | QR digital menu | One static QR code per table, per restaurant, with a new session ID per scan; menu opens in the phone browser with no app; dish detail with video, photo, ingredients; allergy filter |
| M8 | Customer ordering | Cart and order placement from the phone; join an existing table order or start a separate one; add items to an active order; live status (Pending, Making, Completed); request bill |
| M9 | Kitchen order management | Live incoming orders with table number; kitchen updates status Pending, Making, Completed |
| M10 | Table and order management | Customer-visible label (e.g. Table 4 - Order 1) plus hidden internal order ID; waiter marks table cleaned to reset it; full order history kept |
| M11 | Billing | Printable bill per order or combined per table; employee Combine/Separate override at print time; simple discount (fixed amount or percentage) at billing; payment collected offline and marked as paid |
| M12 | Admin settings | Owner/Admin controls who can cancel orders, remove items and apply discounts; sets the tax rate; grants or revokes Super Admin access to restaurant data |

## 4. Out of scope

| Item | Reason / target |
| --- | --- |
| Online payment gateways | Offline payment only in the MVP; future consideration |
| Delivery management | Not in initial scope |
| Native mobile apps | Web only; the QR code opens in the browser |
| Employee check-in/out and leave management | Phase 2 |
| Expense tracking, accounting, tax reporting | Phase 2 |
| Seat booking | Phase 3 |
| Analytics dashboards and graphs | Phase 3 |
| AI seasonal dish suggestions and stock-out recommendations | Phase 3 / future |
| Live sync with Facebook, Instagram, Google Business | Phase 3 |
| Voucher codes and card-linked discounts | Later phase; the MVP has simple discounts only |
| Staff members holding two roles | Later; one role per staff in the MVP |
| Automatic order history deletion | Later; history is kept indefinitely |
| Custom domain per restaurant | Later; the MVP uses a platform URL with a restaurant identifier |

## 5. Definition of "MVP done"

A Super Admin can onboard two restaurants. Each owner can set branding, create staff and publish a menu. A diner can scan a table QR code, order, add items and watch the status. The kitchen and waiter complete the flow. Restaurant A can never see Restaurant B's data.

## 6. Related documents

- [Roles and Permissions](02-roles-and-permissions.md)
- [Open Questions](03-open-questions.md)
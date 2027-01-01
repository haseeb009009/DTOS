# DTOS MVP & Multi-Level SaaS Scope

**Milestone:** 02 - Requirements Analysis (Updated v1.0)
**Version:** 1.0
**Sources:** [Project Charter](../01-idea/project-charter.md), [README](../../README.md), [RMS Phase 1 Spec](reference/RMS-Phase1-Spec.pdf)

## 1. Purpose

This document defines the complete multi-level SaaS scope for **DTOS (DineTree OS)** across Platform Super Admin, Restaurant Owner/Admin, separated staff roles (**Cashier**, **Waiter**, **Kitchen**), and QR Customers.

## 2. Product in one paragraph

DTOS is a white-label, multi-tenant SaaS restaurant management platform. The Platform Super Admin onboards and manages restaurants with subscription plans, limits, announcements, and full audited workspace access. Each restaurant runs inside an isolated, branded workspace with separate Cashier, Waiter, and Kitchen workflows, QR ordering, exact tax and service-charge billing, Z-reports, sales analytics, and CSV export.

## 3. In scope (v1.0 Modules)

| ID | Module | Capability |
| --- | --- | --- |
| M1 | Platform administration | Super Admin creates, edits, suspends, and reactivates restaurants; sets permanent username and required initial owner password; assigns **subscription plans** (`starter`, `growth`, `enterprise`) with enforced table/staff/dish quotas; publishes **platform announcements**; has **full audited workspace access** ("Manage workspace"). |
| M2 | Authentication and access | Login via **email or restaurant username** + password; Google Sign-In for Cloud Firestore sync; password reset; role-based dashboards; multi-branch workspace switcher for owners. |
| M3 | White-label branding | Per-restaurant **device-storage logo upload** (PNG/JPEG/WebP, max 2 MB), monogram, brand colors, currency, address, contact details, and business hours. |
| M4 | Staff management | Owner/Admin creates, edits, and deactivates staff accounts with **separated single roles**: **Cashier**, **Waiter**, or **Kitchen Staff** (enforced against plan `maxStaff` limit). |
| M5 | Menu management | Categories, dishes, pre-tax and post-tax pricing, photo/video media, allergens, hide/unhide, soft delete, and **prep station routing** (`Kitchen`, `Grill`, `Bar`, `Dessert`) (enforced against plan `maxDishes` limit). |
| M6 | Deals and stock | Combos/deals managed separately from dishes; per-dish stock tracking with low-stock threshold and automatic unavailable at zero stock. |
| M7 | QR digital menu | One static QR code per table with unique session per scan; allergen filter; dish details and media; no login required. |
| M8 | Customer ordering | Cart, join or separate table orders, add items later, live status tracking (`Pending`, `Making`, `Completed`), bill request, tax + service charge transparency. |
| M9 | Kitchen display (KDS) | Live incoming ticket queue sorted oldest-first; **station filter tabs**; **elapsed prep timer** with delay alert; forward-only status updates (`Pending → Making → Completed`). |
| M10 | Waiter floor & table management | Dedicated floor screen for table statuses (`Available`, `Occupied`, `Cleaning`), opening orders, adding rounds, bill-request alerts, owner-gated order cancel/item removal, and marking cleaned after settlement. Add/delete tables enforced against plan `maxTables` limit. |
| M11 | Cashier billing & Z-report | Dedicated billing screen for single/combined bills, fixed or % discounts (enforced against **max cashier discount %**), exact **service charge + tax** arithmetic, offline payments (cash/card + reference), **void unpaid bill** (owner-gated), printable receipts, and **daily cash-drawer Z-report**. |
| M12 | Admin settings & controls | Configure tax rate, service charge %, business hours, branding, separated Waiter & Cashier permission toggles, max cashier discount %, and audit history. |
| M13 | Sales & tax reports | Owner/Super Admin revenue dashboard showing pre-tax sales, discounts, tax, service charge, net revenue, cash vs. card breakdown, top-selling dishes, and **CSV export**. |
| M14 | Platform announcements & audit | Global platform announcements delivered to restaurant owners; immutable audit log covering onboarding, Super Admin support actions, payments, voids, and table deletions. |

## 4. Out of scope (future phases)

| Item | Reason / target |
| --- | --- |
| Online payment gateways (Stripe/etc.) | Offline cash/card recording in v1.0 |
| Delivery fleet & rider tracking | Future phase |
| Native iOS / Android apps | Web-first / responsive browser QR menu |
| Staff payroll & leave management | Future phase |
| Custom apex domains per tenant | Uses platform URL + permanent tenant username |

## 5. Related documents

- [Roles and Permissions](02-roles-and-permissions.md)
- [Functional Requirements](04-functional-requirements.md)
- [Architecture Overview](../03-design/01-architecture-overview.md)
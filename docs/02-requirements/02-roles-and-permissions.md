# DTOS Roles and Permissions

**Milestone:** 02 - Requirements Analysis (Updated v1.0)
**Version:** 1.0

## 1. Role Hierarchy

| Role | Level | Description |
| --- | --- | --- |
| **Platform Super Admin** (`super_admin`) | Platform | SaaS owner with **full access** across the platform and every restaurant workspace (support/impersonation mode), subscription plans, quotas, announcements, and global audit logs. All tenant actions are audit-logged. |
| **Restaurant Owner / Admin** (`owner_admin`) | Tenant | Controls their own restaurant workspace(s) within assigned SaaS plan limits (`maxTables`, `maxStaff`, `maxDishes`). Can also operate Waiter, Cashier, and Kitchen screens. |
| **Cashier** (`cashier`) | Staff | Handles bills, combined/single bill generation, discounts (within owner max % limit), voiding unpaid bills (if allowed), recording offline payments, printing receipts, and viewing daily Z-reports. |
| **Waiter** (`waiter`) | Staff | Handles dining floor tables, opening orders, adding items to active orders, tracking bill requests, cancelling/removing items (if allowed by owner), and marking cleaned tables. |
| **Kitchen Staff** (`kitchen`) | Staff | Views live incoming tickets (filterable by prep station), elapsed prep timers, special instructions, and moves status forward (`Pending → Making → Completed`). |
| **Customer** (`guest`) | Guest | Scans a static table QR code with no login to browse, filter allergens, order, add items, track status, and request the bill. |

## 2. Full Permissions Matrix

Legend: `✓` = Allowed, `✗` = Denied, `Own` = Own restaurant only, `Setting` = Controlled by Owner Settings, `Plan` = Enforced against SaaS plan quota.

| Capability | Super Admin | Owner/Admin | Cashier | Waiter | Kitchen | Customer |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Create / edit / suspend restaurants | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Assign SaaS plan & quotas (`maxTables`, `maxStaff`, `maxDishes`) | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Publish / delete platform announcements | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| View platform-wide audit log | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Enter / manage any restaurant workspace (audited) | ✓ | Own | ✗ | ✗ | ✗ | ✗ |
| Sync restaurants to Cloud Firestore | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Switch between owned restaurants | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| Change permanent restaurant username (`slug`) | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Edit branding, device logo, tax %, service charge %, business hours | ✓ | Own | ✗ | ✗ | ✗ | ✗ |
| Configure Waiter & Cashier permissions / max discount % | ✓ | Own | ✗ | ✗ | ✗ | ✗ |
| Create / deactivate staff (Cashier, Waiter, Kitchen) | ✓ (Plan) | Own (Plan) | ✗ | ✗ | ✗ | ✗ |
| Manage categories, dishes, stations, stock, deals | ✓ (Plan) | Own (Plan) | ✗ | ✗ | ✗ | ✗ |
| Create / delete tables & view QR codes | ✓ (Plan) | Own (Plan) | ✗ | ✗ | ✗ | ✗ |
| View tables & status | ✓ | Own | Own (read) | Own | ✗ | ✗ |
| Open table orders & add items | ✓ | Own | ✗ | Own | ✗ | ✓ (own table) |
| Cancel order / remove item | ✓ | Own | ✗ | Setting | ✗ | ✗ |
| Mark table cleaned (only after settled) | ✓ | Own | ✗ | Own | ✗ | ✗ |
| View kitchen board & filter by station | ✓ | Own | ✗ | ✗ | Own | ✗ |
| Update order status (`Pending → Making → Completed`) | ✓ | Own | ✗ | ✗ | Own | ✗ |
| Generate / print single or combined bills | ✓ | Own | Own / Setting | ✗ | ✗ | ✗ |
| Apply discount at billing (capped by max %) | ✓ | Own | Setting | ✗ | ✗ | ✗ |
| Record offline payment (cash / card) | ✓ | Own | Own | ✗ | ✗ | ✗ |
| Void unpaid bill | ✓ | Own | Setting | ✗ | ✗ | ✗ |
| View daily Cashier Z-report | ✓ | Own | Own | ✗ | ✗ | ✗ |
| View Owner sales & tax reports + export CSV | ✓ | Own | ✗ | ✗ | ✗ | ✗ |
| View order history with internal IDs | ✓ | Own | ✗ | ✗ | ✗ | ✗ |
| Request bill | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |

## 3. Core Access Rules

1. **Full Super Admin Access with Accountability:** Platform Super Admin can open and manage any restaurant workspace directly without waiting for an owner grant. Every Super Admin operational action inside a tenant workspace is recorded in that restaurant's audit log.
2. **Strict Tenant Isolation for Owners & Staff:** Owners and staff of Restaurant A can never read, list, or mutate any record belonging to Restaurant B, enforced on the backend API and Firestore Security Rules.
3. **Separated Staff Duties:** Cashier, Waiter, and Kitchen are strictly separated roles. Kitchen never sees prices, billing, or internal IDs. Waiter cannot take payments or apply discounts. Cashier cannot modify menus, staff, or kitchen tickets.
4. **Plan Quotas Enforced Server-Side:** Owners cannot exceed `maxTables`, `maxStaff`, or `maxDishes` for their assigned SaaS plan.
5. **Immutable Username & Audit Log:** Restaurant username (`slug`) cannot be changed after creation. Audit entries cannot be edited or deleted.
# DTOS Database Design

**Milestone:** 03 - System Design
**Version:** 0.1 (proposed, for review)
**Related:** [Architecture Overview](01-architecture-overview.md), [Tenant Isolation](03-tenant-isolation.md), [Functional Requirements](../02-requirements/04-functional-requirements.md)

## 1. Design rules

1. **Every business table has `restaurant_id`.** This is how one restaurant's rows are kept apart from another's (see [Tenant Isolation](03-tenant-isolation.md)). The only shared table is `allergens`, a fixed platform-wide list.
2. **IDs are UUIDs** so they cannot be guessed in order.
3. **Money columns are `numeric(12,2)`**, never floating point. Rounding rule: half-up to 2 decimals, applied once per calculation.
4. **Nothing important is physically deleted.** Dishes, deals and staff use flags (`is_deleted`, `is_active`). Orders are never deleted.
5. **Order lines keep a snapshot** of the dish name and price at order time, so later menu changes never alter past orders.
6. Every table has `created_at`. Editable tables also have `updated_at`.

## 2. Entity relationship diagram

```mermaid
erDiagram
    RESTAURANTS ||--o{ RESTAURANT_MEMBERS : has
    USERS ||--o{ RESTAURANT_MEMBERS : belongs
    RESTAURANTS ||--|| RESTAURANT_SETTINGS : configures
    RESTAURANTS ||--o{ SUPER_ADMIN_GRANTS : allows
    RESTAURANTS ||--o{ CATEGORIES : has
    CATEGORIES ||--o{ DISHES : groups
    DISHES ||--o{ DISH_ALLERGENS : tagged
    ALLERGENS ||--o{ DISH_ALLERGENS : used
    RESTAURANTS ||--o{ DEALS : offers
    DEALS ||--o{ DEAL_ITEMS : includes
    DISHES ||--o{ DEAL_ITEMS : part_of
    RESTAURANTS ||--o{ DINING_TABLES : has
    DINING_TABLES ||--o{ TABLE_SITTINGS : hosts
    DINING_TABLES ||--o{ CUSTOMER_SESSIONS : scanned
    TABLE_SITTINGS ||--o{ ORDERS : contains
    ORDERS ||--o{ ORDER_ITEMS : lists
    ORDERS ||--o{ ORDER_PARTICIPANTS : shared_by
    CUSTOMER_SESSIONS ||--o{ ORDER_PARTICIPANTS : joins
    TABLE_SITTINGS ||--o{ BILLS : settled_by
    BILLS ||--o{ BILL_ORDERS : covers
    ORDERS ||--o{ BILL_ORDERS : billed_in
    RESTAURANTS ||--o{ AUDIT_LOGS : records

    RESTAURANTS {
        uuid id PK
        text name
        text slug UK
        text status
        numeric tax_rate_percent
    }
    USERS {
        uuid id PK
        text email UK
        boolean is_super_admin
    }
    RESTAURANT_MEMBERS {
        uuid id PK
        uuid restaurant_id FK
        uuid user_id FK
        text role
    }
    DISHES {
        uuid id PK
        uuid restaurant_id FK
        uuid category_id FK
        numeric price_pretax
        int stock_quantity
        boolean is_hidden
    }
    DINING_TABLES {
        uuid id PK
        uuid restaurant_id FK
        int table_number
        text qr_token UK
    }
    TABLE_SITTINGS {
        uuid id PK
        uuid restaurant_id FK
        uuid table_id FK
        timestamp cleaned_at
    }
    ORDERS {
        uuid id PK
        uuid restaurant_id FK
        uuid sitting_id FK
        bigint internal_no
        int order_number
        text status
        text payment_status
    }
    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        text item_name
        numeric unit_price_pretax
        int quantity
    }
    BILLS {
        uuid id PK
        uuid sitting_id FK
        numeric total
        text status
    }
```

## 3. Tables

### 3.1 Platform and access

**`restaurants`** (REQ-PLT-*, REQ-BRD-*, REQ-SET-01)

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid PK | |
| name | text | required |
| slug | text | unique, used in the address |
| contact_email, contact_phone, address | text | |
| status | text | `active` or `suspended` |
| logo_url | text | file in this restaurant's storage folder |
| primary_color, secondary_color | text | hex codes |
| tax_rate_percent | numeric(5,2) | 0 or more |
| created_at, updated_at | timestamp | |

**`users`** (REQ-AUT-*)

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid PK | same ID as the login account |
| email | text | unique |
| full_name | text | |
| is_super_admin | boolean | true only for platform staff |
| is_active | boolean | false blocks login (REQ-AUT-08) |
| created_at | timestamp | |

Passwords are held by the login service as secure hashes, not in this table (REQ-NFR-SEC-01).

**`restaurant_members`** links a user to a restaurant with one role (REQ-AUT-06, REQ-STF-02)

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid PK | |
| restaurant_id | uuid FK | |
| user_id | uuid FK | |
| role | text | `owner_admin`, `waiter_cashier` or `kitchen` |
| is_active | boolean | deactivate instead of delete (REQ-STF-04) |
| created_at | timestamp | |
| | unique | (`restaurant_id`, `user_id`): one role per person per restaurant |

**`restaurant_settings`** (REQ-SET-02 to REQ-SET-04). One row per restaurant.

| Column | Type | Notes |
| --- | --- | --- |
| restaurant_id | uuid PK, FK | |
| waiter_can_cancel_order | boolean | default false |
| waiter_can_remove_item | boolean | default false |
| waiter_can_apply_discount | boolean | default false |

The Owner/Admin always has these permissions. Kitchen never does, per the permissions matrix.

**`super_admin_grants`** (REQ-SET-05, REQ-SET-06)

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid PK | |
| restaurant_id | uuid FK | |
| granted_by | uuid FK users | the Owner/Admin |
| granted_at | timestamp | |
| revoked_at | timestamp | null means access is currently granted |
| revoked_by | uuid FK users | |

### 3.2 Menu, deals and stock

**`categories`**: id, restaurant_id, name, sort_order. (REQ-MNU-01)

**`dishes`** (REQ-MNU-*, REQ-DLS-04 to 07)

| Column | Type | Notes |
| --- | --- | --- |
| id, restaurant_id | uuid | |
| category_id | uuid FK | |
| name | text | required |
| description, ingredients | text | |
| price_pretax | numeric(12,2) | must be greater than 0 |
| photo_url, video_url | text | video max 5 MB |
| stock_quantity | integer | null means stock is not tracked and the dish is always available |
| is_hidden | boolean | REQ-MNU-08 |
| is_deleted | boolean | soft delete (REQ-MNU-10) |
| created_at, updated_at | timestamp | |

A dish is **available** when it is not hidden, not deleted, and (`stock_quantity` is null or greater than 0). The post-tax price is **calculated** from `price_pretax` and the restaurant's tax rate, not stored (REQ-MNU-04).

**`allergens`**: id, name. Fixed platform-wide list (for example Nuts, Dairy, Gluten). Shared by all restaurants and read-only for them.

**`dish_allergens`**: restaurant_id, dish_id, allergen_id. Primary key (`dish_id`, `allergen_id`). (REQ-MNU-05, REQ-QRM-07)

**`deals`**: id, restaurant_id, name, description, price_pretax, is_hidden, is_deleted. (REQ-DLS-01, 02)

**`deal_items`**: id, restaurant_id, deal_id, dish_id, quantity. A deal is shown as unavailable if any included dish is unavailable (REQ-DLS-03).

### 3.3 Tables, sessions and orders

**`dining_tables`** (REQ-QRM-01, REQ-QRM-03)

| Column | Type | Notes |
| --- | --- | --- |
| id, restaurant_id | uuid | |
| table_number | integer | unique per restaurant |
| qr_token | text | unique, random, never changes |
| is_active | boolean | |

**`table_sittings`** is one "visit" at a table, from first order until the waiter marks it cleaned (REQ-TBL-02, REQ-TBL-04)

| Column | Type | Notes |
| --- | --- | --- |
| id, restaurant_id | uuid | |
| table_id | uuid FK | |
| opened_at | timestamp | when the first order is placed |
| cleaned_at | timestamp | null while the table is occupied |
| cleaned_by | uuid FK users | |

A table is **Occupied** when it has a sitting with `cleaned_at` empty, and **Free** otherwise. This sitting is what makes the order label restart at "Order 1" after cleaning.

**`customer_sessions`** (REQ-QRM-04)

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid PK | the session ID created on every scan |
| restaurant_id, table_id | uuid | |
| created_at | timestamp | |

**`orders`** (REQ-ORD-*, REQ-KIT-*, REQ-TBL-*)

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid PK | |
| restaurant_id | uuid | |
| internal_no | bigint | hidden, unique per restaurant, never shown to customers (REQ-ORD-05). Shown to the Owner as for example "ID 0002". |
| table_id, sitting_id | uuid FK | |
| order_number | integer | 1, 2, 3... within the sitting. Label = "Table {n} - Order {order_number}" (REQ-ORD-04) |
| status | text | `pending`, `making`, `completed`, `cancelled` |
| payment_status | text | `unpaid` or `paid` |
| tax_rate_percent | numeric(5,2) | copy of the rate at order time (REQ-SET-07) |
| bill_requested_at | timestamp | REQ-ORD-12 |
| cancelled_at, cancelled_by | | REQ-ORD-14 |
| created_at, updated_at | timestamp | |

**`order_participants`**: order_id, session_id, restaurant_id. Lets every guest who joined an order see it, and no one else (REQ-ORD-07, REQ-NFR-SEC-08).

**`order_items`**

| Column | Type | Notes |
| --- | --- | --- |
| id, restaurant_id, order_id | uuid | |
| dish_id, deal_id | uuid FK | one of the two is set |
| item_name | text | snapshot of the name |
| unit_price_pretax | numeric(12,2) | snapshot of the price |
| quantity | integer | at least 1 |
| is_new | boolean | highlights additions on the kitchen screen until the order moves to Making (REQ-KIT-05) |
| removed_at, removed_by | | item removal after placement (REQ-ORD-14) |
| created_at | timestamp | |

### 3.4 Billing

**`bills`** (REQ-BIL-*)

| Column | Type | Notes |
| --- | --- | --- |
| id, restaurant_id | uuid | |
| sitting_id | uuid FK | |
| bill_type | text | `single` or `combined` |
| subtotal_pretax | numeric(12,2) | before discount |
| discount_type | text | `fixed`, `percent` or none |
| discount_value | numeric(12,2) | the entered number |
| discount_amount | numeric(12,2) | calculated amount, never above the subtotal (REQ-BIL-08) |
| tax_rate_percent | numeric(5,2) | copy |
| tax_amount | numeric(12,2) | on the discounted subtotal (REQ-BIL-07) |
| total | numeric(12,2) | |
| status | text | `unpaid` or `paid` |
| payment_method | text | `cash` or `card` |
| paid_at, paid_by | | |
| created_by, printed_at | | |

**`bill_orders`**: bill_id, order_id, restaurant_id. One bill can cover one order or many (combine and separate override, REQ-BIL-04).

### 3.5 Audit

**`audit_logs`** (REQ-NFR-AUD-*)

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid PK | |
| restaurant_id | uuid | null for platform-level events |
| user_id | uuid | null for customers or failed logins |
| action | text | for example `order.cancelled`, `discount.applied`, `superadmin.access` |
| entity_type, entity_id | | what was touched |
| details | json | never contains passwords (REQ-NFR-AUD-04) |
| created_at | timestamp | |

## 4. Rules the database must enforce

| Rule | How | Requirement |
| --- | --- | --- |
| Price must be above 0 | Check constraint on `dishes.price_pretax` | REQ-MNU-03 |
| Quantity at least 1 | Check constraint on `order_items.quantity` | REQ-ORD-01 |
| One role per person per restaurant | Unique (`restaurant_id`, `user_id`) | REQ-STF-02 |
| Table numbers unique per restaurant | Unique (`restaurant_id`, `table_number`) | REQ-QRM-01 |
| QR token unique and unchangeable | Unique `qr_token`, never updated | REQ-QRM-03 |
| Internal order number unique per restaurant | Unique (`restaurant_id`, `internal_no`) | REQ-ORD-05 |
| Order label unique per sitting | Unique (`sitting_id`, `order_number`) | REQ-ORD-04, REQ-ORD-08 |
| Discount not above subtotal | Check in server logic and in the database | REQ-BIL-08 |
| Table cannot be cleaned with unpaid orders | Checked in server logic before setting `cleaned_at` | REQ-TBL-03 |
| Status moves forward only | Pending to Making to Completed, checked in server logic | REQ-KIT-03 |

## 5. Stock safety (two people, one last dish)

Stock is reduced in a single database step that only succeeds if enough stock is left:

```text
reduce stock of the dish by the ordered quantity
only if stock is not tracked, or stock_quantity >= ordered quantity
if no row was changed -> the dish ran out -> reject that item
```

Both customers cannot win, because the database processes the two steps one after the other. The second customer is told the item is unavailable (REQ-NFR-REL-02, REQ-ORD-10). The order and the stock change are saved together or not at all.

## 6. Order numbering

- **`internal_no`:** the next number for that restaurant, assigned inside the same step that saves the order, so two orders never share a number.
- **`order_number`:** the next number within the current sitting, assigned the same way.
- **Reset:** when a waiter marks the table cleaned, the sitting is closed. The next order opens a new sitting, so its label starts again at "Order 1" and it receives a new `internal_no`. Earlier orders stay in history (REQ-TBL-04, REQ-TBL-05).

## 7. Suggested indexes

| Table | Index | Reason |
| --- | --- | --- |
| all business tables | `restaurant_id` | every query filters by restaurant |
| `orders` | (`restaurant_id`, `status`, `created_at`) | fast kitchen board |
| `orders` | (`sitting_id`) | table and billing screens |
| `dining_tables` | `qr_token` | fast QR lookup |
| `dishes` | (`restaurant_id`, `category_id`) | menu loading |
| `order_items` | `order_id` | order detail |

## 8. Table to requirement map

| Table | Main requirements |
| --- | --- |
| restaurants, restaurant_settings | REQ-PLT-*, REQ-BRD-*, REQ-SET-* |
| users, restaurant_members | REQ-AUT-*, REQ-STF-* |
| super_admin_grants, audit_logs | REQ-SET-05, REQ-SET-06, REQ-NFR-AUD-* |
| categories, dishes, allergens, dish_allergens | REQ-MNU-*, REQ-QRM-06, REQ-QRM-07 |
| deals, deal_items | REQ-DLS-01 to 03 |
| dining_tables, table_sittings, customer_sessions | REQ-QRM-01 to 04, REQ-TBL-* |
| orders, order_items, order_participants | REQ-ORD-*, REQ-KIT-* |
| bills, bill_orders | REQ-BIL-* |

## 9. Open points for review

1. Should tax be stored per dish for future mixed tax rates? The MVP uses one rate per restaurant.
2. Should deleted dishes be physically removed after a retention period? The MVP keeps everything.

## 10. Cycles 1–1.2 Super Admin v2 & Subscription Lifecycle Schema Additions

The live dev implementation (`server/store.ts` & `server/types.ts`) extends the core multi-tenant schema with the following entities and fields (all kept ready for durable SQL/cloud migration in production):

| Entity / Extension | Key Fields | Purpose |
| --- | --- | --- |
| `restaurants` *(extended)* | `status` (`active`/`inactive`/`due`/`suspended`/`archived`), `timezone` (IANA), `country` (ISO), `taxId`, `subscriptionEndsAt`, `subscriptionGraceEndsAt`, `subscriptionDeactivatedAt`, `archivedAt`, `archivedBy` | Timezone-aware expiry tracking, archiving without deleting, regional targeting, Tax/VAT stamping |
| `plans` (`SubscriptionPlan`) | `billingCycle`, `durationDays`, `price`, `currency`, `maxTables`, `maxStaff`, `maxDishes`, `features` (`qrOrdering`, `kitchenDisplay`, `reports`, `multiBranch`, `customBranding`), `isActive` | Custom SaaS tiers with quotas and feature flags |
| `invoices` (`SubscriptionInvoice`) | `invoiceNumber`, `baseAmount`, `discountPercent`, `discountAmount`, `netAmount`, `amountPaid`, `refundedAmount`, `pendingAmount`, `taxId`, `status` (`due`/`partial`/`paid`/`refunded`/`voided`), `voidReason`, `voidedAt`, `payments[]` | Full billing lifecycle with partial installments, refund/void audit, and embedded payment ledger |
| `fxRates` (`FxRatesConfig`) | `baseCurrency`, `ratesToBase`, `updatedAt`, `updatedBy` | Multi-currency revenue normalization (`MRR`, `ARR`, `pending`, `byCurrency`) |
| `planHistory` (`PlanChangeRecord`) | `restaurantId`, `fromPlanId`/`fromPlanName`, `toPlanId`/`toPlanName`, `reason`, `changedBy`, `changedAt` | Plan assignment and migration history |
| `subscriptionNotifications` | `restaurantId`, `subscriptionCycleKey`, `type` (`expiry_3_days`/`grace_period_started`/`deactivated`/`renewed`), `expiryDate`, `graceEndsAt`, `daysRemaining`, `isRead` | Deduplicated subscription reminder and lifecycle alert history |
| `impersonationSessions` | `superAdminUserId`, `restaurantId`, `mode` (`read_only`/`write`), `ticketRef`, `reason`, `createdAt`, `expiresAt`, `endedAt` | Time-limited audited support access control |
| `supportTickets` & `supportNotes` | `ticketNumber`, `restaurantId`, `subject`, `priority`, `status`, `messages[]`, `assignedTo`, `resolvedAt` / private `body`, `authorName` | Inbound owner→Super Admin ticketing queue and internal notes |
| `announcements` *(extended)* | `targetPlans[]`, `targetStatuses[]`, `targetCountries[]`, `startsAt`, `expiresAt` | Segmented and scheduled platform announcements |


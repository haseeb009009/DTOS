# DTOS Tenant Isolation Design

**Milestone:** 03 - System Design
**Version:** 0.1 (proposed, for review)
**Related:** [Architecture Overview](01-architecture-overview.md), [Database Design](02-database-design.md), [Roles and Permissions](../02-requirements/02-roles-and-permissions.md)

## 1. The problem in one sentence

Restaurant A must never be able to see, change or even detect Restaurant B's data, even if someone guesses an ID or edits a web address.

This is the most important quality property of DTOS, and the one most worth testing.

## 2. Options considered

| Option | How it works | Strength | Weakness for this project |
| --- | --- | --- | --- |
| Separate database per restaurant | Each restaurant gets its own database | Strongest separation | Costly, hard to manage and update for many restaurants |
| Separate schema per restaurant | Same database, one set of tables each | Strong separation | Complex to create and migrate |
| **Shared tables with `restaurant_id` and database rules** | All restaurants share tables, every row is tagged, the database itself refuses cross-restaurant access | Simple, cheap, scales well | Needs careful rules and strong testing |

**Chosen:** shared tables with `restaurant_id` plus row-level security (decision D-04).

## 3. The three layers of protection

```text
Layer 1  Screen        Hide what the role should not use (convenience only)
Layer 2  Server logic  Check role and restaurant on every request
Layer 3  Database      Row-level security refuses wrong-restaurant rows, even if layers 1 and 2 fail
```

A user must get past all three to see another restaurant's data. Hiding a button is never treated as security (REQ-AUT-07).

## 4. Rules

### 4.1 Identity: who is asking and for which restaurant

| Fact | Where it comes from |
| --- | --- |
| Who the user is | The login session |
| Which restaurants they belong to | `restaurant_members` |
| Which restaurant they are working in now | The selected restaurant (restaurant switcher, REQ-AUT-06), checked against `restaurant_members` on every request |
| What role they have there | `restaurant_members.role` |

The restaurant is **never** taken on trust from a form field. If a request names a restaurant the user does not belong to, it is refused.

### 4.2 Database rule (row-level security), in plain words

| Table group | Who can read or change a row |
| --- | --- |
| Restaurant business tables (dishes, orders, bills, and so on) | A user whose `restaurant_members` row matches the row's `restaurant_id`, and whose role allows the action |
| `restaurants` | Members of that restaurant, and the Super Admin for platform fields |
| `users` | The user themselves, plus members of the same restaurant for names and roles |
| `allergens` | Everyone can read, nobody restaurant-side can change |
| `audit_logs` | Insert by the system. Read by that restaurant's Owner/Admin only |

Illustrative rule for the `dishes` table:

```sql
-- A user can read dishes only for restaurants they are an active member of
CREATE POLICY dishes_select ON dishes FOR SELECT USING (
  restaurant_id IN (
    SELECT restaurant_id FROM restaurant_members
    WHERE user_id = auth.uid() AND is_active
  )
);
```

The same pattern applies to every restaurant table, with extra role checks for writes (for example only `owner_admin` may change `dishes`).

### 4.3 Super Admin

| Rule | Detail |
| --- | --- |
| Platform area | The Super Admin can create, edit, suspend and list restaurants (REQ-PLT-*). |
| Restaurant data | The Super Admin can read a restaurant's operational data only while an active grant exists in `super_admin_grants` (`revoked_at` empty). |
| Logging | Every grant, revoke and Super Admin access is written to `audit_logs` (REQ-SET-06, REQ-NFR-AUD-03). |
| Revoke | Takes effect on the next request. |

### 4.4 Customers (no login)

Customers never connect to the database directly. Every customer request goes through server logic, which checks:

1. The `qr_token` or session ID is valid and belongs to **one** restaurant and table.
2. The customer touches only that table's menu and the orders where the session appears in `order_participants` (REQ-NFR-SEC-08).
3. The restaurant is **active**. If it is suspended, the menu returns an "unavailable" message (REQ-PLT-06).

### 4.5 Files (logos, photos, videos)

| Rule | Detail |
| --- | --- |
| Folder layout | `restaurants/{restaurant_id}/logo`, `.../dishes/{dish_id}/...` |
| Upload | Only that restaurant's Owner/Admin, and only into that restaurant's folder |
| Read | Menu photos and videos are readable through the public customer menu. Nothing else is listed or browsable. |
| Guessing | File names include random parts, so they cannot be guessed in order (REQ-NFR-ISO-03) |

### 4.6 Suspended restaurants and deactivated users

- A suspended restaurant blocks staff login and shows "unavailable" on the customer menu. Data is kept.
- A deactivated user (`users.is_active` false, or `restaurant_members.is_active` false) fails the membership check immediately, so existing sessions stop working at once (REQ-AUT-08).

## 5. Known risks and how they are handled

| Risk | Handling |
| --- | --- |
| A new table is added without isolation rules | Checklist: every new table needs `restaurant_id`, security rules and an isolation test before it is merged |
| Server code forgets the restaurant filter | Layer 3 (database rules) still blocks the request |
| Direct access using an ID from another restaurant | Rules return no rows, and the API returns "not found" or "access denied", never the data |
| Cached pages shown to the wrong restaurant | Restaurant-specific pages are not cached across users |
| Search or error messages leaking other restaurants' names | Error messages stay generic (REQ-NFR-SEC-09) |

## 6. How this will be tested

Isolation gets its own test group in Phase 04, using the two seeded demo restaurants.

| Test idea | Requirement |
| --- | --- |
| Log in to Restaurant A, change the ID in the address to Restaurant B's order, expect access denied and no data | REQ-AUT-09, REQ-NFR-ISO-02 |
| Call an API with Restaurant B's dish ID using Restaurant A's login, expect no data | REQ-NFR-ISO-01 |
| Open a Restaurant B photo link while logged in as Restaurant A staff, confirm only public menu files respond | REQ-NFR-ISO-03 |
| Change A's logo, colors, price and stock, then check B is unchanged | REQ-NFR-ISO-04, REQ-BRD-05 |
| User in both A and B switches restaurants, confirm only the selected restaurant's data shows | REQ-AUT-06, REQ-NFR-ISO-05 |
| Waiter calls an Owner-only action directly, expect refusal | REQ-AUT-07 |
| Super Admin opens restaurant data before a grant, after a grant, after a revoke | REQ-SET-05, REQ-SET-06 |
| Customer opens another table's or restaurant's order using a guessed ID | REQ-NFR-SEC-08 |
| Suspended restaurant: staff login refused, customer menu unavailable | REQ-PLT-06 |
| Deactivated staff with an open session is blocked on the next request | REQ-AUT-08 |

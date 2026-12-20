# DTOS Roles and Permissions

**Milestone:** 02 - Requirements Analysis
**Version:** 0.2

## 1. Roles

| Role | Level | Description |
| --- | --- | --- |
| Platform Super Admin | Platform | IT service provider who onboards and manages restaurants. Does not run restaurant daily operations. |
| Restaurant Owner/Admin | Restaurant | Manages the restaurant workspace and can also perform all Waiter/Cashier tasks. One person may own several restaurants. |
| Waiter/Cashier | Restaurant | Manages tables, prints bills, marks payments, marks tables cleaned. |
| Kitchen Staff | Restaurant | Views incoming orders and updates preparation status. |
| Customer | Guest | Diner using the QR menu. No account or login in the MVP. |

Each staff account has one role in the MVP.

## 2. Permissions matrix

Legend: ✓ = allowed, ✗ = not allowed, Own = only within their own restaurant, Setting = allowed only if the Owner/Admin enables it for that role.

| Capability | Super Admin | Owner/Admin | Waiter/Cashier | Kitchen | Customer |
| --- | --- | --- | --- | --- | --- |
| Create / edit / suspend restaurant accounts | ✓ | ✗ | ✗ | ✗ | ✗ |
| Assign restaurant owner | ✓ | ✗ | ✗ | ✗ | ✗ |
| View list of all restaurants | ✓ | ✗ | ✗ | ✗ | ✗ |
| View a restaurant's operational data | Only if Owner grants | Own | Own | Own | ✗ |
| Switch between owned restaurants | ✗ | ✓ | ✗ | ✗ | ✗ |
| Edit restaurant profile and tax rate | ✗ | Own | ✗ | ✗ | ✗ |
| Upload logo and set theme colors | ✗ | Own | ✗ | ✗ | ✗ |
| Manage admin settings | ✗ | Own | ✗ | ✗ | ✗ |
| Grant or revoke Super Admin data access | ✗ | Own | ✗ | ✗ | ✗ |
| Create / edit / deactivate staff | ✗ | Own | ✗ | ✗ | ✗ |
| Create / edit / delete dishes | ✗ | Own | ✗ | ✗ | ✗ |
| Upload dish photo and video | ✗ | Own | ✗ | ✗ | ✗ |
| Hide / unhide dishes and deals | ✗ | Own | ✗ | ✗ | ✗ |
| Change prices | ✗ | Own | ✗ | ✗ | ✗ |
| Manage deals and combos | ✗ | Own | ✗ | ✗ | ✗ |
| Set and update stock | ✗ | Own | ✗ | ✗ | ✗ |
| Manage tables and print table QR codes | ✗ | Own | ✗ | ✗ | ✗ |
| Browse menu and filter allergens | ✗ | ✓ (preview) | ✓ (preview) | ✗ | ✓ |
| Place order and add items to own order | ✗ | ✗ | ✗ | ✗ | ✓ |
| View live status of own order | ✗ | ✗ | ✗ | ✗ | ✓ |
| Request bill | ✗ | ✗ | ✗ | ✗ | ✓ |
| View all incoming orders | ✗ | Own | Own | Own | ✗ |
| Update order status | ✗ | ✗ | ✗ | Own | ✗ |
| Cancel order / remove item after placing | ✗ | Own | Setting | ✗ | ✗ |
| Print bill | ✗ | Own | Own | ✗ | ✗ |
| Combine / separate bill override | ✗ | Own | Own | ✗ | ✗ |
| Apply discount at billing | ✗ | Own | Setting | ✗ | ✗ |
| Mark bill as paid | ✗ | Own | Own | ✗ | ✗ |
| Mark table cleaned | ✗ | Own | Own | ✗ | ✗ |
| View order history (with internal IDs) | ✗ | Own | ✗ | ✗ | ✗ |

## 3. Access rules for every role

1. **Tenant isolation:** every query, API call and file URL is scoped to the user's selected restaurant. Cross-restaurant access is denied even if an ID is guessed.
2. Hidden internal order IDs are never shown to customers.
3. A deactivated staff account cannot log in. A suspended restaurant's staff cannot log in and its customer menu shows an "unavailable" message.
4. Permissions are enforced on the server, not only hidden in the interface.
5. Super Admin access to a restaurant's data requires the Owner/Admin's permission, can be revoked at any time, and every grant, revoke and access is logged.
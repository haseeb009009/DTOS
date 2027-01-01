# DTOS Firestore Security Specification (Phase 0)

## 1. Data Invariants
1. **Default-Deny Catch-All**: Any path without an explicit allow rule is denied for both read and write.
2. **Verified Identity**: All writes and private reads require `request.auth != null && request.auth.token.email_verified == true`.
3. **Tenant Isolation (Master Gate)**: A staff member in Restaurant A can never read or write any document inside `/restaurants/{restaurantB}/...`.
4. **Super Admin Privacy Boundary**: A Platform Super Admin can manage tenant metadata (`/restaurants/{id}`) and `/publicMenus/{slug}`, and can read private operational subcollections only when `superAdminAccessGranted == true` on the parent restaurant doc (explicit owner opt-in).
5. **Immutable Tenant Username (`slug`) & Ownership**: `slug`, `id`, `restaurantId`, and `createdAt` cannot be modified after creation.
6. **PII Isolation**: Emails, phone numbers, and addresses live strictly in `/users/{uid}/private/profile` or `/restaurants/{restaurantId}`, never in `/publicMenus/{slug}`.
7. **Server Timestamps**: `createdAt == request.time` on create; `updatedAt == request.time` on create and update.
8. **Terminal State Locking**: Orders in `completed` or `cancelled` status and Bills with `paymentStatus == 'paid'` cannot be modified by non-admin clients.
9. **Audit Immutability**: `/restaurants/{restaurantId}/auditLogs/{logId}` is append-only (`update` and `delete` denied).
10. **Bounded Strings & Arrays**: Every string enforces `.size() <= MAX`; arrays (`allergens`, `dishIds`) enforce `.size() <= MAX` and check element 0 type when non-empty.

## 2. The "Dirty Dozen" Attack Payloads (All Must Fail with `PERMISSION_DENIED`)
1. **Unauthenticated Write**: Creating `/restaurants/rest_x` with `auth == null`.
2. **Unverified Admin Email Spoof**: Calling admin route with `email: "admin@example.com"` and `email_verified: false`.
3. **Shadow Field Injection**: Updating `/restaurants/rest_sg` with extra ghost field `{ isVerified: true }`.
4. **Cross-Tenant Read**: Waiter belonging to `rest_sg` reading `/restaurants/rest_hr/orders/ord_1`.
5. **Self-Assigned Role Escalation**: Waiter updating `/restaurants/rest_sg/members/{waiterUid}` to `{ role: "owner_admin" }`.
6. **Immutable Slug Tampering**: Updating `/restaurants/rest_sg` with `{ slug: "hijacked-slug" }`.
7. **Path Poisoning (ID Overflow)**: Creating a document with a 200-character ID or invalid characters (`../hack`).
8. **Kitchen Billing Access**: Kitchen staff reading `/restaurants/rest_sg/bills/bill_1`.
9. **Terminal Bill Re-open**: Waiter changing a `paid` bill back to `unpaid`.
10. **Client Timestamp Spoofing**: Creating a restaurant with `createdAt: "2020-01-01T00:00:00Z"` instead of `request.time`.
11. **Audit Log Deletion / Tampering**: Owner deleting or editing `/restaurants/rest_sg/auditLogs/log_1`.
12. **Blanket User PII Read**: Non-owner authenticated user reading `/users/otherUid/private/profile`.

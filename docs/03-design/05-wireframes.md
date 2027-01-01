# DTOS Wireframes

**Milestone:** 03 - System Design
**Version:** 0.1 (low fidelity, for review)
**Related:** [User Flows](04-user-flows.md), [User Stories](../02-requirements/06-user-stories.md), [Functional Requirements](../02-requirements/04-functional-requirements.md)

## What these are

Wireframes are rough sketches of each screen: what is on it, where, and what each control does. They show **layout and content only**. Real colors, fonts and the restaurant's logo are applied from each restaurant's branding in development (REQ-BRD-04). Final visuals may change in Phase 05 without changing the requirements.

Prices use Rs and a 10% tax rate as example values.

## Screen inventory

| ID | Screen | Who | Address pattern | Main requirements |
| --- | --- | --- | --- | --- |
| W1 | Menu | Customer | `/m/{qr-token}` | REQ-QRM-05, 07, 08, 09, 10 |
| W2 | Dish detail | Customer | `/m/{qr-token}/dish/{id}` | REQ-QRM-06, REQ-ORD-01 |
| W3 | Cart | Customer | `/m/{qr-token}/cart` | REQ-ORD-01, 02, 03, 10 |
| W4 | Join or separate prompt | Customer | `/m/{qr-token}` | REQ-ORD-06, 07, 08 |
| W5 | Order status | Customer | `/m/{qr-token}/order/{id}` | REQ-ORD-09, 11, 12 |
| W6 | Kitchen board | Kitchen | `/app/{slug}/kitchen` | REQ-KIT-01 to 06 |
| W7 | Tables | Waiter/Cashier, Owner | `/app/{slug}/tables` | REQ-TBL-01 to 03 |
| W8 | Bill | Waiter/Cashier, Owner | `/app/{slug}/tables/{id}/bill` | REQ-BIL-01 to 10 |
| W9 | Edit dish | Owner/Admin | `/app/{slug}/admin/menu/{id}` | REQ-MNU-02 to 09, REQ-DLS-04 |
| W10 | Settings | Owner/Admin | `/app/{slug}/admin/settings` | REQ-SET-01 to 06 |
| W11 | Login and restaurant switcher | Staff | `/login` | REQ-AUT-01, 04, 06 |
| W12 | Restaurant list | Super Admin | `/platform/restaurants` | REQ-PLT-01 to 07 |

---

## Customer screens (phone)

### W1. Menu

```text
┌────────────────────────────────────────────┐
│ [LOGO] Restaurant Name         Table 4     │
├────────────────────────────────────────────┤
│ [ Search dishes...                  ]      │
│ [ Filter by allergens             v ]      │
├────────────────────────────────────────────┤
│ Starters | Mains | Drinks | Deals          │
├────────────────────────────────────────────┤
│ +-------+  Chicken Karahi                  │
│ | photo |  Before tax   Rs 1,000           │
│ +-------+  With tax     Rs 1,100  [+]      │
├────────────────────────────────────────────┤
│ +-------+  Seekh Kebab    (greyed out)     │
│ | photo |  UNAVAILABLE                     │
│ +-------+                                  │
├────────────────────────────────────────────┤
│ +-------+  Family Deal for 4               │
│ | photo |  Before tax   Rs 4,000           │
│ +-------+  With tax     Rs 4,400  [+]      │
├────────────────────────────────────────────┤
│ [ View cart (2 items)      Rs 1,210 ]      │
└────────────────────────────────────────────┘
```

**What to notice**

- Every item shows the price before tax and with tax (REQ-QRM-05).
- An unavailable dish is greyed out and has no add button (REQ-QRM-09). Hidden dishes do not appear at all (REQ-QRM-10).
- The allergen filter hides dishes with the selected allergens (REQ-QRM-07). Search finds dishes by name (REQ-QRM-08).
- The cart bar stays at the bottom with the live total.

### W2. Dish detail

```text
┌────────────────────────────────────────────┐
│ < Back                         Table 4     │
├────────────────────────────────────────────┤
│ +------------------------------------+     │
│ |        dish video preview  [>]     |     │
│ +------------------------------------+     │
│ +------------------------------------+     │
│ |              dish photo            |     │
│ +------------------------------------+     │
│ Chicken Karahi                             │
│ Before tax Rs 1,000   With tax Rs 1,100    │
│ Ingredients: chicken, tomato, ginger,      │
│   green chili, butter                      │
│ Allergens: [Dairy]                         │
├────────────────────────────────────────────┤
│ Quantity           [-]  1  [+]             │
│ [ Add to cart ]                            │
└────────────────────────────────────────────┘
```

**What to notice**

- Video is optional. If a dish has none, the box is not shown (US-QRM-03).
- Ingredients and allergens help customers decide safely (REQ-QRM-06).

### W3. Cart

```text
┌────────────────────────────────────────────┐
│ < Menu                  Your order - T4    │
├────────────────────────────────────────────┤
│ Chicken Karahi   [-] 1 [+]   Rs 1,000  x   │
│ Naan             [-] 2 [+]   Rs   100  x   │
├────────────────────────────────────────────┤
│ Subtotal (before tax)          Rs 1,100    │
│ Tax 10%                          Rs 110    │
│ Total                          Rs 1,210    │
├────────────────────────────────────────────┤
│ ! Seekh Kebab is now unavailable.          │
│   Remove it to place your order.           │
├────────────────────────────────────────────┤
│ [ Place order ]                            │
└────────────────────────────────────────────┘
```

**What to notice**

- Subtotal, tax and total come from the server and match the bill (REQ-NFR-REL-05).
- If an item ran out, the warning appears and Place order stays blocked until it is removed (REQ-ORD-10).

### W4. Join or separate prompt

```text
┌────────────────────────────────────────────┐
│ Table 4 already has an order               │
├────────────────────────────────────────────┤
│ What would you like to do?                 │
│                                            │
│ [ Join the existing order ]                │
│   Items go on the same order and bill      │
│                                            │
│ [ Start a separate order ]                 │
│   Creates "Table 4 - Order 2"              │
└────────────────────────────────────────────┘
```

**What to notice**

- Shown only when the table already has an active order (REQ-ORD-06).
- Joining adds to the same order. Separate creates the next order label under the same table.

### W5. Order status

```text
┌────────────────────────────────────────────┐
│ Table 4 - Order 1                          │
├────────────────────────────────────────────┤
│ [*] Pending   [ ] Making   [ ] Done        │
│     updates live, no refresh needed        │
├────────────────────────────────────────────┤
│ 1 x Chicken Karahi                         │
│ 2 x Naan                                   │
├────────────────────────────────────────────┤
│ [ Add more items ]                         │
│ [ Request bill ]                           │
│                                            │
│ After tapping Request bill:                │
│ "Bill requested. A waiter is on the way."  │
└────────────────────────────────────────────┘
```

**What to notice**

- The status moves Pending, Making, Done without refreshing, within 5 seconds (REQ-NFR-PRF-04).
- Add more items is possible until the order is paid and closed (REQ-ORD-09, REQ-ORD-13).
- The hidden internal order ID is never shown (REQ-ORD-05).

---

## Staff and admin screens

### W6. Kitchen board

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ KITCHEN                               Restaurant Name        [Logout]      │
├────────────────────────────────────────────────────────────────────────────┤
│ Table 4 - Order 1          placed 12:41           Status: PENDING          │
│   1 x Chicken Karahi                                                       │
│   2 x Naan                                                                 │
│                                              [ Start making ]              │
├────────────────────────────────────────────────────────────────────────────┤
│ Table 2 - Order 1          placed 12:44           Status: MAKING           │
│   1 x Biryani                                                              │
│   NEW  1 x Raita        <- added by customer, highlighted                  │
│                                              [ Mark completed ]            │
├────────────────────────────────────────────────────────────────────────────┤
│ Oldest order first. New orders appear without refreshing.                  │
└────────────────────────────────────────────────────────────────────────────┘
```

**What to notice**

- Oldest order first, with table, label, items, quantities and time (REQ-KIT-01).
- One button per order moves it forward only (REQ-KIT-03).
- Items added later are highlighted as NEW (REQ-KIT-05).

### W7. Tables

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ TABLES                                Restaurant Name        [Logout]      │
├────────────────────────────────────────────────────────────────────────────┤
│ [ T1 Free ]   [ T2 Occupied ]   [ T3 Free ]   [ T4 Occupied BILL ASKED ]   │
│ [ T5 Free ]   [ T6 Occupied ]   [ T7 Free ]   [ T8 Free ]                  │
├────────────────────────────────────────────────────────────────────────────┤
│ Selected: Table 4        Orders: Order 1, Order 2                          │
│                                                                            │
│ [ Open bill ]     [ Mark cleaned ]  (disabled until every order is paid)   │
└────────────────────────────────────────────────────────────────────────────┘
```

**What to notice**

- Each table shows Free or Occupied, plus a marker when the bill was requested (REQ-TBL-01, REQ-ORD-12).
- Mark cleaned is disabled while any order is unpaid (REQ-TBL-03).

### W8. Bill

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ BILL - Table 4                                                   [Back]    │
├────────────────────────────────────────────────────────────────────────────┤
│ Bill type:  (o) One combined bill    ( ) Separate bills    <- override     │
├────────────────────────────────────────────────────────────────────────────┤
│ Order 1    Chicken Karahi x1, Naan x2                           Rs 1,100   │
│ Order 2    Biryani x1                                           Rs   600   │
├────────────────────────────────────────────────────────────────────────────┤
│ Subtotal                                                        Rs 1,700   │
│ Discount   [ 10 ] [ % v ]  [Apply]   (only if allowed)         -Rs   170   │
│ Tax 10% on the discounted amount                                Rs   153   │
│ TOTAL                                                           Rs 1,683   │
├────────────────────────────────────────────────────────────────────────────┤
│ [ Print bill ]     Payment: (o) Cash ( ) Card    [ Mark as paid ]          │
└────────────────────────────────────────────────────────────────────────────┘
```

**What to notice**

- The default bill type follows how guests ordered. The employee can override it here (REQ-BIL-03, REQ-BIL-04).
- The discount row appears only for roles the Owner allowed (REQ-SET-04). The discount lowers the subtotal and tax is recalculated (REQ-BIL-07).
- The example numbers match the worked example in flow F6 and can be reused as a test case.

### W9. Edit dish

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ ADMIN > Menu > Edit dish                         Restaurant Name           │
├────────────────────────────────────────────────────────────────────────────┤
│ Name        [ Chicken Karahi          ]   Category [ Mains        v ]      │
│ Description [ Classic karahi with fresh tomatoes and ginger        ]       │
│ Ingredients [ chicken, tomato, ginger, green chili, butter         ]       │
├────────────────────────────────────────────────────────────────────────────┤
│ Price before tax [ 1000 ]      Price with tax: Rs 1,100 (calculated)       │
│ Allergens   [x] Dairy  [ ] Nuts  [ ] Gluten  [ ] Eggs  [ ] Soy             │
│ Photo       [ Upload ]  chicken-karahi.jpg                                 │
│ Video       [ Upload ]  max 5 MB, MP4                                      │
│ Stock       [ 20 ]      leave empty if stock is not tracked                │
│ [ ] Hide this dish from the customer menu                                  │
├────────────────────────────────────────────────────────────────────────────┤
│ [ Save ]   [ Delete ]                                                      │
└────────────────────────────────────────────────────────────────────────────┘
```

**What to notice**

- The price with tax is calculated and cannot be typed in (REQ-MNU-04).
- Photo accepts JPG or PNG up to 2 MB. Video accepts MP4 up to 5 MB (REQ-NFR-SEC-06).
- Hiding a dish keeps all its data (REQ-MNU-08). Stock left empty means always available (REQ-DLS-04).

### W10. Settings

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ ADMIN > Settings                                 Restaurant Name           │
├────────────────────────────────────────────────────────────────────────────┤
│ Tax rate                [ 10 ] %                                           │
├────────────────────────────────────────────────────────────────────────────┤
│ Waiter/Cashier permissions                                                 │
│   [x] Can cancel orders                                                    │
│   [ ] Can remove items after an order is placed                            │
│   [x] Can apply discounts                                                  │
├────────────────────────────────────────────────────────────────────────────┤
│ Platform support access                                                    │
│   [ ] Allow the Super Admin to view this restaurant's data                 │
│   Access log: granted 12 Dec 10:15 | revoked 12 Dec 11:02                  │
├────────────────────────────────────────────────────────────────────────────┤
│ [ Save settings ]                                                          │
└────────────────────────────────────────────────────────────────────────────┘
```

**What to notice**

- All the Owner controls in one place: tax, three Waiter/Cashier permissions, and Super Admin access (REQ-SET-01 to 05).
- The access log shows every grant and revoke (REQ-SET-06).

### W11. Login and restaurant switcher

```text
┌────────────────────────────────────────────┐
│            DTOS                            │
├────────────────────────────────────────────┤
│ Email     [                          ]     │
│ Password  [                          ]     │
│ [ Log in ]         Forgot password?        │
├────────────────────────────────────────────┤
│ After login, if you have several           │
│ restaurants:                               │
│ Choose a restaurant                        │
│   ( ) Demo Cafe A                          │
│   ( ) Demo Cafe B                          │
│ [ Continue ]                               │
└────────────────────────────────────────────┘
```

**What to notice**

- One generic error message for wrong email or password (REQ-AUT-04).
- The switcher appears only for people linked to several restaurants (REQ-AUT-06).

### W12. Restaurant list

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ PLATFORM > Restaurants                        [ + New restaurant ]         │
├────────────────────────────────────────────────────────────────────────────┤
│ Name          Owner email           Status       Actions                   │
│ Demo Cafe A   owner.a@example.com   Active       [Edit] [Suspend]          │
│ Demo Cafe B   owner.b@example.com   Suspended    [Edit] [Reactivate]       │
├────────────────────────────────────────────────────────────────────────────┤
│ New restaurant: name, contact details, owner email.                        │
│ The Super Admin cannot open a restaurant's orders or menu unless the       │
│ Owner has granted access.                                                  │
└────────────────────────────────────────────────────────────────────────────┘
```

**What to notice**

- Create, edit, suspend and reactivate restaurants (REQ-PLT-01 to 07).
- The Super Admin has no menu or orders screens unless the Owner grants access.

---

## Screens not drawn yet

These follow the same patterns and will be sketched if needed in development: categories list, deals editor, staff list, table and QR code list, order history, platform audit view.

## Open points

1. Should the customer see an estimated waiting time? Not in the MVP.
2. Should the kitchen screen make a sound for new orders? Not in the MVP (a "Should" idea for later).

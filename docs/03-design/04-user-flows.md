# DTOS User Flows

**Milestone:** 03 - System Design
**Version:** 0.1 (proposed, for review)
**Related:** [User Stories](../02-requirements/06-user-stories.md), [Architecture Overview](01-architecture-overview.md), [Database Design](02-database-design.md), [Wireframes](05-wireframes.md)

## How to read this document

Each flow shows the path a person takes through the system, including what happens when something goes wrong. Diamonds are decisions. The diagrams are drawn with Mermaid, which GitHub displays automatically. Each flow lists the requirements it supports, so test cases can be traced back to it later.

| Flow | Who | Section |
| --- | --- | --- |
| F1 | Staff and Super Admin: login and landing | 1 |
| F2 | Customer: from QR scan to bill request | 2 |
| F3 | Customer: join or separate order | 3 |
| F4 | System: order status life cycle | 4 |
| F5 | Kitchen: working the board | 5 |
| F6 | Waiter/Cashier: billing and payment | 6 |
| F7 | System: table life cycle | 7 |
| F8 | Owner/Admin: restaurant setup | 8 |
| F9 | Super Admin: restaurants and access | 9 |
| F10 | System: stock check when ordering | 10 |

---

## 1. F1: Login and landing

```mermaid
flowchart TD
    A["Open login page"] --> B["Enter email and password"]
    B --> C{"Credentials valid?"}
    C -- "No" --> D["Show one generic error message"]
    D --> B
    C -- "Yes" --> E{"Account active?"}
    E -- "No" --> F["Login refused"]
    E -- "Yes" --> G{"Super Admin?"}
    G -- "Yes" --> H["Open platform area"]
    G -- "No" --> I{"How many restaurants linked?"}
    I -- "One" --> K["Select it automatically"]
    I -- "Several" --> J["Show restaurant switcher"]
    J --> K
    K --> L{"Restaurant suspended?"}
    L -- "Yes" --> M["Show suspended message, no access"]
    L -- "No" --> N{"Role in this restaurant"}
    N -- "Owner/Admin" --> O["Admin panel"]
    N -- "Waiter/Cashier" --> P["Tables and billing"]
    N -- "Kitchen" --> Q["Order board"]
```

**Requirements:** REQ-AUT-01, 02, 04, 05, 06, 08, REQ-PLT-06, REQ-STF-05
**Edge cases to test:** wrong email vs wrong password show the same message, deactivated account, suspended restaurant, user linked to two restaurants.

---

## 2. F2: Customer ordering, from scan to bill

```mermaid
flowchart TD
    A["Scan table QR code"] --> B{"QR code valid?"}
    B -- "No" --> C["Show error message"]
    B -- "Yes" --> D{"Restaurant active?"}
    D -- "No" --> E["Show unavailable message"]
    D -- "Yes" --> F["Create new session ID"]
    F --> G{"Table already has an active order?"}
    G -- "Yes" --> H["Ask: join or separate order, see F3"]
    G -- "No" --> I["Show branded menu"]
    H --> I
    I --> J["Browse, filter allergens, search"]
    J --> K["Open dish detail"]
    K --> L{"Dish available?"}
    L -- "No" --> M["Shown greyed out, cannot add"]
    L -- "Yes" --> N["Add to cart"]
    N --> O["Review cart: subtotal, tax, total"]
    O --> P["Place order"]
    P --> Q{"Stock check passes, see F10?"}
    Q -- "No" --> R["Flag unavailable items, order blocked"]
    R --> O
    Q -- "Yes" --> S["Order saved as Pending, sent to kitchen"]
    S --> T["Track live status"]
    T --> U{"Want more food?"}
    U -- "Yes" --> I
    U -- "No" --> V["Request bill"]
    V --> W["Waiter/Cashier notified"]
```

**Requirements:** REQ-QRM-02, 04, 05, 07, 08, 09, 11, REQ-ORD-01 to 05, 09 to 12, REQ-PLT-06
**Edge cases to test:** invalid QR, suspended restaurant, hidden dish, item runs out while in cart, add items after placing, two scans of the same QR give two session IDs.

---

## 3. F3: Join or separate at a shared table

```mermaid
flowchart TD
    A["Second guest scans the same table QR"] --> B{"Active order at this table?"}
    B -- "No" --> C["Go straight to menu"]
    B -- "Yes" --> D["Prompt: join existing or start separate"]
    D --> E{"Guest choice"}
    E -- "Join" --> F["Items are added to the existing order, same label"]
    E -- "Separate" --> G["New order under the same table, for example Table 4 - Order 2"]
    F --> H["Default bill: one combined bill"]
    G --> I["Default bill: separate bills"]
    H --> J["Waiter can override at print time, see F6"]
    I --> J
```

**Requirements:** REQ-ORD-06, 07, 08, REQ-BIL-03, REQ-BIL-04
**Edge cases to test:** joined guest sees the shared order, a guest who did not join cannot see it (REQ-NFR-SEC-08), order label numbering within one sitting.

---

## 4. F4: Order status life cycle

```mermaid
stateDiagram-v2
    [*] --> Pending : customer places order
    Pending --> Making : kitchen starts
    Making --> Completed : kitchen finishes
    Completed --> Pending : customer adds items, order not yet paid
    Pending --> Cancelled : allowed role cancels
    Making --> Cancelled : allowed role cancels
    Completed --> [*] : bill paid
    Cancelled --> [*]
```

| Rule | Detail | Requirement |
| --- | --- | --- |
| Forward only | Kitchen moves Pending, then Making, then Completed. No skipping and no going back. | REQ-KIT-03 |
| Additions | Items added to a Completed, unpaid order send it back to Pending, and the new items show as New on the kitchen board. | REQ-KIT-05, REQ-KIT-06 |
| Cancellation | Only the Owner/Admin, or a Waiter/Cashier if the Owner enabled it, can cancel. **Proposed:** cancellation is allowed before the order is Completed. | REQ-ORD-14 |
| Paid and closed | Payment is stored separately from preparation status. Once paid, no items can be added. | REQ-ORD-13 |

---

## 5. F5: Kitchen working the board

```mermaid
flowchart TD
    A["Kitchen staff log in"] --> B["Order board opens, oldest order first"]
    B --> C{"New order arrives?"}
    C -- "Yes" --> D["Appears within 5 seconds, no refresh"]
    D --> E["Read table, label, items, quantities, time"]
    E --> F["Tap Start making"]
    F --> G["Status: Making, customer and waiter see it"]
    G --> H["Food ready, tap Mark completed"]
    H --> I["Status: Completed"]
    I --> J{"Customer adds items?"}
    J -- "Yes" --> K["Order returns to Pending, new items highlighted"]
    K --> E
    J -- "No" --> B
    C -- "No" --> B
```

**Requirements:** REQ-KIT-01 to 06, REQ-NFR-PRF-03, 04
**Edge cases to test:** try to skip Pending to Completed, two kitchen screens open at once, internet drops and returns.

---

## 6. F6: Billing and payment (Waiter/Cashier)

```mermaid
flowchart TD
    A["Customer requests bill, or waiter opens the table"] --> B["See all orders and totals for the table"]
    B --> C["Default bill type: joined = combined, separate = separate"]
    C --> D{"Override needed?"}
    D -- "Yes" --> E["Switch combine or separate"]
    D -- "No" --> F{"Discount to apply?"}
    E --> F
    F -- "Yes" --> G{"Role allowed to discount?"}
    G -- "No" --> H["Discount option not available"]
    G -- "Yes" --> I["Enter fixed amount or percentage"]
    I --> J{"Discount not above subtotal?"}
    J -- "No" --> K["Rejected with message"]
    K --> I
    J -- "Yes" --> L["Discount lowers subtotal, tax recalculated on the new amount"]
    F -- "No" --> M["Print bill"]
    H --> M
    L --> M
    M --> N["Collect payment offline"]
    N --> O["Mark bill as paid, choose cash or card"]
    O --> P{"All orders at the table paid?"}
    P -- "No" --> Q["Table cannot be cleaned yet"]
    P -- "Yes" --> R["Mark table cleaned"]
    R --> S["Table is Free, next order starts at Order 1"]
```

**Requirements:** REQ-BIL-01 to 10, REQ-TBL-02 to 04, REQ-SET-04
**Worked example for testing:** two orders of Rs 1,100 and Rs 600 give a subtotal of 1,700. A 10% discount is 170, leaving 1,530. Tax at 10% is 153, so the total is 1,683.

---

## 7. F7: Table life cycle

```mermaid
stateDiagram-v2
    [*] --> Free
    Free --> Occupied : first order placed, new sitting opens
    Occupied --> Occupied : more orders, added items, status changes
    Occupied --> Free : waiter marks cleaned, only if every order is paid
```

| Rule | Detail | Requirement |
| --- | --- | --- |
| New sitting | The first order after cleaning opens a new sitting, so the label restarts at Order 1 and a new hidden internal ID is used. | REQ-TBL-04, REQ-ORD-05 |
| Cleaning blocked | Marking cleaned is refused while any order is unpaid. | REQ-TBL-03 |
| History kept | Earlier orders stay in history and are never deleted automatically. | REQ-TBL-05 |
| Same QR code | The QR code does not change at reset. | REQ-QRM-03 |

---

## 8. F8: Owner/Admin restaurant setup

```mermaid
flowchart TD
    A["Owner logs in, selects restaurant"] --> B["Edit profile, logo, theme colors"]
    B --> C["Set tax rate"]
    C --> D["Set permissions: cancel, remove item, discount"]
    D --> E["Add tables, print QR codes"]
    E --> F["Create staff accounts with one role each"]
    F --> G["Create categories"]
    G --> H["Add dishes: price, ingredients, allergens, photo, video, stock"]
    H --> I["Create deals from dishes"]
    I --> J["Scan a table QR code to test the customer menu"]
    J --> K{"Menu looks correct?"}
    K -- "No" --> H
    K -- "Yes" --> L["Restaurant ready for customers"]
```

**Requirements:** REQ-BRD-*, REQ-SET-01 to 04, REQ-QRM-01, REQ-STF-*, REQ-MNU-*, REQ-DLS-*

---

## 9. F9: Super Admin and data access

```mermaid
flowchart TD
    A["Super Admin logs in"] --> B["Platform area: restaurant list"]
    B --> C{"Action"}
    C -- "Create" --> D["Enter name, contact, owner email"]
    D --> E{"Owner account exists?"}
    E -- "No" --> F["Create Owner/Admin account"]
    E -- "Yes" --> G["Link existing account"]
    F --> H["Workspace created"]
    G --> H
    C -- "Suspend" --> I["Staff cannot log in, customer menu shows unavailable"]
    C -- "Reactivate" --> J["Access restored, data intact"]
    C -- "View restaurant data" --> K{"Owner granted access?"}
    K -- "No" --> L["Access denied"]
    K -- "Yes" --> M["Data shown, access logged"]
```

**Requirements:** REQ-PLT-01 to 07, REQ-SET-05, REQ-SET-06, REQ-NFR-AUD-03

---

## 10. F10: Stock check when placing an order

```mermaid
flowchart TD
    A["Customer places order"] --> B["Server starts one safe step"]
    B --> C["For each item: reduce stock only if enough is left"]
    C --> D{"Every item succeeded?"}
    D -- "No" --> E["Undo all changes"]
    E --> F["Tell customer which item is unavailable"]
    D -- "Yes" --> G["Save order with label and internal ID"]
    G --> H["Send to kitchen, live update"]
```

**Requirements:** REQ-DLS-05, REQ-DLS-06, REQ-ORD-10, REQ-NFR-REL-01, REQ-NFR-REL-02
**Edge cases to test:** two customers order the last unit at the same moment, a dish with no stock value is always available, a deal with one unavailable dish.

---

## 11. Flow to story map

| Flow | User stories |
| --- | --- |
| F1 | US-AUT-01, US-AUT-03, US-PLT-03 |
| F2 | US-QRM-02 to 05, US-ORD-01, 02, 04, 05, 06 |
| F3 | US-ORD-03, US-BIL-01 |
| F4 | US-KIT-02, US-ORD-07, US-ORD-04 |
| F5 | US-KIT-01, US-KIT-02 |
| F6 | US-BIL-01 to 03, US-TBL-01 |
| F7 | US-TBL-01, US-TBL-02, US-QRM-01 |
| F8 | US-BRD-01, US-SET-01, US-SET-02, US-QRM-01, US-STF-01, US-MNU-01 to 06, US-DLS-01 |
| F9 | US-PLT-01 to 03, US-SET-03 |
| F10 | US-DLS-02, US-ORD-02 |

## 12. Open points

1. **Cancellation timing (proposed):** cancellation is allowed only before an order is Completed. Confirm or change.
2. **Cancelled orders and stock:** should stock be returned when an order is cancelled? The MVP default is **yes, return the stock**. Confirm or change.

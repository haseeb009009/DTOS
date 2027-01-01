# DTOS Requirements Traceability Matrix

**Milestone:** 02 - Requirements Analysis
**Version:** 0.1
**Related:** [Functional Requirements](04-functional-requirements.md), [Non-Functional Requirements](05-non-functional-requirements.md), [User Stories](06-user-stories.md)

## What this document is

A traceability matrix links every requirement to the user story that describes it and to the test cases that prove it works. It answers two questions at any time:

1. **Is anything required but never tested?** (a requirement with no test case)
2. **Is anything tested but never required?** (a test case with no requirement)

```text
Requirement  ->  User Story  ->  Acceptance Criteria  ->  Test Case  ->  Test Result / Bug
REQ-ORD-06   ->  US-ORD-03   ->  Given/When/Then      ->  TC-ORD-006 ->  Pass / BUG-012
```

The test case columns are empty on purpose. They are filled during Phase 04 (Test Planning). An Excel copy with live coverage formulas is kept alongside: `DTOS-Traceability-Matrix.xlsx`.

## Coverage at this milestone

| Item | Count | Linked to a user story | Linked to test cases |
| --- | --- | --- | --- |
| Functional requirements | 97 | 97 (100%) | 0 (Phase 04) |
| Non-functional requirements | 44 | 4 (checked mainly by dedicated tests) | 0 (Phase 04) |
| User stories | 40 | - | - |

## 1. Functional requirements to user stories

### Platform administration (PLT)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-PLT-01 | The Super Admin shall be able to create a restaurant account with a name, contact details and an owner email. | Must | US-PLT-01 | TBD |
| REQ-PLT-02 | The system shall create an isolated workspace for every new restaurant. | Must | US-PLT-01 | TBD |
| REQ-PLT-03 | The Super Admin shall be able to assign an Owner/Admin to a restaurant, creating the owner account if it does not exist. | Must | US-PLT-01 | TBD |
| REQ-PLT-04 | The Super Admin shall be able to edit a restaurant's basic details. | Must | US-PLT-02 | TBD |
| REQ-PLT-05 | The Super Admin shall be able to suspend and reactivate a restaurant. | Must | US-PLT-03 | TBD |
| REQ-PLT-06 | While a restaurant is suspended, its staff shall be unable to log in and its customer menu shall show an "unavailable" message. | Must | US-PLT-03 | TBD |
| REQ-PLT-07 | The Super Admin shall be able to view a list of all restaurants with their status. | Must | US-PLT-02 | TBD |

### Authentication and access (AUT)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-AUT-01 | Users shall be able to log in with email and password. | Must | US-AUT-01 | TBD |
| REQ-AUT-02 | Users shall be able to log out, which ends their session. | Must | US-AUT-01 | TBD |
| REQ-AUT-03 | Users shall be able to reset a forgotten password through an emailed link. | Must | US-AUT-02 | TBD |
| REQ-AUT-04 | On failed login, the system shall show a generic error that does not reveal whether the email or the password was wrong. | Must | US-AUT-01 | TBD |
| REQ-AUT-05 | After login, each user shall land on the screen for their role. | Must | US-AUT-01 | TBD |
| REQ-AUT-06 | An account linked to several restaurants shall be offered a restaurant switcher, and all data shown shall belong to the selected restaurant only. | Must | US-AUT-03 | TBD |
| REQ-AUT-07 | The system shall enforce role permissions on the server and return an "access denied" response for any action the role is not allowed to perform. | Must | US-AUT-04 | TBD |
| REQ-AUT-08 | A deactivated account shall be unable to log in. | Must | US-AUT-01 | TBD |
| REQ-AUT-09 | A user shall not be able to read or change another restaurant's data by changing an ID or URL. | Must | US-AUT-04 | TBD |

### White-label branding (BRD)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-BRD-01 | The Owner/Admin shall be able to edit the restaurant profile (name, address, phone). | Must | US-BRD-01 | TBD |
| REQ-BRD-02 | The Owner/Admin shall be able to upload a logo in PNG or JPG format, up to 2 MB. | Must | US-BRD-01 | TBD |
| REQ-BRD-03 | The Owner/Admin shall be able to set a primary and a secondary theme color. | Must | US-BRD-01 | TBD |
| REQ-BRD-04 | The logo and theme colors shall appear on the customer menu, the staff screens and printed bills. | Must | US-BRD-01 | TBD |
| REQ-BRD-05 | Branding changes shall apply only to that restaurant and shall show without any new release. | Must | US-BRD-01 | TBD |

### Staff management (STF)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-STF-01 | The Owner/Admin shall be able to create a staff account with a name, email and one role (Waiter/Cashier or Kitchen). | Must | US-STF-01 | TBD |
| REQ-STF-02 | The system shall allow only one role per staff account. | Must | US-STF-01 | TBD |
| REQ-STF-03 | The Owner/Admin shall be able to edit a staff member's details and role. | Must | US-STF-02 | TBD |
| REQ-STF-04 | The Owner/Admin shall be able to deactivate and reactivate a staff account instead of deleting it. | Must | US-STF-02 | TBD |
| REQ-STF-05 | Staff shall see only the screens and actions allowed for their role. | Must | US-STF-01 | TBD |

### Menu management (MNU)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-MNU-01 | The Owner/Admin shall be able to create, view, edit and delete menu categories. | Must | US-MNU-01 | TBD |
| REQ-MNU-02 | The Owner/Admin shall be able to create, view, edit and delete dishes with a name, description, category, pre-tax price and ingredient list. | Must | US-MNU-02 | TBD |
| REQ-MNU-03 | The system shall require a dish name and a pre-tax price greater than zero. | Must | US-MNU-02 | TBD |
| REQ-MNU-04 | The system shall calculate the post-tax price from the restaurant's tax rate and show it next to the pre-tax price. | Must | US-MNU-02 | TBD |
| REQ-MNU-05 | The Owner/Admin shall be able to tag a dish with allergens from a fixed list. | Must | US-MNU-03 | TBD |
| REQ-MNU-06 | The Owner/Admin shall be able to upload one photo per dish. | Must | US-MNU-03 | TBD |
| REQ-MNU-07 | The Owner/Admin shall be able to upload an optional short video per dish, up to 5 MB. | Must | US-MNU-03 | TBD |
| REQ-MNU-08 | The Owner/Admin shall be able to hide and unhide a dish without deleting its data. | Must | US-MNU-04 | TBD |
| REQ-MNU-09 | Price changes shall show on the live customer menu immediately. | Must | US-MNU-05 | TBD |
| REQ-MNU-10 | Deleting a dish shall remove it from the menu but keep it in past orders and bills. | Must | US-MNU-06 | TBD |

### Deals and stock (DLS)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-DLS-01 | The Owner/Admin shall be able to create, edit and delete deals/combos with a name, included dishes and a price, separately from dishes. | Must | US-DLS-01 | TBD |
| REQ-DLS-02 | The Owner/Admin shall be able to hide and unhide a deal. | Must | US-DLS-01 | TBD |
| REQ-DLS-03 | A deal shall show as unavailable if any dish in it is unavailable. | Should | US-DLS-01 | TBD |
| REQ-DLS-04 | The Owner/Admin shall be able to set an optional stock quantity per dish. A dish with no stock value is always available. | Must | US-DLS-02 | TBD |
| REQ-DLS-05 | The system shall reduce a dish's stock by the ordered quantity when an order is placed. | Must | US-DLS-02 | TBD |
| REQ-DLS-06 | The system shall mark a dish unavailable automatically when its stock reaches zero. | Must | US-DLS-02 | TBD |
| REQ-DLS-07 | The Owner/Admin shall be able to update stock manually, and a dish with restored stock shall become available again unless it is hidden. | Must | US-DLS-02 | TBD |

### QR digital menu (QRM)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-QRM-01 | The Owner/Admin shall be able to add tables and generate one printable QR code per table. | Must | US-QRM-01 | TBD |
| REQ-QRM-02 | The QR code shall open the restaurant's menu for that table in a phone browser, with no app download. | Must | US-QRM-02 | TBD |
| REQ-QRM-03 | The QR code shall stay the same when a table is reset. | Must | US-QRM-01 | TBD |
| REQ-QRM-04 | Each scan of a QR code shall create a new session ID in the background. | Must | US-QRM-02 | TBD |
| REQ-QRM-05 | The menu shall show categories, dishes and deals with both pre-tax and post-tax prices, in the restaurant's branding. | Must | US-QRM-02 | TBD |
| REQ-QRM-06 | The dish detail view shall show the photo, the video if one exists, the ingredients and the allergens. | Must | US-QRM-03 | TBD |
| REQ-QRM-07 | The customer shall be able to filter the menu by allergens, hiding dishes that contain the selected allergens. | Must | US-QRM-04 | TBD |
| REQ-QRM-08 | The customer shall be able to search dishes by name. | Should | US-QRM-04 | TBD |
| REQ-QRM-09 | Unavailable items shall appear greyed out and shall not be addable to the cart. | Must | US-QRM-05 | TBD |
| REQ-QRM-10 | Hidden dishes shall not appear on the customer menu. | Must | US-QRM-02 | TBD |
| REQ-QRM-11 | An unknown or invalid QR code shall show an error message instead of a menu. | Must | US-QRM-01 | TBD |

### Customer ordering (ORD)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-ORD-01 | The customer shall be able to add items to a cart, change quantities and remove items. | Must | US-ORD-01 | TBD |
| REQ-ORD-02 | The cart shall show the subtotal, the tax and the total. | Must | US-ORD-01 | TBD |
| REQ-ORD-03 | The customer shall be able to place the order, which is sent to the kitchen with the status Pending. | Must | US-ORD-02 | TBD |
| REQ-ORD-04 | Each order shall show a customer-visible label in the form "Table 4 - Order 1". | Must | US-ORD-02 | TBD |
| REQ-ORD-05 | Each order shall also receive a hidden internal ID that is never shown to the customer. | Must | US-ORD-02 | TBD |
| REQ-ORD-06 | When a table already has an active order, a new scanner shall be asked to join the existing order or start a separate one. | Must | US-ORD-03 | TBD |
| REQ-ORD-07 | Joining shall add the customer's items to the existing order. | Must | US-ORD-03 | TBD |
| REQ-ORD-08 | Starting a separate order shall create a new order under the same table (for example "Table 4 - Order 2"). | Must | US-ORD-03 | TBD |
| REQ-ORD-09 | The customer shall be able to add items to an active order after placing it, as new items in the same order. | Must | US-ORD-04 | TBD |
| REQ-ORD-10 | If an item is out of stock when the order is placed, the system shall flag it and block the order until the item is removed. | Must | US-ORD-02 | TBD |
| REQ-ORD-11 | The customer shall see the live status of their order (Pending, Making, Completed) without refreshing the page. | Must | US-ORD-05 | TBD |
| REQ-ORD-12 | The customer shall be able to request the bill, and the Waiter/Cashier shall be notified. | Must | US-ORD-06 | TBD |
| REQ-ORD-13 | The customer shall not be able to add items to an order that is already paid and closed. | Must | US-ORD-04 | TBD |
| REQ-ORD-14 | Cancelling an order or removing an item after placement shall be possible only for roles the Owner/Admin has allowed in the settings. | Must | US-ORD-07 | TBD |

### Kitchen order management (KIT)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-KIT-01 | Kitchen staff shall see active orders with the table number, order label, items, quantities and time placed, oldest first. | Must | US-KIT-01 | TBD |
| REQ-KIT-02 | New orders shall appear on the kitchen screen without a manual refresh. | Must | US-KIT-01 | TBD |
| REQ-KIT-03 | Kitchen staff shall be able to move an order from Pending to Making to Completed, in that order only. | Must | US-KIT-02 | TBD |
| REQ-KIT-04 | A status change shall be visible to the customer and the Waiter/Cashier immediately. | Must | US-KIT-02 | TBD |
| REQ-KIT-05 | Items added to an existing order shall be highlighted as new on the kitchen screen. | Should | US-KIT-01 | TBD |
| REQ-KIT-06 | When items are added to a Completed order that is not yet paid, the order shall return to Pending until the new items are prepared. | Must | US-KIT-02 | TBD |

### Table and order management (TBL)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-TBL-01 | The system shall show each table's status as Free or Occupied. | Must | US-TBL-01 | TBD |
| REQ-TBL-02 | The Waiter/Cashier shall be able to mark a table as cleaned, which sets it to Free. | Must | US-TBL-01 | TBD |
| REQ-TBL-03 | The system shall not allow a table to be marked cleaned while it has orders that are not marked as paid. | Must | US-TBL-01 | TBD |
| REQ-TBL-04 | After a table is marked cleaned, the next order at that table shall start at "Order 1" with a new internal ID. | Must | US-TBL-01 | TBD |
| REQ-TBL-05 | All past orders shall stay in the order history with their internal IDs and shall not be deleted automatically. | Must | US-TBL-02 | TBD |
| REQ-TBL-06 | The Owner/Admin shall be able to view the order history. | Must | US-TBL-02 | TBD |

### Billing (BIL)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-BIL-01 | The Waiter/Cashier shall be able to see all orders of a table with their totals. | Must | US-BIL-01 | TBD |
| REQ-BIL-02 | The system shall print a bill per order or one combined bill per table. | Must | US-BIL-01 | TBD |
| REQ-BIL-03 | The default bill type shall follow the customer's choice at ordering: joined orders combined, separate orders separate. | Must | US-BIL-01 | TBD |
| REQ-BIL-04 | The employee shall be able to override the default and combine or separate bills at print time. | Must | US-BIL-01 | TBD |
| REQ-BIL-05 | A bill shall show the restaurant name and logo, table, order labels, items with quantity and price, subtotal, discount, tax, total, date and time. | Must | US-BIL-01 | TBD |
| REQ-BIL-06 | Authorized staff shall be able to apply a discount as a fixed amount or a percentage. | Must | US-BIL-02 | TBD |
| REQ-BIL-07 | A discount shall reduce the pre-tax subtotal, tax shall be recalculated on the discounted amount, and the discount shall appear on the bill. | Must | US-BIL-02 | TBD |
| REQ-BIL-08 | The system shall not accept a discount larger than the subtotal. | Must | US-BIL-02 | TBD |
| REQ-BIL-09 | Staff shall be able to mark a bill as paid and record the payment method (cash or card). | Must | US-BIL-03 | TBD |
| REQ-BIL-10 | The system shall not process online payments. Payment is collected offline. | Must | US-BIL-03 | TBD |

### Admin settings (SET)

| Requirement ID | Requirement | Priority | User Story | Test Cases |
| --- | --- | --- | --- | --- |
| REQ-SET-01 | The Owner/Admin shall be able to set the restaurant's tax rate as a percentage. | Must | US-SET-01 | TBD |
| REQ-SET-02 | The Owner/Admin shall be able to choose which roles can cancel orders. | Must | US-SET-02 | TBD |
| REQ-SET-03 | The Owner/Admin shall be able to choose which roles can remove items after an order is placed. | Must | US-SET-02 | TBD |
| REQ-SET-04 | The Owner/Admin shall be able to choose which roles can apply discounts. | Must | US-SET-02 | TBD |
| REQ-SET-05 | The Owner/Admin shall be able to grant and revoke the Super Admin's access to the restaurant's operational data. | Must | US-SET-03 | TBD |
| REQ-SET-06 | The system shall log every grant, revoke and Super Admin access with date and time. | Must | US-SET-03 | TBD |
| REQ-SET-07 | A tax rate change shall apply to new orders only, not to past bills. | Must | US-SET-01 | TBD |

## 2. Non-functional requirements

| Requirement ID | Requirement | Priority | Test Type | Related Story | Test Cases |
| --- | --- | --- | --- | --- | --- |
| REQ-NFR-SEC-01 | Passwords shall be at least 8 characters long and stored only as secure hashes, never as plain text. | Must | Security | - | TBD |
| REQ-NFR-SEC-02 | All traffic between the browser and the system shall use HTTPS. | Must | Security | - | TBD |
| REQ-NFR-SEC-03 | A staff session shall expire after 30 minutes of inactivity. | Must | Security | - | TBD |
| REQ-NFR-SEC-04 | After 5 failed login attempts, the account shall be locked for 15 minutes. | Should | Security | - | TBD |
| REQ-NFR-SEC-05 | Password reset links shall expire after 30 minutes and work only once. | Must | Security | US-AUT-02 | TBD |
| REQ-NFR-SEC-06 | Uploaded files shall be checked for allowed type and size: logos PNG/JPG up to 2 MB, dish photos JPG/PNG up to 2 MB, dish videos MP4 up to 5 MB. Other files shall be rejected. | Must | Security | - | TBD |
| REQ-NFR-SEC-07 | The system shall reject script or markup entered in text fields so it cannot run in another user's browser. | Must | Security | - | TBD |
| REQ-NFR-SEC-08 | A customer shall be able to see only the orders created in their own session. | Must | Security | - | TBD |
| REQ-NFR-SEC-09 | Error messages shall not reveal technical details, database information or other users' data. | Must | Security | - | TBD |
| REQ-NFR-ISO-01 | Every restaurant's data (menu, orders, staff, files, settings) shall be accessible only within that restaurant's workspace. | Must | Security / isolation | US-AUT-04 | TBD |
| REQ-NFR-ISO-02 | A request for another restaurant's data, using any ID, URL or API call, shall be denied and shall return no data. | Must | Security / isolation | US-AUT-04 | TBD |
| REQ-NFR-ISO-03 | Uploaded files (logos, photos, videos) shall not be reachable by users of other restaurants through direct links, unless they are part of that restaurant's public customer menu. | Must | Security / isolation | - | TBD |
| REQ-NFR-ISO-04 | A change made in one restaurant (branding, price, stock, settings) shall have no effect on any other restaurant. | Must | Security / isolation | - | TBD |
| REQ-NFR-ISO-05 | A user linked to several restaurants shall see only the selected restaurant's data at any moment. | Must | Security / isolation | US-AUT-03 | TBD |
| REQ-NFR-PRF-01 | The customer menu shall load within 3 seconds after scanning a QR code. | Must | Performance | - | TBD |
| REQ-NFR-PRF-02 | Placing an order shall show a confirmation within 3 seconds. | Must | Performance | - | TBD |
| REQ-NFR-PRF-03 | A new order shall appear on the kitchen screen within 5 seconds. | Must | Performance | - | TBD |
| REQ-NFR-PRF-04 | A status change shall reach the customer's screen within 5 seconds. | Must | Performance | - | TBD |
| REQ-NFR-PRF-05 | Dish photos shall be compressed for the customer menu so that each loads in under 2 seconds. | Should | Performance | - | TBD |
| REQ-NFR-PRF-06 | Dish videos shall load only when the customer opens the dish detail view. | Should | Performance | - | TBD |
| REQ-NFR-CMP-01 | The customer menu shall work on the latest two versions of Chrome, Safari, Edge and Firefox on phones. | Must | Compatibility | - | TBD |
| REQ-NFR-CMP-02 | The customer menu shall be usable on screens from 360 px wide with no sideways scrolling. | Must | Compatibility | - | TBD |
| REQ-NFR-CMP-03 | Staff screens (kitchen, billing, admin) shall work on tablets and desktop browsers. | Must | Compatibility | - | TBD |
| REQ-NFR-CMP-04 | Bills shall print correctly from the browser print dialog on A4 paper and on 80 mm receipt paper. | Should | Compatibility | - | TBD |
| REQ-NFR-CMP-05 | The customer menu shall not require an app download, a login or an account. | Must | Compatibility | - | TBD |
| REQ-NFR-USE-01 | A first-time customer shall be able to place an order without any instructions from staff. | Must | Usability | - | TBD |
| REQ-NFR-USE-02 | Text on the customer menu shall be readable on a phone without zooming (at least 16 px body text). | Should | Usability | - | TBD |
| REQ-NFR-USE-03 | Buttons and touch targets on the customer menu shall be at least 44 px tall. | Should | Usability | - | TBD |
| REQ-NFR-USE-04 | Validation errors shall appear next to the field and say what to fix. | Must | Usability | - | TBD |
| REQ-NFR-USE-05 | The interface shall be in English. All amounts shall be shown in Pakistani Rupees (PKR). | Must | Usability | - | TBD |
| REQ-NFR-REL-01 | A placed order shall never be lost. If saving fails, the customer shall be told and the order shall not appear to be placed. | Must | Reliability | - | TBD |
| REQ-NFR-REL-02 | If two customers order the last unit of a dish at the same time, only one order shall succeed and the other shall be told the item is unavailable. | Must | Reliability | - | TBD |
| REQ-NFR-REL-03 | The system shall keep a daily backup of all data. | Should | Reliability | - | TBD |
| REQ-NFR-REL-04 | If the internet connection drops, the customer's cart shall stay on the page and the customer shall see a clear "connection lost" message. | Should | Reliability | - | TBD |
| REQ-NFR-REL-05 | Order and bill totals shall be calculated by the server, not the phone, and shall match the amounts shown to the customer. | Must | Reliability | - | TBD |
| REQ-NFR-REL-06 | Money amounts shall be rounded to two decimal places in one consistent way across menu, cart, bill and history. | Must | Reliability | - | TBD |
| REQ-NFR-REL-07 | The MVP shall support at least 10 restaurants, with up to 50 customers ordering at the same time in one restaurant, without breaking the response times in section 3. | Should | Reliability | - | TBD |
| REQ-NFR-AUD-01 | The system shall log logins, failed logins and password resets with date and time. | Should | Audit / logging | - | TBD |
| REQ-NFR-AUD-02 | The system shall log order cancellations, item removals and discounts with the user and the time. | Must | Audit / logging | - | TBD |
| REQ-NFR-AUD-03 | The system shall log Super Admin access grants, revokes and accesses (see REQ-SET-06). | Must | Audit / logging | - | TBD |
| REQ-NFR-AUD-04 | Logs shall not contain passwords. | Must | Audit / logging | - | TBD |
| REQ-NFR-MNT-01 | The code shall be stored in the GitHub repository with a README that explains how to run the project. | Must | Process review | - | TBD |
| REQ-NFR-MNT-02 | The project shall include test data for two restaurants so that features and isolation can be tested. | Must | Process review | - | TBD |
| REQ-NFR-MNT-03 | Each release shall have release notes listing what changed. | Should | Process review | - | TBD |

## 3. User story coverage

| User Story | Title | Requirements covered |
| --- | --- | --- |
| US-PLT-01 | Create a restaurant | REQ-PLT-01, REQ-PLT-02, REQ-PLT-03 |
| US-PLT-02 | View and edit restaurants | REQ-PLT-04, REQ-PLT-07 |
| US-PLT-03 | Suspend and reactivate a restaurant | REQ-PLT-05, REQ-PLT-06 |
| US-AUT-01 | Log in and log out | REQ-AUT-01, REQ-AUT-02, REQ-AUT-04, REQ-AUT-05, REQ-AUT-08 |
| US-AUT-02 | Reset a forgotten password | REQ-AUT-03, REQ-NFR-SEC-05 |
| US-AUT-03 | Switch between my restaurants | REQ-AUT-06, REQ-NFR-ISO-05 |
| US-AUT-04 | Enforce roles and isolation | REQ-AUT-07, REQ-AUT-09, REQ-NFR-ISO-01, REQ-NFR-ISO-02 |
| US-BRD-01 | Set my restaurant's profile and branding | REQ-BRD-01, REQ-BRD-02, REQ-BRD-03, REQ-BRD-04, REQ-BRD-05 |
| US-STF-01 | Create staff | REQ-STF-01, REQ-STF-02, REQ-STF-05 |
| US-STF-02 | Edit and deactivate staff | REQ-STF-03, REQ-STF-04 |
| US-MNU-01 | Manage menu categories | REQ-MNU-01 |
| US-MNU-02 | Create and edit dishes | REQ-MNU-02, REQ-MNU-03, REQ-MNU-04 |
| US-MNU-03 | Add allergens, photo and video to a dish | REQ-MNU-05, REQ-MNU-06, REQ-MNU-07 |
| US-MNU-04 | Hide and unhide a dish | REQ-MNU-08 |
| US-MNU-05 | Change a price | REQ-MNU-09 |
| US-MNU-06 | Delete a dish | REQ-MNU-10 |
| US-DLS-01 | Manage deals | REQ-DLS-01, REQ-DLS-02, REQ-DLS-03 |
| US-DLS-02 | Track stock | REQ-DLS-04, REQ-DLS-05, REQ-DLS-06, REQ-DLS-07 |
| US-QRM-01 | Create tables and QR codes | REQ-QRM-01, REQ-QRM-03, REQ-QRM-11 |
| US-QRM-02 | Scan and browse the menu | REQ-QRM-02, REQ-QRM-04, REQ-QRM-05, REQ-QRM-10 |
| US-QRM-03 | View dish details | REQ-QRM-06 |
| US-QRM-04 | Filter and search the menu | REQ-QRM-07, REQ-QRM-08 |
| US-QRM-05 | See unavailable items | REQ-QRM-09 |
| US-ORD-01 | Build a cart | REQ-ORD-01, REQ-ORD-02 |
| US-ORD-02 | Place an order | REQ-ORD-03, REQ-ORD-04, REQ-ORD-05, REQ-ORD-10 |
| US-ORD-03 | Join or separate at a shared table | REQ-ORD-06, REQ-ORD-07, REQ-ORD-08 |
| US-ORD-04 | Add items to an active order | REQ-ORD-09, REQ-ORD-13 |
| US-ORD-05 | Track my order status | REQ-ORD-11 |
| US-ORD-06 | Request the bill | REQ-ORD-12 |
| US-ORD-07 | Cancel an order or remove an item | REQ-ORD-14 |
| US-KIT-01 | See incoming orders | REQ-KIT-01, REQ-KIT-02, REQ-KIT-05 |
| US-KIT-02 | Update order status | REQ-KIT-03, REQ-KIT-04, REQ-KIT-06 |
| US-TBL-01 | Track tables and reset after cleaning | REQ-TBL-01, REQ-TBL-02, REQ-TBL-03, REQ-TBL-04 |
| US-TBL-02 | Keep order history | REQ-TBL-05, REQ-TBL-06 |
| US-BIL-01 | View and print bills | REQ-BIL-01, REQ-BIL-02, REQ-BIL-03, REQ-BIL-04, REQ-BIL-05 |
| US-BIL-02 | Apply a discount | REQ-BIL-06, REQ-BIL-07, REQ-BIL-08 |
| US-BIL-03 | Mark a bill as paid | REQ-BIL-09, REQ-BIL-10 |
| US-SET-01 | Set the tax rate | REQ-SET-01, REQ-SET-07 |
| US-SET-02 | Choose who can cancel, remove and discount | REQ-SET-02, REQ-SET-03, REQ-SET-04 |
| US-SET-03 | Control Super Admin access to my data | REQ-SET-05, REQ-SET-06 |

## 4. How to keep this matrix current

- When a **test case** is written, add its ID to the Test Cases column of every requirement it checks.
- When a **requirement** changes, update its story and its test cases, and note the change in the decisions log.
- When a **bug** is found, record which test case found it, so the chain reads requirement, story, test case, bug.
- Before sign-off, no requirement marked **Must** should have "TBD" in the Test Cases column.

## 5. Cycles 1–1.2 Super Admin v2 & Subscription Lifecycle Traceability (Verified)

| Requirement ID | Feature / Change Request | Automated / Manual Test Cases | Status |
| --- | --- | --- | --- |
| REQ-PLT-12..16 | Currency search, `*` markers, archive/unique slug, KPI cleanup, inactive default (`CR-001`–`CR-005`) | TC-PLT-001..012 | Pass |
| REQ-PLT-17 | IANA `timezone`, `country`, `taxId`, ownership transfer, GDPR export, slug-confirmed purge (`CR-012`) | TC-SA2-007, TC-SA2-008 | Pass |
| REQ-PLT-18 | Server-side pagination/sorting & bulk actions (`CR-013`) | TC-SA2-009, TC-SA2-010 | Pass |
| REQ-PLN-01..05 | Custom subscription plan CRUD (`CR-007`) | TC-PLN-001..005 | Pass |
| REQ-PLN-06..07 | Feature flags, subscriber count, delete `409` guard, **Migrate & Delete**, `planHistory` (`CR-014`) | TC-SA2-004 | Pass |
| REQ-INV-01..04 | Status modal → plan, discount `%`, due/pending, print/PDF/share (`CR-006`) | TC-INV-001..008 | Pass |
| REQ-INV-05..06 | Partial payments, ledger, refund/void, `taxId`, FX normalization & KPIs (`CR-015`) | TC-SA2-001, TC-SA2-002 | Pass |
| REQ-SUB-01..06 | Timezone-aware 3-day reminder, 1-day grace, auto-deactivate, `InactiveAccountScreen`, renewal, grace extension (`CR-011`) | TC-SUB-001..009, TC-SA2-003 | Pass |
| REQ-SUP-01..03 | Support info directory (`CR-008`) | TC-SUP-001..004 | Pass |
| REQ-SUP-04..05 | Inbound support tickets queue & private internal notes (`CR-018`) | TC-SA2-011, TC-SA2-012 | Pass |
| REQ-AUD-01..02 | Searchable audit log & formula-safe CSV export (`CR-016`) | TC-SA2-005 | Pass |
| REQ-IMP-01..02 | Impersonation `read_only` vs `write` + backend `403` enforcement (`CR-017`) | TC-SA2-006 | Pass |
| REQ-ANN-01 | Targeted & scheduled announcements (`CR-019`) | TC-SA2-013 | Pass |
| REQ-SET-08..09 | Super Admin profile, password change & forgot password (`CR-009`) | TC-SET-001..005 | Pass |
| REQ-NFR-ACC-01 | Modal `Escape` handling & ARIA accessibility (`CR-020`) | TC-SA2-014 | Ready |
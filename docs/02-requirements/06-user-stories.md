# DTOS User Stories and Acceptance Criteria

**Milestone:** 02 - Requirements Analysis
**Version:** 0.1 (first version, kept simple)
**Related:** [Functional Requirements](04-functional-requirements.md), [Non-Functional Requirements](05-non-functional-requirements.md), [Roles and Permissions](02-roles-and-permissions.md)

## How to read this document

- A user story says who needs what and why: *As a [role], I want [goal], so that [benefit].*
- Acceptance criteria use **Given / When / Then**. Each one becomes at least one test case later.
- **Covers** lists the requirement IDs the story satisfies. Every functional requirement is covered by at least one story.
- Each story includes at least one negative case (what must NOT happen).
- Story IDs use the form `US-<MODULE>-<NUMBER>`.

---

## 1. Platform administration

### US-PLT-01 Create a restaurant
**As a** Super Admin, **I want** to create a restaurant account and assign its owner, **so that** a new restaurant can start using its own workspace.
**Covers:** REQ-PLT-01, REQ-PLT-02, REQ-PLT-03

1. **Given** I am logged in as Super Admin, **when** I enter a restaurant name, contact details and an owner email and save, **then** the restaurant is created with its own empty workspace.
2. **Given** the owner email does not exist yet, **when** I save the restaurant, **then** an Owner/Admin account is created and linked to it.
3. **Given** the owner email already exists, **when** I save the restaurant, **then** the existing account is linked to the new restaurant.
4. **Given** the name or owner email is empty, **when** I save, **then** the restaurant is not created and the missing field is highlighted.

### US-PLT-02 View and edit restaurants
**As a** Super Admin, **I want** to see all restaurants and edit their details, **so that** I can keep platform records correct.
**Covers:** REQ-PLT-04, REQ-PLT-07

1. **Given** several restaurants exist, **when** I open the restaurant list, **then** I see every restaurant with its status (Active or Suspended).
2. **Given** I open a restaurant, **when** I change its contact details and save, **then** the new details show in the list.
3. **Given** I am an Owner/Admin, **when** I try to open the platform restaurant list, **then** access is denied.

### US-PLT-03 Suspend and reactivate a restaurant
**As a** Super Admin, **I want** to suspend and reactivate a restaurant, **so that** I can stop access, for example for unpaid service.
**Covers:** REQ-PLT-05, REQ-PLT-06

1. **Given** a restaurant is Active, **when** I suspend it, **then** its status becomes Suspended.
2. **Given** a restaurant is Suspended, **when** its staff try to log in, **then** login is refused.
3. **Given** a restaurant is Suspended, **when** a customer scans one of its QR codes, **then** an "unavailable" message is shown instead of the menu.
4. **Given** a restaurant is Suspended, **when** I reactivate it, **then** staff can log in again and the menu works, with all earlier data intact.

---

## 2. Authentication and access

### US-AUT-01 Log in and log out
**As a** staff member, Owner/Admin or Super Admin, **I want** to log in and out, **so that** only I can use my account.
**Covers:** REQ-AUT-01, REQ-AUT-02, REQ-AUT-04, REQ-AUT-05, REQ-AUT-08

1. **Given** valid credentials, **when** I log in, **then** I land on the screen for my role (Kitchen sees orders, Waiter sees tables, Owner sees the admin panel, Super Admin sees restaurants).
2. **Given** a wrong email or a wrong password, **when** I log in, **then** I see one generic "invalid email or password" message that does not say which was wrong.
3. **Given** my account is deactivated, **when** I log in with correct credentials, **then** login is refused.
4. **Given** I am logged in, **when** I log out, **then** my session ends and going back in the browser does not show private screens.

### US-AUT-02 Reset a forgotten password
**As a** user, **I want** to reset my password by email, **so that** I can get back in if I forget it.
**Covers:** REQ-AUT-03 (also REQ-NFR-SEC-05)

1. **Given** I request a reset for my email, **when** I open the emailed link, **then** I can set a new password and log in with it.
2. **Given** I already used the link once, **when** I open it again, **then** it is rejected.
3. **Given** the link is older than 30 minutes, **when** I open it, **then** it is rejected.

### US-AUT-03 Switch between my restaurants
**As an** Owner of several restaurants, **I want** to switch between them, **so that** I can manage each one without mixing data.
**Covers:** REQ-AUT-06 (also REQ-NFR-ISO-05)

1. **Given** my account is linked to two restaurants, **when** I log in, **then** I can choose which one to open.
2. **Given** I selected Restaurant A, **when** I view the menu and orders, **then** I see only Restaurant A's data.
3. **Given** I switch to Restaurant B, **when** I view the menu, **then** I see only Restaurant B's data and nothing from A.

### US-AUT-04 Enforce roles and isolation
**As the** platform owner, **I want** the system to enforce roles and keep restaurants apart, **so that** users cannot see or change what they should not.
**Covers:** REQ-AUT-07, REQ-AUT-09 (also REQ-NFR-ISO-01, REQ-NFR-ISO-02)

1. **Given** I am Kitchen staff, **when** I open the dish editing URL directly, **then** I get "access denied".
2. **Given** I am an Owner of Restaurant A, **when** I change an ID or URL to open Restaurant B's order, **then** access is denied and no data is returned.
3. **Given** I am a Waiter, **when** I call an Owner-only action directly (for example, change a price), **then** the server refuses it even though the screen is not shown to me.

---

## 3. White-label branding

### US-BRD-01 Set my restaurant's profile and branding
**As an** Owner/Admin, **I want** to set my restaurant's details, logo and colors, **so that** the system looks like my brand.
**Covers:** REQ-BRD-01, REQ-BRD-02, REQ-BRD-03, REQ-BRD-04, REQ-BRD-05

1. **Given** I am Owner/Admin, **when** I edit the name, address and phone and save, **then** the new details show on the customer menu and bills.
2. **Given** I upload a PNG or JPG logo up to 2 MB, **when** I save, **then** the logo shows on the customer menu, staff screens and printed bills.
3. **Given** I choose a primary and a secondary color, **when** I save, **then** both colors appear on the customer menu and staff screens.
4. **Given** I upload a file that is not PNG/JPG or is larger than 2 MB, **when** I save, **then** it is rejected with a clear message.
5. **Given** I change my branding, **when** another restaurant's menu is opened, **then** it is unchanged.

---

## 4. Staff management

### US-STF-01 Create staff
**As an** Owner/Admin, **I want** to create staff accounts with a role, **so that** my team can use the system.
**Covers:** REQ-STF-01, REQ-STF-02, REQ-STF-05

1. **Given** I am Owner/Admin, **when** I enter a name, email and role (Waiter/Cashier or Kitchen) and save, **then** the staff account is created.
2. **Given** a Kitchen account exists, **when** that person logs in, **then** they see only kitchen screens.
3. **Given** I am creating a staff account, **when** I try to give it two roles, **then** the system allows only one.
4. **Given** the email is already used by staff in this restaurant, **when** I save, **then** it is rejected.

### US-STF-02 Edit and deactivate staff
**As an** Owner/Admin, **I want** to edit, deactivate and reactivate staff, **so that** access matches who works here now.
**Covers:** REQ-STF-03, REQ-STF-04

1. **Given** a staff account, **when** I change its role and save, **then** the person gets the new role's screens at next login.
2. **Given** a staff member leaves, **when** I deactivate the account, **then** they cannot log in and their past records stay.
3. **Given** a deactivated account, **when** I reactivate it, **then** the person can log in again.
4. **Given** the staff list, **when** I look for a delete option, **then** there is none, only deactivate.

---

## 5. Menu management

### US-MNU-01 Manage menu categories
**As an** Owner/Admin, **I want** to create and manage categories, **so that** dishes are organized for customers.
**Covers:** REQ-MNU-01

1. **Given** I am Owner/Admin, **when** I create a category called "Drinks", **then** it can be chosen for dishes and shows on the customer menu.
2. **Given** a category exists, **when** I rename or delete it, **then** the menu updates.
3. **Given** a category still contains dishes, **when** I delete it, **then** the system warns me and does not leave dishes without a category.

### US-MNU-02 Create and edit dishes
**As an** Owner/Admin, **I want** to add and edit dishes with prices, **so that** the menu is accurate.
**Covers:** REQ-MNU-02, REQ-MNU-03, REQ-MNU-04

1. **Given** I enter a name, description, category, pre-tax price and ingredients, **when** I save, **then** the dish appears on the menu.
2. **Given** the restaurant tax rate is 10% and the pre-tax price is 100, **when** I save, **then** the menu shows 100 pre-tax and 110 post-tax.
3. **Given** the name is empty, **when** I save, **then** the dish is not created.
4. **Given** the price is 0, negative or not a number, **when** I save, **then** the dish is not created.

### US-MNU-03 Add allergens, photo and video to a dish
**As an** Owner/Admin, **I want** to tag allergens and add a photo and video, **so that** customers can choose safely and appealingly.
**Covers:** REQ-MNU-05, REQ-MNU-06, REQ-MNU-07

1. **Given** a dish, **when** I tag "Nuts" and "Dairy" and save, **then** the dish detail view shows both allergens.
2. **Given** a dish, **when** I upload one photo, **then** the photo shows on the dish detail view.
3. **Given** a dish, **when** I upload an MP4 of 5 MB or less, **then** the video plays on the dish detail view.
4. **Given** a video larger than 5 MB, **when** I upload it, **then** it is rejected with a clear message.

### US-MNU-04 Hide and unhide a dish
**As an** Owner/Admin, **I want** to hide a dish without deleting it, **so that** I can bring it back later with all its data.
**Covers:** REQ-MNU-08

1. **Given** a visible dish, **when** I hide it, **then** it disappears from the customer menu.
2. **Given** a hidden dish, **when** I unhide it, **then** it returns to the menu with its photo, video, price and allergens unchanged.

### US-MNU-05 Change a price
**As an** Owner/Admin, **I want** price changes to show at once, **so that** customers always see current prices.
**Covers:** REQ-MNU-09

1. **Given** a customer has the menu open, **when** I change a price and the customer reloads the menu, **then** the new price shows.
2. **Given** an order was placed earlier at the old price, **when** the price changes, **then** that order keeps its original price.

### US-MNU-06 Delete a dish
**As an** Owner/Admin, **I want** to delete a dish, **so that** it is removed for good, without damaging past records.
**Covers:** REQ-MNU-10

1. **Given** a dish, **when** I delete it, **then** it no longer appears on the menu.
2. **Given** the dish appears in past orders, **when** I open those orders or bills, **then** the dish name and price still show.

---

## 6. Deals and stock

### US-DLS-01 Manage deals
**As an** Owner/Admin, **I want** to create combos and deals separately from dishes, **so that** I can run promotions without changing the core menu.
**Covers:** REQ-DLS-01, REQ-DLS-02, REQ-DLS-03

1. **Given** I select several dishes, **when** I save a deal with a name and price, **then** the deal shows on the customer menu and the dishes are unchanged.
2. **Given** a deal, **when** I hide it, **then** it disappears from the menu and returns when unhidden.
3. **Given** a dish in a deal is out of stock, **when** a customer views the deal, **then** it shows as unavailable.

### US-DLS-02 Track stock
**As an** Owner/Admin, **I want** to set stock per dish, **so that** sold-out dishes cannot be ordered.
**Covers:** REQ-DLS-04, REQ-DLS-05, REQ-DLS-06, REQ-DLS-07

1. **Given** a dish with stock 5, **when** a customer places an order for 2, **then** stock becomes 3.
2. **Given** a dish with stock 1, **when** an order for 1 is placed, **then** stock becomes 0 and the dish shows as unavailable.
3. **Given** a dish with no stock value, **when** customers order it, **then** it is always available.
4. **Given** a dish at stock 0, **when** I set stock to 10, **then** it becomes available again, unless it is hidden.

---

## 7. QR digital menu

### US-QRM-01 Create tables and QR codes
**As an** Owner/Admin, **I want** a printable QR code for each table, **so that** diners can reach the menu from their seat.
**Covers:** REQ-QRM-01, REQ-QRM-03, REQ-QRM-11

1. **Given** I add Table 4, **when** I open its QR code, **then** I can print it.
2. **Given** Table 4 is cleaned and reset, **when** I open its QR code again, **then** it is exactly the same code.
3. **Given** a QR code with a changed or unknown identifier, **when** a customer scans it, **then** an error message is shown and no menu or order screen opens.

### US-QRM-02 Scan and browse the menu
**As a** customer, **I want** to scan the QR code and see the menu, **so that** I do not need an app or a paper menu.
**Covers:** REQ-QRM-02, REQ-QRM-04, REQ-QRM-05, REQ-QRM-10

1. **Given** I scan the QR code at Table 4, **when** the page opens in my phone browser, **then** I see the restaurant's branded menu for Table 4 without installing anything or logging in.
2. **Given** I scan the same code twice, **when** each scan opens, **then** each gets a different session ID in the background.
3. **Given** the menu, **when** I look at any dish or deal, **then** I see both the pre-tax and the post-tax price.
4. **Given** a dish is hidden, **when** I browse the menu, **then** it is not shown.

### US-QRM-03 View dish details
**As a** customer, **I want** to see a dish's photo, video, ingredients and allergens, **so that** I can decide what to order.
**Covers:** REQ-QRM-06

1. **Given** a dish with photo, video, ingredients and allergens, **when** I open it, **then** I see all four.
2. **Given** a dish with no video, **when** I open it, **then** the photo and details show and no empty video box appears.

### US-QRM-04 Filter and search the menu
**As a** customer with an allergy, **I want** to filter by allergens and search by name, **so that** I find safe dishes quickly.
**Covers:** REQ-QRM-07, REQ-QRM-08

1. **Given** I select the allergen "Nuts", **when** the filter applies, **then** dishes tagged with Nuts are hidden.
2. **Given** I select "Nuts" and "Dairy", **when** the filter applies, **then** dishes with either allergen are hidden.
3. **Given** I clear the filter, **when** the menu refreshes, **then** all dishes show again.
4. **Given** I type part of a dish name, **when** I search, **then** matching dishes show.

### US-QRM-05 See unavailable items
**As a** customer, **I want** unavailable items clearly marked, **so that** I do not order something the kitchen cannot make.
**Covers:** REQ-QRM-09

1. **Given** a dish has stock 0, **when** I view the menu, **then** it is greyed out and marked unavailable.
2. **Given** an unavailable dish, **when** I try to add it to the cart, **then** it cannot be added.

---

## 8. Customer ordering

### US-ORD-01 Build a cart
**As a** customer, **I want** to add items to a cart and change them, **so that** I can prepare my order.
**Covers:** REQ-ORD-01, REQ-ORD-02

1. **Given** I add two dishes, **when** I open the cart, **then** I see both with quantities, the subtotal, the tax and the total.
2. **Given** an item in my cart, **when** I change its quantity or remove it, **then** the totals update.
3. **Given** an empty cart, **when** I try to place an order, **then** it is not possible.

### US-ORD-02 Place an order
**As a** customer, **I want** to place my order from my phone, **so that** I do not need to wait for a waiter.
**Covers:** REQ-ORD-03, REQ-ORD-04, REQ-ORD-05, REQ-ORD-10

1. **Given** items in my cart at Table 4 with no active order, **when** I place the order, **then** it is sent to the kitchen with the status Pending and the label "Table 4 - Order 1".
2. **Given** I placed an order, **when** I look at the order screen, **then** I see the label but no internal ID.
3. **Given** an item in my cart ran out while I was browsing, **when** I place the order, **then** the item is flagged and the order is blocked until I remove it.

### US-ORD-03 Join or separate at a shared table
**As a** customer at a shared table, **I want** to join the existing order or start my own, **so that** my group orders together or splits the bill.
**Covers:** REQ-ORD-06, REQ-ORD-07, REQ-ORD-08

1. **Given** Table 4 has an active order, **when** I scan its QR code, **then** I am asked to join the existing order or start a separate one.
2. **Given** I choose to join, **when** I place my items, **then** they are added to the existing order and no new order is created.
3. **Given** I choose a separate order, **when** I place it, **then** a new order "Table 4 - Order 2" is created.
4. **Given** Table 4 has no active order, **when** I scan, **then** I am not asked and go straight to the menu.

### US-ORD-04 Add items to an active order
**As a** customer, **I want** to add items after ordering, **so that** I can get dessert later without a new order.
**Covers:** REQ-ORD-09, REQ-ORD-13

1. **Given** my order is Pending or Making, **when** I add a dish, **then** it is added to the same order and not a new one.
2. **Given** I added a dish, **when** the kitchen looks at the order, **then** the new dish is shown as a new item.
3. **Given** my order is paid and closed, **when** I try to add items, **then** I cannot and I am offered a new order.

### US-ORD-05 Track my order status
**As a** customer, **I want** to see my order's status, **so that** I know when my food is coming.
**Covers:** REQ-ORD-11

1. **Given** my order is placed, **when** the kitchen sets it to Making, **then** my screen shows Making within 5 seconds, without refreshing.
2. **Given** the kitchen sets it to Completed, **when** my screen updates, **then** it shows Completed.

### US-ORD-06 Request the bill
**As a** customer, **I want** to request the bill, **so that** I can pay and leave without chasing staff.
**Covers:** REQ-ORD-12

1. **Given** my order is placed, **when** I tap "Request bill", **then** the Waiter/Cashier is notified with my table number.
2. **Given** I requested the bill, **when** I look at my screen, **then** I see that the request was sent.

### US-ORD-07 Cancel an order or remove an item
**As an** Owner/Admin or an allowed staff member, **I want** to cancel an order or remove an item after it is placed, **so that** I can fix mistakes.
**Covers:** REQ-ORD-14

1. **Given** the Owner enabled cancellation for Waiter/Cashier, **when** a Waiter cancels an order, **then** the order is cancelled and the action is logged.
2. **Given** the Owner did not enable cancellation for Waiter/Cashier, **when** a Waiter tries to cancel, **then** the action is refused.
3. **Given** I am a customer, **when** I look for a way to cancel or remove an item after placing, **then** there is none.

---

## 9. Kitchen order management

### US-KIT-01 See incoming orders
**As** kitchen staff, **I want** to see orders as they arrive, **so that** I know what to cook and for which table.
**Covers:** REQ-KIT-01, REQ-KIT-02, REQ-KIT-05

1. **Given** the kitchen screen is open, **when** a customer places an order, **then** it appears within 5 seconds without a refresh.
2. **Given** several active orders, **when** I look at the list, **then** each shows table number, order label, items, quantities and time placed, oldest first.
3. **Given** a customer added items to an existing order, **when** I look at it, **then** the added items are highlighted as new.

### US-KIT-02 Update order status
**As** kitchen staff, **I want** to update the status, **so that** customers and cashiers stay informed.
**Covers:** REQ-KIT-03, REQ-KIT-04, REQ-KIT-06

1. **Given** a Pending order, **when** I tap start, **then** it becomes Making, and the customer and Waiter see this.
2. **Given** a Making order, **when** I tap complete, **then** it becomes Completed.
3. **Given** a Pending order, **when** I try to jump straight to Completed, **then** it is not allowed.
4. **Given** a Completed, unpaid order, **when** the customer adds items, **then** the order returns to Pending.

---

## 10. Table and order management

### US-TBL-01 Track tables and reset after cleaning
**As a** Waiter, **I want** to see table status and reset a table after cleaning, **so that** the next customers start fresh.
**Covers:** REQ-TBL-01, REQ-TBL-02, REQ-TBL-03, REQ-TBL-04

1. **Given** a table with an active order, **when** I view tables, **then** it shows Occupied; tables without orders show Free.
2. **Given** all orders at the table are paid, **when** I mark the table cleaned, **then** it becomes Free.
3. **Given** an order at the table is not paid, **when** I try to mark it cleaned, **then** the system refuses and says why.
4. **Given** a table was reset, **when** a new customer orders, **then** the order is "Order 1" with a new internal ID.

### US-TBL-02 Keep order history
**As an** Owner/Admin, **I want** a full order history, **so that** I can look back at any order.
**Covers:** REQ-TBL-05, REQ-TBL-06

1. **Given** a table was reset, **when** I open the order history, **then** the earlier orders are still there with their internal IDs.
2. **Given** I am Kitchen staff, **when** I try to open the order history, **then** access is denied.
3. **Given** time passes, **when** I check old orders, **then** none were deleted automatically.

---

## 11. Billing

### US-BIL-01 View and print bills
**As a** Waiter/Cashier, **I want** to print a bill per order or per table, **so that** payment is quick and correct.
**Covers:** REQ-BIL-01, REQ-BIL-02, REQ-BIL-03, REQ-BIL-04, REQ-BIL-05

1. **Given** a table with orders, **when** I open its bill screen, **then** I see all its orders with totals.
2. **Given** two guests joined one order, **when** I print, **then** the default is one combined bill.
3. **Given** two guests placed separate orders, **when** I print, **then** the default is separate bills.
4. **Given** the default bill type, **when** I choose the opposite at print time, **then** the bill is printed that way.
5. **Given** a printed bill, **when** I read it, **then** it shows the restaurant name and logo, table, order labels, items with quantity and price, subtotal, discount, tax, total, date and time.

### US-BIL-02 Apply a discount
**As an** allowed Waiter/Cashier or Owner, **I want** to apply a discount at billing, **so that** I can honor promotions on the spot.
**Covers:** REQ-BIL-06, REQ-BIL-07, REQ-BIL-08

1. **Given** a subtotal of 1000 and tax rate of 10%, **when** I apply a 10% discount, **then** the subtotal becomes 900, the tax 90 and the total 990.
2. **Given** a fixed discount of 100 on a subtotal of 1000, **when** I apply it, **then** the result is the same as above.
3. **Given** a discount larger than the subtotal, **when** I apply it, **then** it is rejected.
4. **Given** the Owner did not allow my role to apply discounts, **when** I look for the discount option, **then** it is not available.
5. **Given** a discount was applied, **when** the bill prints, **then** the discount is shown on it.

### US-BIL-03 Mark a bill as paid
**As a** Waiter/Cashier, **I want** to record payment, **so that** the table can be closed and reset.
**Covers:** REQ-BIL-09, REQ-BIL-10

1. **Given** a customer paid in cash or by card machine, **when** I mark the bill as paid and pick the method, **then** the bill is recorded as paid.
2. **Given** a paid bill, **when** I mark the table cleaned, **then** it is allowed.
3. **Given** the customer screen, **when** the customer looks for online payment, **then** there is none.

---

## 12. Admin settings

### US-SET-01 Set the tax rate
**As an** Owner/Admin, **I want** to set my tax rate, **so that** post-tax prices and bills are correct.
**Covers:** REQ-SET-01, REQ-SET-07

1. **Given** I set the tax rate to 15%, **when** I save, **then** menu post-tax prices update to 15%.
2. **Given** an order was placed at 10%, **when** I change the rate to 15%, **then** the earlier bill still uses 10%.
3. **Given** I enter a negative rate or text, **when** I save, **then** it is rejected.

### US-SET-02 Choose who can cancel, remove and discount
**As an** Owner/Admin, **I want** to choose which roles can cancel orders, remove items and apply discounts, **so that** I control risk in my business.
**Covers:** REQ-SET-02, REQ-SET-03, REQ-SET-04

1. **Given** I switch on "Waiter/Cashier can cancel orders", **when** a Waiter opens an order, **then** the cancel action is available.
2. **Given** I switch it off, **when** a Waiter opens an order, **then** the cancel action is not available.
3. **Given** the same on/off choice for removing items and for discounts, **when** each is changed, **then** it works the same way independently.
4. **Given** I am Waiter/Cashier, **when** I look for the settings screen, **then** I cannot open it.

### US-SET-03 Control Super Admin access to my data
**As an** Owner/Admin, **I want** to decide whether the Super Admin can see my restaurant's data, **so that** my business information stays private.
**Covers:** REQ-SET-05, REQ-SET-06

1. **Given** I have not granted access, **when** the Super Admin tries to open my orders or menu, **then** access is denied.
2. **Given** I grant access, **when** the Super Admin opens my data, **then** it is allowed and the access is logged with date and time.
3. **Given** I revoke access, **when** the Super Admin tries again, **then** access is denied.
4. **Given** I grant and revoke access, **when** I view the log, **then** both actions are recorded with date and time.

---

## 13. Summary

| Module | Stories |
| --- | --- |
| Platform administration | 3 |
| Authentication and access | 4 |
| White-label branding | 1 |
| Staff management | 2 |
| Menu management | 6 |
| Deals and stock | 2 |
| QR digital menu | 5 |
| Customer ordering | 7 |
| Kitchen order management | 2 |
| Table and order management | 2 |
| Billing | 3 |
| Admin settings | 3 |
| **Total** | **40** |

## 14. Next document

- `07-traceability-matrix.md`: requirement to story to test case.
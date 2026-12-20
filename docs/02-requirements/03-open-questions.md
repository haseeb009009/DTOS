# DTOS Open Questions and Decisions Log

**Milestone:** 02 - Requirements Analysis
**Version:** 0.3
**Status:** All questions closed. Items marked "Default" were set to keep the first version simple and can be changed.

## 1. Decisions

| # | Question | Decision | Impact on requirements | Status |
| --- | --- | --- | --- | --- |
| 1 | Can the Owner/Admin also perform Waiter/Cashier tasks? | **Yes.** | Owner/Admin includes the Waiter/Cashier permission set. | Decided |
| 2 | Can a Super Admin view a restaurant's operational data for support? | **Yes, only with permission granted by the restaurant's Owner/Admin.** | Access is off by default, granted and revoked by the Owner/Admin, and logged. | Decided |
| 3 | Can one person own more than one restaurant? | **Yes.** | One account can link to several restaurants; a restaurant switcher is needed; all data stays scoped to the selected restaurant. | Decided |
| 4 | Can a staff member hold two roles? | **No for the MVP.** May be added later. | One role per staff account. | Decided |
| 5 | Is the table QR code static or regenerated on reset? | **Static.** Each scan gets a new background session ID. | One permanent QR code per table; session ID per scan. | Decided |
| 6 | Who can cancel an order or remove an item after it is placed? | **Functionality is included; the Owner/Admin controls access through admin settings.** | Cancellation and item removal are per-restaurant role settings. | Decided |
| 7 | Prices shown to the customer? | **Both pre-tax and post-tax.** Discounts through vouchers or cards are wanted. | Both prices shown for every item; a simple discount feature at billing (see F1). | Decided |
| 8 | How many days of order history are kept? | **Default: kept indefinitely in the MVP.** No automatic deletion. | Order history is never auto-deleted. A retention setting can come later. | Default |

## 2. Follow-up questions

| # | Question | Decision | Status |
| --- | --- | --- | --- |
| F1 | Are vouchers and card discounts part of the MVP? | **Default: simple discount only.** Authorized staff enter a fixed amount or a percentage at billing. Voucher codes and card-linked discounts are a later phase. | Default |
| F2 | Does a discount reduce the price before tax, or the tax itself? | **Default: the discount reduces the pre-tax subtotal and tax is recalculated on the discounted amount.** Confirm local tax rules before launch. | Default |
| F3 | Which settings can an Owner/Admin control? | **MVP settings:** who can cancel orders, who can remove items after placing, who can apply discounts, the tax rate, and whether the Super Admin may access restaurant data. | Decided |

## 3. Assumption to confirm

- When a customer adds items to an order that is already Completed but not yet paid, the order returns to **Pending** until the new items are prepared.

## 4. Later phases (not in the MVP)

- Voucher codes and card-linked discounts
- A staff member holding two roles
- Configurable order history retention
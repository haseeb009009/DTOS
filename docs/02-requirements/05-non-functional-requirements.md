# DTOS Non-Functional Requirements

**Milestone:** 02 - Requirements Analysis
**Version:** 0.1 (first version, kept simple)
**Related:** [Functional Requirements](04-functional-requirements.md), [MVP Scope](01-mvp-scope.md)

## How to read this document

Functional requirements say **what** the system does. Non-functional requirements say **how well** it does it: how secure, how fast, on which devices, how reliable.

- IDs use the form `REQ-NFR-<AREA>-<NUMBER>`.
- Every requirement has a number or a clear pass/fail check so it can be tested.
- The numbers are **proposed targets** for the MVP and can be adjusted.

| Area code | Area |
| --- | --- |
| SEC | Security |
| ISO | Tenant isolation |
| PRF | Performance |
| CMP | Compatibility |
| USE | Usability |
| REL | Reliability and data |
| AUD | Auditability |
| MNT | Maintainability |

## 1. Security (SEC)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-SEC-01 | Passwords shall be at least 8 characters long and stored only as secure hashes, never as plain text. | Must |
| REQ-NFR-SEC-02 | All traffic between the browser and the system shall use HTTPS. | Must |
| REQ-NFR-SEC-03 | A staff session shall expire after 30 minutes of inactivity. | Must |
| REQ-NFR-SEC-04 | After 5 failed login attempts, the account shall be locked for 15 minutes. | Should |
| REQ-NFR-SEC-05 | Password reset links shall expire after 30 minutes and work only once. | Must |
| REQ-NFR-SEC-06 | Uploaded files shall be checked for allowed type and size: logos PNG/JPG up to 2 MB, dish photos JPG/PNG up to 2 MB, dish videos MP4 up to 5 MB. Other files shall be rejected. | Must |
| REQ-NFR-SEC-07 | The system shall reject script or markup entered in text fields so it cannot run in another user's browser. | Must |
| REQ-NFR-SEC-08 | A customer shall be able to see only the orders created in their own session. | Must |
| REQ-NFR-SEC-09 | Error messages shall not reveal technical details, database information or other users' data. | Must |

## 2. Tenant isolation (ISO)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-ISO-01 | Every restaurant's data (menu, orders, staff, files, settings) shall be accessible only within that restaurant's workspace. | Must |
| REQ-NFR-ISO-02 | A request for another restaurant's data, using any ID, URL or API call, shall be denied and shall return no data. | Must |
| REQ-NFR-ISO-03 | Uploaded files (logos, photos, videos) shall not be reachable by users of other restaurants through direct links, unless they are part of that restaurant's public customer menu. | Must |
| REQ-NFR-ISO-04 | A change made in one restaurant (branding, price, stock, settings) shall have no effect on any other restaurant. | Must |
| REQ-NFR-ISO-05 | A user linked to several restaurants shall see only the selected restaurant's data at any moment. | Must |

## 3. Performance (PRF)

Targets assume a normal mobile connection (4G) and the MVP load in section 7.

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-PRF-01 | The customer menu shall load within 3 seconds after scanning a QR code. | Must |
| REQ-NFR-PRF-02 | Placing an order shall show a confirmation within 3 seconds. | Must |
| REQ-NFR-PRF-03 | A new order shall appear on the kitchen screen within 5 seconds. | Must |
| REQ-NFR-PRF-04 | A status change shall reach the customer's screen within 5 seconds. | Must |
| REQ-NFR-PRF-05 | Dish photos shall be compressed for the customer menu so that each loads in under 2 seconds. | Should |
| REQ-NFR-PRF-06 | Dish videos shall load only when the customer opens the dish detail view. | Should |

## 4. Compatibility (CMP)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-CMP-01 | The customer menu shall work on the latest two versions of Chrome, Safari, Edge and Firefox on phones. | Must |
| REQ-NFR-CMP-02 | The customer menu shall be usable on screens from 360 px wide with no sideways scrolling. | Must |
| REQ-NFR-CMP-03 | Staff screens (kitchen, billing, admin) shall work on tablets and desktop browsers. | Must |
| REQ-NFR-CMP-04 | Bills shall print correctly from the browser print dialog on A4 paper and on 80 mm receipt paper. | Should |
| REQ-NFR-CMP-05 | The customer menu shall not require an app download, a login or an account. | Must |

## 5. Usability (USE)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-USE-01 | A first-time customer shall be able to place an order without any instructions from staff. | Must |
| REQ-NFR-USE-02 | Text on the customer menu shall be readable on a phone without zooming (at least 16 px body text). | Should |
| REQ-NFR-USE-03 | Buttons and touch targets on the customer menu shall be at least 44 px tall. | Should |
| REQ-NFR-USE-04 | Validation errors shall appear next to the field and say what to fix. | Must |
| REQ-NFR-USE-05 | The interface shall be in English. All amounts shall be shown in Pakistani Rupees (PKR). | Must |

## 6. Reliability and data (REL)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-REL-01 | A placed order shall never be lost. If saving fails, the customer shall be told and the order shall not appear to be placed. | Must |
| REQ-NFR-REL-02 | If two customers order the last unit of a dish at the same time, only one order shall succeed and the other shall be told the item is unavailable. | Must |
| REQ-NFR-REL-03 | The system shall keep a daily backup of all data. | Should |
| REQ-NFR-REL-04 | If the internet connection drops, the customer's cart shall stay on the page and the customer shall see a clear "connection lost" message. | Should |
| REQ-NFR-REL-05 | Order and bill totals shall be calculated by the server, not the phone, and shall match the amounts shown to the customer. | Must |
| REQ-NFR-REL-06 | Money amounts shall be rounded to two decimal places in one consistent way across menu, cart, bill and history. | Must |

## 7. Capacity for the MVP

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-REL-07 | The MVP shall support at least 10 restaurants, with up to 50 customers ordering at the same time in one restaurant, without breaking the response times in section 3. | Should |

## 8. Auditability (AUD)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-AUD-01 | The system shall log logins, failed logins and password resets with date and time. | Should |
| REQ-NFR-AUD-02 | The system shall log order cancellations, item removals and discounts with the user and the time. | Must |
| REQ-NFR-AUD-03 | The system shall log Super Admin access grants, revokes and accesses (see REQ-SET-06). | Must |
| REQ-NFR-AUD-04 | Logs shall not contain passwords. | Must |

## 9. Maintainability (MNT)

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-NFR-MNT-01 | The code shall be stored in the GitHub repository with a README that explains how to run the project. | Must |
| REQ-NFR-MNT-02 | The project shall include test data for two restaurants so that features and isolation can be tested. | Must |
| REQ-NFR-MNT-03 | Each release shall have release notes listing what changed. | Should |

## 10. Summary

| Area | Count |
| --- | --- |
| Security | 9 |
| Tenant isolation | 5 |
| Performance | 6 |
| Compatibility | 5 |
| Usability | 5 |
| Reliability and data | 7 |
| Auditability | 4 |
| Maintainability | 3 |
| **Total** | **44** |

## 11. Next documents

- `06-user-stories.md`: user stories with Given/When/Then acceptance criteria.
- `07-traceability-matrix.md`: requirement to story to test case.
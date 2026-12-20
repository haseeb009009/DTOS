<div align="center">

# DTOS

### A White-Label, Multi-Tenant Platform for Restaurant Operations

**One Platform. Multiple Restaurants. Independent Workspaces.**

![Project Status](https://img.shields.io/badge/Status-Requirements%20Analysis-orange)
![Product Type](https://img.shields.io/badge/Product-SaaS-blue)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Tenant-purple)

*Building a restaurant management platform with AI assistance while documenting the complete Software Development Life Cycle (SDLC) and Software Testing Life Cycle (STLC) from a QA Engineer's perspective.*

</div>

---

## About The Project

**DTOS (DineTree OS)** is a planned white-label, multi-tenant restaurant management platform. An IT service provider (the Platform Super Admin) onboards restaurants, and each restaurant gets its own branded, isolated workspace.

Inside a workspace, diners scan a QR code and order from their phone, the kitchen sees live orders, staff manage tables and bills, and the owner controls the menu, deals, stock, staff and settings.

This is a personal learning and portfolio project. The goal is to walk through every stage of the SDLC, produce real artifacts at each stage, and show how a QA mindset improves AI-assisted software development.

> **Project Status:** Milestone 02, Requirements Analysis, is nearly complete. No application code has been written yet. Features described here represent the intended MVP scope.

## The Problem

Restaurants usually need a website, a digital menu, an ordering flow and a management system. Building a separate solution for every restaurant is slow and expensive for both the restaurant and the IT service provider.

DTOS offers one centralized platform with independent restaurant workspaces, structured access control and per-restaurant branding.

## Core Architecture Concept

DTOS follows a **Multi-Tenant Architecture**: many restaurants share one platform while their data stays separate.

```text
                    DTOS PLATFORM
                          |
                 PLATFORM SUPER ADMIN
                          |
             Restaurant Account Management
                          |
          +---------------+---------------+
          |               |               |
      Restaurant A   Restaurant B   Restaurant C
          |               |               |
       Owner/Admin     Owner/Admin     Owner/Admin
          |               |               |
       Staff           Staff           Staff
       Menu            Menu            Menu
       Tables          Tables          Tables
       Orders          Orders          Orders
       Branding        Branding        Branding
       Settings        Settings        Settings
```

## User Roles

| Role | Responsibilities |
|---|---|
| Platform Super Admin | Onboards, suspends and manages restaurants. Sees a restaurant's data only if the Owner grants access. |
| Restaurant Owner/Admin | Manages one or more restaurants: branding, staff, menu, deals, stock, settings. Can also do all Waiter/Cashier tasks. |
| Waiter/Cashier | Manages tables, prints bills, applies discounts (if allowed), marks payments and cleaned tables. |
| Kitchen Staff | Views incoming orders and updates preparation status. |
| Customer | Scans a table QR code, browses the menu, orders and tracks status. No account needed. |

Full details: [Roles and Permissions](docs/02-requirements/02-roles-and-permissions.md)

## MVP Scope

| Module | What it covers |
|---|---|
| Platform administration | Create, edit, suspend and reactivate restaurants |
| Authentication and access | Login, password reset, role-based access, restaurant switcher |
| White-label branding | Logo, theme colors, restaurant profile |
| Staff management | Staff accounts with one role each |
| Menu management | Dishes, categories, pre-tax and post-tax prices, allergens, photo and video, hide/unhide |
| Deals and stock | Combos, stock per dish, automatic unavailable at zero stock |
| QR digital menu | One static QR code per table, allergy filter, dish details |
| Customer ordering | Cart, join or separate table orders, add items later, live status, bill request |
| Kitchen order management | Live orders, status Pending, Making, Completed |
| Table and order management | Table status, reset after cleaning, hidden internal order IDs, history |
| Billing | Printable bills, combine/separate override, simple discount, offline payment |
| Admin settings | Tax rate, who can cancel or discount, Super Admin access control |

**Out of scope for the MVP:** online payment gateways, delivery management, native mobile apps, voucher codes, staff attendance, accounting, analytics, seat booking.

Full details: [MVP Scope](docs/02-requirements/01-mvp-scope.md)

## Development Lifecycle

| Phase | Activities | Status |
|---|---|---|
| 01. Idea | Product selection and project charter | Completed |
| 02. Requirements | Scope, roles, requirements, user stories, traceability | In Progress |
| 03. Design | Architecture, database design, user flows, wireframes | Planned |
| 04. Test Planning | Test strategy, test plan, test cases written before the code | Planned |
| 05. Development | AI-assisted implementation in small slices | Planned |
| 06. Testing | Test execution, bug reports, retesting, regression | Planned |
| 07. Release | Deployment, release notes, sign-off | Planned |
| 08. Wrap-up | Case study and lessons learned | Planned |

## Quality Assurance Strategy

Quality assurance runs through every phase, not only at the end.

- Requirements are written as testable statements with IDs (for example `REQ-ORD-06`).
- Every requirement is linked to a user story with Given/When/Then acceptance criteria.
- Test cases will be written from the acceptance criteria and traced back to requirement IDs.
- Key testing areas: authentication, role-based access control, multi-tenant data isolation, ordering flow, stock handling, billing calculations, input validation, and functional, integration and regression testing.

Test cases, execution results and bug reports will be documented in this repository.

## Project Documentation

### Milestone 01: Idea

- [Project Charter](docs/01-idea/project-charter.md)

### Milestone 02: Requirements

| Document | Contents |
|---|---|
| [MVP Scope](docs/02-requirements/01-mvp-scope.md) | In-scope modules and what is out of scope |
| [Roles and Permissions](docs/02-requirements/02-roles-and-permissions.md) | Five roles and a full permissions matrix |
| [Open Questions and Decisions](docs/02-requirements/03-open-questions.md) | Decisions log with impact on requirements |
| [Functional Requirements](docs/02-requirements/04-functional-requirements.md) | 97 requirements across 12 modules |
| [Non-Functional Requirements](docs/02-requirements/05-non-functional-requirements.md) | 44 requirements: security, isolation, performance, compatibility |
| [User Stories](docs/02-requirements/06-user-stories.md) | 40 stories with Given/When/Then acceptance criteria |
| Traceability Matrix | Requirement to story to test case (in progress) |

Reference material: [RMS Phase 1 Specification](docs/02-requirements/reference/RMS-Phase1-Spec.pdf) (the original restaurant-flow spec that fed the requirements).

## Repository Structure

```text
DTOS/
│
├── README.md
│
├── docs/
│   ├── 01-idea/
│   │   └── project-charter.md
│   ├── 02-requirements/
│   │   ├── 01-mvp-scope.md
│   │   ├── 02-roles-and-permissions.md
│   │   ├── 03-open-questions.md
│   │   ├── 04-functional-requirements.md
│   │   ├── 05-non-functional-requirements.md
│   │   ├── 06-user-stories.md
│   │   ├── 07-traceability-matrix.md
│   │   └── reference/
│   │       └── RMS-Phase1-Spec.pdf
│   ├── 03-design/
│   └── 07-release/
│
├── development/
│
├── testing/
│   ├── test-plans/
│   ├── test-cases/
│   └── bug-reports/
│
└── deployment/
```

*Repository structure will evolve as the project progresses.*

## Project Progress

| Milestone | Status |
|---|---|
| Initial Idea Exploration | Completed |
| Product Direction Selection | Completed |
| Project Charter | Completed |
| MVP Scope and Roles | Completed |
| Functional and Non-Functional Requirements | Completed |
| User Stories and Acceptance Criteria | Completed |
| Traceability Matrix | In Progress |
| System Architecture | Planned |
| Database Design | Planned |
| Test Planning | Planned |
| Development | Planned |
| Testing | Planned |
| Deployment | Planned |

## By The Numbers

| Item | Count |
|---|---|
| Functional requirements | 97 |
| Non-functional requirements | 44 |
| User stories | 40 |
| User roles | 5 |
| MVP modules | 12 |

## Guiding Principles

- **Scalability:** Build a foundation that supports multiple restaurants.
- **Security:** Maintain proper access control and tenant isolation.
- **Maintainability:** Follow structured development practices.
- **Quality:** Validate every feature against a defined requirement.
- **Documentation:** Record decisions and progress throughout the lifecycle.

## Follow the Project

**GitHub Repository:** https://github.com/haseeb009009/DTOS

The repository is the central source of truth for the project, from requirements to development, testing and deployment. Short progress updates are shared on LinkedIn.

---

<div align="center">

### DTOS
**From Product Idea to a Tested Software Product.**

*Built and documented by Haseeb Ur Rehman*

</div>
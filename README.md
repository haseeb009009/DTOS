<div align="center">

# DTOS

### A White-Label, Multi-Tenant Platform for Restaurant Operations

**One Platform. Multiple Restaurants. Independent Workspaces.**

![Project Status](https://img.shields.io/badge/Status-QA%20Cycle%201.2%20(Super%20Admin%20v2)-green)
![Tests](https://img.shields.io/badge/Automated%20Tests-32%2F32%20Passing-brightgreen)
![Product Type](https://img.shields.io/badge/Product-SaaS-blue)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Tenant-purple)

*Building a restaurant management platform with AI assistance while documenting the complete Software Development Life Cycle (SDLC) and Software Testing Life Cycle (STLC) from a QA Engineer's perspective.*

</div>

---

## About The Project

**DTOS (DineTree OS)** is a planned white-label, multi-tenant restaurant management platform. An IT service provider (the Platform Super Admin) onboards restaurants, and each restaurant gets its own branded, isolated workspace.

Inside a workspace, diners scan a QR code and order from their phone, the kitchen sees live orders, staff manage tables and bills, and the owner controls the menu, deals, stock, staff and settings.

This is a personal learning and portfolio project. The goal is to walk through every stage of the SDLC, produce real artifacts at each stage, and show how a QA mindset improves AI-assisted software development.

> **Project Status:** **QA Cycle 1.2 Complete (Dev Environment).** Full multi-tenant platform implemented with Super Admin v2, automated subscription expiry/grace/deactivation lifecycle, role-separated workspaces, real-time SSE, and **32/32 automated tests passing** (`tsc --noEmit`, `npm run build`, and `eslint firestore.rules` clean). See [`testing/`](testing/README.md) for the live V-Model QA documentation.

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
| Platform Super Admin | Onboards, edits, suspends, and reactivates restaurants; assigns SaaS plans and quotas; publishes announcements; has **full audited access** to manage any restaurant workspace. |
| Restaurant Owner/Admin | Manages one or more restaurants within plan limits: branding (device logo, colors), staff, menu, stations, deals, stock, tables/QR, service charge, tax, reports + CSV export, and granular permissions. |
| Cashier | Dedicated billing screen: single/combined bills, discounts (up to max %), void unpaid bills (if enabled), offline payments (cash/card), receipts, and daily Z-report. |
| Waiter | Dedicated floor screen: tables, open/add orders, bill-request alerts, owner-gated cancels/removals, and mark tables cleaned. |
| Kitchen Staff | Live KDS ticket queue sorted oldest-first, station filters, elapsed prep timers, and forward-only status (`Pending → Making → Completed`). |
| Customer | Scans a table QR code, browses the menu, filters allergens, orders, tracks live status, and requests the bill. No login needed. |

Full details: [Roles and Permissions](docs/02-requirements/02-roles-and-permissions.md)

## MVP & Multi-Level SaaS Scope

| Module | What it covers |
|---|---|
| Platform administration (Super Admin v2) | Create, edit, archive/restore, transfer ownership, GDPR JSON export & slug-confirmed purge; searchable world currencies, per-restaurant IANA timezone/country/tax ID; server-side pagination & bulk actions (`suspend`, `send_reminder`, `export_csv`); multi-currency FX normalization (`MRR`, `ARR`, `pending`, `byCurrency`); targeted/scheduled announcements; searchable audit log + formula-safe CSV export |
| Subscription plans & automated lifecycle | Custom plans (`trial` 7d, `monthly`, `yearly`, `custom`), feature flags, subscriber count, safe delete guard & **Migrate & Delete**, plan history; partial payments, ledger, refund/void controls, Tax ID on invoices, printable/PDF share; automated timezone-aware **3-day expiry reminder**, **1-day grace period**, auto-deactivation, dedicated `InactiveAccountScreen`, manual grace extension, and renewal/reactivation |
| Support & impersonation | Configurable support contact directory, inbound owner→Super Admin ticketing queue (status/priority/SLA age/replies) + private internal notes; audited support impersonation modal (`read_only` backend-enforced vs `write`, ticket ref, expiry) |
| Authentication and access | Login with **email or restaurant username**, password reset, strict registered-only Google Sign-In, Super Admin settings (profile, email, password rotation), multi-branch switcher |
| White-label branding | Device-storage logo upload (PNG/JPEG/WebP), monogram, theme colors, business hours, tax & service charge % |
| Staff management | Separated single roles: **Cashier**, **Waiter**, and **Kitchen Staff** (plan-enforced) |
| Menu & station management | Dishes, categories, pre-tax/post-tax prices, allergens, photo/video, hide/unhide, prep station routing |
| Deals and stock | Combos, stock per dish, low-stock threshold, auto-unavailable at zero stock |
| QR digital menu | One static QR code per table, add/delete tables, allergy filter, dish details |
| Customer ordering | Cart, join or separate table orders, add items later, live status, bill request |
| Kitchen display (KDS) | Live queue, station filter tabs, elapsed prep timer, `Pending → Making → Completed` |
| Waiter floor management | Table status, dine-in ordering, reset after cleaning, hidden internal order IDs |
| Cashier billing & Z-report | Single/combined bills, discounts with max % cap, service charge + tax, void unpaid bill, offline payment, daily Z-report |
| Reports & audit | Owner/Super Admin sales, tax, payment split, top-selling dishes, **CSV export**, immutable audit trail |

Full details: [MVP Scope](docs/02-requirements/01-mvp-scope.md)

## Development Lifecycle

| Phase | Activities | Status |
|---|---|---|
| 01. Idea | Product selection and project charter | Completed |
| 02. Requirements | Scope, roles, requirements, user stories, traceability | Completed |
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
├── README.md                  # Project overview and documentation index
├── package.json               # Scripts and dependencies (run from root)
├── tsconfig.json              # TypeScript configuration
├── vite.config.ts             # Vite + React + Tailwind configuration
├── index.html                 # HTML entry point
├── metadata.json              # App metadata
├── .env.example               # Environment variable template
├── .gitignore                 # Ignored build, env, and upload files
│
├── server.ts                  # Express + Vite server entry point
├── server/                    # Backend modules
│   ├── auth.ts                # Password hashing, sessions, and tokens
│   ├── firebaseAuth.ts        # Strict registered-only Google Sign-In checks
│   ├── money.ts               # Exact minor-unit decimal billing math
│   ├── platformV2.ts          # Super Admin v2 API routes (FX, refunds, audit, tickets, bulk, GDPR, impersonation)
│   ├── realtime.ts            # Tenant-scoped SSE live updates
│   ├── store.ts               # Multi-tenant store and seeded demo data
│   ├── subscriptionMonitor.ts # Timezone-aware expiry reminder, grace period & auto-deactivation scheduler
│   └── types.ts               # Shared backend domain types
│
├── src/                       # React + TypeScript frontend
│   ├── main.tsx               # App bootstrap
│   ├── App.tsx                # Top-level routing, session & impersonation state
│   ├── index.css              # Tailwind CSS entry & print styles
│   ├── types.ts               # Frontend types
│   ├── assets/images/         # Dish image assets
│   ├── components/            # Reusable UI (Plans/Invoices, Monitor/FX, Audit/Tickets, Modals, InactiveAccountScreen)
│   ├── data/                  # World currencies (ISO 4217)
│   ├── lib/                   # API client, formatters, Firestore sync, image helpers
│   └── views/                 # Role-based pages and dashboards
│
├── tests/                     # Automated unit & API security tests (32/32 passing)
│   ├── dtos.test.ts           # Billing math, RBAC, isolation & core flows
│   ├── subscription.test.ts   # Automated expiry, grace, deactivation & renewal
│   └── superadmin_v2.test.ts  # All Super Admin v2 endpoints & security guards
├── firestore.rules.test.ts    # Firestore security rules test suite
│
├── docs/                      # SDLC documentation
│   ├── 01-idea/
│   ├── 02-requirements/
│   │   └── reference/
│   ├── 03-design/
│   └── 07-release/
│
├── development/               # Development notes (app runs from root)
│   └── README.md
│
├── testing/                   # QA artifacts
│   ├── test-plans/
│   ├── test-cases/
│   └── bug-reports/
│
└── deployment/                # Deployment guides & configs
```

*Config files (`package.json`, `server.ts`, `tsconfig.json`, `vite.config.ts`, `index.html`) stay at the root alongside `src/` and `server/` so the app builds and starts cleanly.*

## Project Progress

| Milestone | Status |
|---|---|
| Initial Idea Exploration & Charter | Completed |
| MVP Scope, Roles & Requirements | Completed |
| User Stories & Traceability Matrix | Completed (synced with Cycle 1.2) |
| System Architecture & Security Rules | Completed |
| Super Admin Core, Subscription Lifecycle & v2 Upgrade | **Completed & Verified (32/32 tests)** |
| Owner / Cashier / Waiter / Kitchen / QR Manual QA (Cycles 2–6) | Planned |
| Production Hardening & Deployment | Planned |

## By The Numbers

| Item | Count |
|---|---|
| Automated tests passing | **32 / 32** (5 suites, 0 failed) |
| Resolved bugs logged | 12 (`BUG-001`–`BUG-012`) |
| Completed Super Admin QA change requests | 20 (`CR-001`–`CR-020`) |
| Core functional requirements | 97 + Cycle 1–1.2 SaaS extensions |
| Non-functional requirements | 44 |
| User stories | 40 |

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

# Project Charter: DineTree OS (DTOS)

**Tagline:** A white-label, multi-tenant platform for restaurant operations
**Prepared by:** Haseeb Ur Rehman, QA Engineer
**Milestone:** 01 - Idea Exploration & Product Selection
**Date:** December 2026
**Status:** Approved for Requirements Analysis

## 1. Purpose

This project is a practical learning journey: building a real software product with AI assistance while walking through every stage of the Software Development Life Cycle (SDLC), documented from a QA Engineer's perspective.

## 2. Problem Statement

Restaurants usually need their own website, digital menu, ordering flow and management system. Building a separate solution for every restaurant is expensive and slow for both the restaurant and the IT service provider.

## 3. Proposed Solution

One centralized, multi-tenant platform where an IT service provider onboards many restaurants. Each restaurant gets its own branded environment: logo, colors, menu and management dashboard.

## 4. Ideas Considered

| # | Idea | Outcome |
| --- | --- | --- |
| 1 | Jira-like project management tool with a 2D pixel-game interface | Not selected: interesting, but too far from the learning goal |
| 2 | Slack-to-Jira task conversion system | Not selected: depends heavily on third-party integrations |
| 3 | WhatsApp voice-to-text application | Not selected: limited scope for a full SDLC walkthrough |
| 4 | AI-powered website-building platform | Not selected: too broad and hard to define clearly |
| 5 | **Multi-tenant hospitality operations suite** | **Selected** |

## 5. Why This Idea Won

- Covers many real SDLC topics: multiple user roles, multi-tenancy, branding, ordering workflow, billing.
- Practical and easy to explain to non-technical people.
- Scope can be phased: start small, grow later.
- Highly testable, which suits a QA-driven approach.

## 6. Goals

- Learn and demonstrate the complete SDLC through practical implementation.
- Produce real project artifacts at every stage (requirements, design, test, deployment).
- Document each milestone publicly ("learning in public").

## 7. Success Criteria

- A clearly selected and documented product idea (this milestone).
- Each SDLC stage completed with its own deliverables.
- A working demo of the core restaurant flow.
- Test cases traceable back to requirements.

## 8. Initial Scope (High Level)

**In scope (initial development):**

- Restaurant-specific digital menus and QR codes
- Customer ordering
- Kitchen order management
- Table and order management
- Billing
- Menu, deals and stock management
- Restaurant branding (logo, colors)

**Out of scope for now (to be confirmed in Requirements Analysis):**

- Online payment gateways
- Delivery management
- Native mobile apps

## 9. Key Stakeholders / Actors (Preliminary)

- Platform Owner / IT Service Provider
- Restaurant Owner / Admin
- Waiter / Cashier
- Kitchen Staff
- Customer

## 10. Assumptions and Constraints

- Solo project, built with AI assistance.
- Time and budget are limited, so scope is phased.
- Requirements may be refined as understanding grows.

## 11. Risks

| Risk | Mitigation |
| --- | --- |
| Scope creep | Keep an explicit in-scope / out-of-scope list |
| Analysis paralysis (already experienced once) | One decision per milestone, move forward |
| Over-reliance on AI output | Review and test everything critically |

## 12. Next Step

**Milestone 02: Requirements Analysis.** Define actors, business requirements, user stories, functional and non-functional requirements, and the final project scope.
# Frontend Engineering Blueprint

*Internal engineering reference for the GigsHive frontend team*

**Version 1.1 (Draft) · Frontend Engineering Team**

Initial draft. Defines the target architecture for the GigsHive frontend before implementation begins: two Next.js applications (marketplace web app and staff console), a generated API client, server-state caching, a shared design system, security, testing and delivery standards. Companion to the Backend Engineering Blueprint v1.1, the Frontend Data and State Design Documentation v1.1 and the Frontend MVP Scope and Implementation Plan v1.1. Every technology choice is Proposed until the team confirms it. Version 1.1 aligns the blueprint with Backend v1.1 (job applications as proposals on application-mode jobs) and gives every open question a planning default.

## Document control

| Item | Value |
|---|---|
| Document | GigsHive Frontend Engineering Blueprint |
| Version | 1.1 (Draft) |
| Status | Draft for team review: architecture and stack Proposed, pending confirmation |
| Date | November 2026 |
| Owner | Frontend Engineering Team |
| Audience | Frontend and backend engineers, designers, technical stakeholders |
| Related documents | Backend Engineering Blueprint v1.1; Database Design Documentation v1.1 (Draft); MVP Scope and Implementation Plan v1.1 (Draft); Frontend Data and State Design Documentation v1.1; Frontend MVP Scope and Implementation Plan v1.1 |
| Implementation status | Design only. No frontend code has been written. |

## Contents

- [1. Introduction](#1-introduction)
- [2. Product and Experience Overview](#2-product-and-experience-overview)
- [3. Frontend Domain Design](#3-frontend-domain-design)
- [4. Architecture Overview](#4-architecture-overview)
- [5. Application Structure](#5-application-structure)
- [6. Feature Module Specifications](#6-feature-module-specifications)
- [7. API Integration Layer](#7-api-integration-layer)
- [8. State Management and Data Flow](#8-state-management-and-data-flow)
- [9. UI System and Standards](#9-ui-system-and-standards)
- [10. Security](#10-security)
- [11. Testing Strategy](#11-testing-strategy)
- [12. CI/CD](#12-cicd)
- [13. Deployment Strategy](#13-deployment-strategy)
- [14. Performance and Scalability](#14-performance-and-scalability)
- [15. Engineering Standards](#15-engineering-standards)
- [16. Changelog and Open Items](#16-changelog-and-open-items)
- [Appendix A: Referenced Documents](#appendix-a-referenced-documents)
- [Appendix B: Glossary](#appendix-b-glossary)


---

## 1. Introduction


### 1.1 Overview

The GigsHive Frontend Engineering Blueprint is the engineering handbook for everything users see and touch: the marketplace web application used by clients and workers, and the staff console used by verification officers, moderators, support and finance. It records the architecture, standards and design decisions that govern how the frontend is built, so that they are not re-litigated or silently reversed as the team grows. Clients may also post a job as a job application: workers answer screening questions and attach files instead of (or as well as) quoting a price (Backend Blueprint v1.1, §6.9).

GigsHive is a Nigerian online marketplace connecting clients with verified digital creators and skilled physical artisans. The frontend is the only way users reach the backend REST API, so it carries the product’s trust promise: money states must be shown accurately, restricted data must never leak into the interface, and nothing that the backend has not confirmed may be presented as fact.

> **Status: **No GigsHive frontend code exists yet. This document is a forward-looking design. Every statement describes the intended implementation. Items that are not yet decided are marked TBD and collected in §16.3. The backend documents are complete drafts; where this document depends on a backend behaviour that they do not yet specify, it says so and lists the item in §16.3.


### 1.2 Purpose

- Define the architectural vision of the GigsHive frontend.
- Establish engineering principles, standards and conventions.
- Map every backend capability to a frontend feature module with clear boundaries.
- Make financial screens (funding, escrow, wallet, payout) explicit, accurate and safe.
- Keep every feature module consistent in structure and behaviour.
- Reduce ambiguity when the frontend and backend teams integrate.
- Preserve decisions and their rationale for future engineers.


### 1.3 Scope

This blueprint covers all frontend engineering for the MVP and the planned extensions:

- Application architecture, routing, rendering strategy and module structure.
- API integration, caching, error handling and idempotency on the client.
- Authentication, session handling and client-side security practices.
- Design system, accessibility, localisation and responsive behaviour.
- Testing strategy, CI/CD, deployment and performance.
- Coding standards, naming, logging and monitoring.

It does not define backend behaviour (see the Backend Engineering Blueprint), brand identity or visual design artefacts (a separate design workstream), native mobile applications (Later), marketing websites, or business operating procedures.


### 1.4 Intended Audience

- Frontend engineers (primary audience).
- Backend engineers who need to know how the API is consumed.
- Designers and product owner, for the constraints the architecture places on UX.
- QA contributors and future team members.


### 1.5 Engineering Philosophy

**Trust First. **The interface exists to make strangers comfortable transacting. Clarity about who holds the money, what happens next and what the user can do is more valuable than visual novelty.

**Backend Is the Authority. **The frontend renders state; it does not decide it. Payment success, contract status, eligibility and permissions come from the API. The frontend may hide or disable actions as a convenience but never as the only control.

**Simplicity Over Complexity. **The simplest structure that works for two engineers is preferred: one monorepo, two applications, one API client, one design system.

**Modularity. **Features are organised to mirror backend modules, with explicit boundaries and enforced import rules.

**Money Is Sacred. **Amounts are integers in kobo end to end, formatted in one place, and never computed on the client for anything the user is charged or paid.

**Security by Design. **Restricted data is not fetched unless needed, is never persisted in the browser, and is never logged. Tokens are kept out of reach of page scripts wherever the architecture allows.

**Inclusive and Resilient. **Many users are on mid-range phones and variable mobile networks. Pages must be fast, usable on small screens, accessible and tolerant of slow or failed requests.


### 1.6 Guiding Principles

- Feature-oriented design with explicit module boundaries.
- Types generated from the API contract, never hand-copied.
- Server state lives in a cache; client state is minimal and local.
- Accessible by default; mobile first.
- Convention over configuration; use framework defaults unless a reason is documented.
- Observability: if a user-facing failure cannot be observed, it cannot be fixed.
- Continuous improvement: this document evolves with the product.


### 1.7 Assumptions

- The backend is the Laravel REST API described in the Backend Engineering Blueprint, versioned at /api/v1, using the response envelope, error codes and cursor pagination defined in its §9.
- An OpenAPI 3 document is generated by the backend on every build (Blueprint §9.10) and is the source for frontend types.
- The web application and staff console are the MVP deliverables. Native mobile apps are Later.
- The frontend team is two engineers working in parallel with two backend engineers; workflow and ownership rules are sized accordingly.
- Authentication uses Sanctum bearer tokens by default (Blueprint §10.3). How the browser holds the token is an open decision (§16.3, FOI-01).
- Visual design (layouts, brand, component specifications) is produced by a separate design workstream; the frontend plan consumes it.


### 1.8 Document Conventions

| Term | Meaning |
|---|---|
| MUST / MUST NOT | Mandatory requirement. |
| SHOULD / SHOULD NOT | Strong recommendation unless there is a justified, documented exception. |
| MAY | Optional, based on project needs. |
| TBD | To be decided. Tracked in §16.3. |
| Proposed | A design recommendation the team has not yet formally confirmed. |
| Feature module | A folder under src/features that owns one business capability’s screens, hooks and API calls. |
| Surface | A deployed application: the marketplace web app or the staff console. |
| P0 / P1 / P2 / Later | Delivery priority, as defined in the MVP Scope and Implementation Plan. |
| BR-nn, OI-nn | Backend business rule and open item identifiers, referenced, never redefined, here. Frontend open items use the prefix FOI. |


### 1.9 Companion Documents

- Backend Engineering Blueprint v1.1 and Database Design Documentation v1.1 (Draft): backend architecture and schema.
- MVP Scope and Implementation Plan v1.1 (Draft): backend scope and slices.
- Frontend Data and State Design Documentation v1.1: API types, enumerations, cache keys, routes and UI state machines.
- Frontend MVP Scope and Implementation Plan v1.1: slices, tasks, ownership and acceptance.

> **Precedence: **If documents disagree: the backend documents win on API behaviour, business rules and enumerations; the Frontend Data and State Design wins on client data modelling; this Blueprint wins on frontend architecture and standards; the Frontend MVP Plan wins on frontend scope, order and priority.


---

## 2. Product and Experience Overview


### 2.1 Purpose

This chapter gives the product context for the architecture: who uses the frontend, which journeys it must support, and which constraints those journeys place on design.


### 2.2 Surfaces and Audiences

| Surface | Audience | Purpose | Auth |
|---|---|---|---|
| Marketplace web app (apps/web) | Visitors, clients, workers | Browse jobs and workers; onboarding; post jobs; proposals; contracts; funding; deliverables; wallet and payouts. | Public pages plus bearer-token user session (abilities client, worker). |
| Staff console (apps/admin) | Verification officers, moderators, support, finance, super admins | Review profiles and KYC; moderate jobs; oversee payments, escrow and payouts; configuration; audit log. | Staff session: password plus mandatory OTP (ability staff). |
| Native mobile apps | Clients and workers | Later. The API is mobile-ready; no work is planned. | Not applicable. |


### 2.3 Primary User Journeys

The MVP proves one loop end to end. Each step maps to a screen group in §6.

1. A client registers, verifies email and creates a client profile.
2. A worker registers, completes a worker profile and KYC, and waits for staff approval.
3. The client posts and publishes a job, either for priced proposals or as a job application with up to five screening questions; workers discover it.
4. A verified worker submits a proposal or job application (price and delivery days are optional on application jobs); the client reviews the submissions and accepts one.
5. A contract is created in PENDING_FUNDING; the client pays through the gateway’s hosted page; the contract becomes ACTIVE only after the backend confirms payment.
6. The worker submits deliverables; the client approves, requests a revision, or the review window lapses.
7. The worker’s wallet is credited; the worker adds a bank account and requests a payout.
8. Staff verify users, moderate content and oversee every financial step in the console.


### 2.4 Feature Priorities in the Interface

| Capability (backend priority) | Frontend treatment in the MVP |
|---|---|
| Auth, OTP, staff RBAC (P0) | Registration, verification, login, reset flows; staff two-step login; permission-aware console navigation. |
| Profiles, KYC, media, catalog (P0) | Onboarding wizards, status banners, uploads with visibility awareness, category pickers. |
| Jobs, proposals (P0) | Job composer and lifecycle controls, discovery with filters and search, proposal forms and review lists. Includes job applications: application mode and screening questions in the composer; application form with answers, availability, portfolio samples and files; client review of answers and files. |
| Contracts, escrow, payments (P0) | Contract workspace, funding hand-off and return handling, deliverables, review and revision, cancellation. |
| Wallet, payouts (P0) | Balance, statement, bank accounts with name resolution, payout requests. |
| Administration (P0) | Queues, finance read models, configuration, audit viewer, dashboards. |
| Notifications, messaging, reviews, disputes, support, subscriptions, RFQ, skills (P1) | Designed for: routes, slots and components reserved; built after P0. Until disputes exist, the interface directs users to contact support (§6.15). |
| Later items | Not designed beyond leaving room in navigation and the design system. |


### 2.5 Non-Functional Requirements

| Area | Requirement |
|---|---|
| Correctness of money display | Amounts shown always come from the API; formatted by one utility; no client-side fee or balance arithmetic that the user relies on. |
| Security | No restricted data persisted in browser storage; tokens not exposed to page scripts where possible; strict CSP; OWASP Top 10 addressed (§10). |
| Performance | Fast first load on mid-range Android over mobile networks. Numeric budgets: see FOI-07; working targets are in §14. |
| Accessibility | WCAG 2.1 AA as the working target (Proposed). Keyboard operable, labelled forms, sufficient contrast, reduced-motion support. |
| Responsiveness | Mobile first. Web app fully usable from 360 px width; staff console optimised for desktop but usable on tablet. |
| Localisation | English first. Naira (NGN) formatting, Nigerian phone input (+234), Africa/Lagos display time. Copy is externalised so more languages can follow. |
| Resilience | Safe retry, clear offline and error states, no double submission on money actions. |
| Maintainability | Consistent module structure, enforced import boundaries, automated gates. |


### 2.6 Key Frontend Decisions

| # | Decision | Rationale |
|---|---|---|
| FD-01 | Two Next.js applications in one monorepo (Proposed) | Public job and worker pages benefit from server rendering and shareable links; the staff console reuses the same stack and session pattern, so a two-person team maintains one toolchain. |
| FD-02 | Generated, typed API client from the OpenAPI document | Removes hand-written types and drift; the backend CI already fails on a stale spec. |
| FD-03 | Server state in a query cache; minimal client state | Most data is remote and shared across screens; a cache gives deduplication, retries and invalidation after mutations. |
| FD-04 | Browser never holds a long-lived token in script-readable storage (Proposed) | Reduces the impact of XSS; achieved by a thin server-side session layer in each app (§10.3). |
| FD-05 | Backend-confirmed states only on money screens | Payment, escrow and payout outcomes are shown from API state; query-string flags from the gateway redirect are never trusted (BR-30). |
| FD-06 | Feature modules mirror backend modules | Reduces cognitive load: the same names, the same boundaries, easier cross-team conversations. |
| FD-07 | Shared design system package | One set of accessible components for both surfaces; consistent states for loading, empty and error. |
| FD-08 | Idempotency keys generated per user intent | Required by the API for funding, payouts and staff refunds; the client creates a key when the form opens and reuses it on retry. |
| FD-09 | Job applications are proposals on application-mode jobs | Backend v1.1 models an application as a proposal: a job’s application_mode (PRICED_BID or APPLICATION) decides whether price and delivery days are required (BR-16). The frontend extends the jobs and proposals modules; there is no applicant account, applicant profile or separate module. |
| FD-10 | One login, several profiles, one switcher | Decided default for OI-05: a user may hold a client and a worker profile. The session profile list and the profile switcher are built for it from Slice A; suspension stays per profile (BR-04). |


### 2.7 Future Considerations

- Native mobile clients consuming the same API (Later).
- Real-time updates (WebSocket or server-sent events) for messaging and notifications, if the backend adds them; until then polling is used sparingly (§8.6).
- Milestone escrow and paid add-ons will add screens inside the contract workspace; the module structure leaves room for them.
- Employer vacancies, candidate CV profiles and a hiring pipeline (the Careers design proposal) are not part of Backend v1.1 and are not planned for the MVP. /vacancies and /careers are reserved in the route map so nothing is renamed if they are added.


---

## 3. Frontend Domain Design


### 3.1 Purpose

This chapter translates the backend’s actors, status models and business rules into what the user interface must show and allow. Rules are referenced by their backend identifiers and are never redefined.


### 3.2 Actors and What They See

| Actor | Entry points | Key constraint on the UI |
|---|---|---|
| Visitor | Public job list and detail, public worker list and profile, category tree. | Only public fields are shown. Calls to action lead to registration or login. |
| Client | Dashboard, job composer, proposals, contracts, payments. | Cannot publish until the profile is ACTIVE (BR-10). Sees contract amounts, fees and status. Chooses the application mode before publishing and may define up to five screening questions (BR-16, BR-17). |
| Worker | Onboarding, KYC, proposals, contracts, wallet, payouts. | Cannot propose until ACTIVE and verified (BR-11). Cannot request a payout while KYC is unverified (BR-34). Applies with the worker profile; there is no separate applicant login or profile. Answers every required screening question (BR-17). |
| Staff | Console queues, finance views, configuration, audit. | Navigation and actions follow the permissions returned by the API, never role names (BR-41). |
| System | No screens. | Outcomes of scheduled jobs (auto-release, expiry) appear as status changes the UI must refresh to. |


### 3.3 User and Profile Model in the Interface

- A user authenticates; a profile participates in the marketplace (BR-01). The interface therefore has an account area (email, phone, password) distinct from a profile area (display name, headline, bio, category, attributes).
- GET /me returns the user and their profiles. A user may hold both a client and a worker profile (decided default for OI-05, FD-10). The profile switcher appears whenever a user has more than one profile.
- Suspension applies to a profile, not the user (BR-04): a suspended profile shows a banner and blocks marketplace actions; the account area remains available.
- Profile attributes are type-specific JSON. Forms are generated from per-type schemas that mirror the backend validation (see the Frontend Data and State Design, §4).
- A job application is submitted by a worker profile on an application-mode job. There is no applicant account or applicant profile.


### 3.4 Business Rules the Interface Reflects

The frontend uses these rules to guide users and disable impossible actions. The backend still enforces every one of them; a rejection from the API is always handled gracefully (§7.5).

| Rule | Interface behaviour |
|---|---|
| BR-02 Email verified before marketplace actions | Unverified users see a persistent verify-email prompt; submit and publish actions are disabled with an explanation. |
| BR-03 Worker profile active only after staff approval | Status banner explains PENDING_REVIEW, REJECTED (with reason and resubmit) and SUSPENDED states. |
| BR-10, BR-11 Active profile and verification gates | Publish and propose buttons show why they are unavailable and link to the fix. |
| BR-12, BR-13 One proposal per job; no self-proposals | Existing proposal opens in edit mode; own jobs hide the propose action. |
| BR-14 Acceptance rejects others and starts work | Confirmation dialog states the consequences before accept. |
| BR-21 Work starts only after funding | Workers see a waiting-for-funding state; deliverable upload is unavailable until ACTIVE. |
| BR-22, BR-23 Release rules and review window | Clients see the review deadline; the auto-release consequence is stated at delivery time. |
| BR-24 Revision limit | Remaining revisions are displayed; request-revision is disabled at zero. |
| BR-25 Fee snapshot | Contract pages show the snapshotted fees from the contract, not live configuration. |
| BR-30 Payment confirmed by backend | Return-from-gateway page polls the contract; query-string flags are ignored. |
| BR-32, BR-34 Balance and payout limits | Payout form shows available balance and blocks over-withdrawal; unverified KYC shows a notice. |
| BR-33 Verified bank accounts only | Bank form resolves the account name and requires the user to confirm it before saving. |
| BR-40 to BR-42 Audit, permissions, no sensitive fields | Console actions require a reason where the API does; sensitive values are masked and never logged. |
| BR-16 Application mode | The composer lets the client choose priced proposals or applications before publishing, then shows the mode read-only. The proposal form requires price and delivery days only on priced jobs. |
| BR-17 Screening questions | Up to five questions, each with a required flag. Required answers block submission. The editor is locked once the job has received a proposal. |
| BR-18 Application files | Up to five portfolio samples (the worker’s own portfolio media) and up to five uploaded files. Files are private to the applicant, the job’s client and staff; they open through signed URLs. |
| BR-19 Agreed amount | Accepting a proposal that has no amount requires the client to enter an agreed amount, positive and within the job’s limits. It is sent as agreed_amount_kobo and becomes the contract amount (backend task GH-075). |


### 3.5 Status Lifecycles as UI States

Each lifecycle defined by the backend becomes a UI state set with a badge, an explanation and a list of permitted actions. The tables are in the Frontend Data and State Design (§5). In summary:

| Entity | Statuses (backend source) | Primary UI concern |
|---|---|---|
| Profile | INCOMPLETE, PENDING_REVIEW, ACTIVE, REJECTED, SUSPENDED, DELETED | Onboarding progress, rejection reasons, resubmission. |
| Job | DRAFT, OPEN, IN_PROGRESS, CLOSED, CANCELLED, EXPIRED, REMOVED | Lifecycle controls and removal reasons. |
| Proposal | SUBMITTED, ACCEPTED, REJECTED, WITHDRAWN, EXPIRED | Edit, withdraw and decide. |
| Contract | PENDING_FUNDING, ACTIVE, DELIVERED, COMPLETED, CANCELLED, DISPUTED | The central workspace; most action-heavy screen. |
| Deliverable | SUBMITTED, ACCEPTED, REVISION_REQUESTED | Revision loop. |
| Payment | INITIATED, PENDING, SUCCEEDED, FAILED, ABANDONED | Funding return and retry. |
| Payout | REQUESTED, PROCESSING, PAID, FAILED, REVERSED, CANCELLED | Withdrawal tracking. |
| KYC verification | PENDING, IN_REVIEW, VERIFIED, REJECTED, EXPIRED | Verification progress. |


---

## 4. Architecture Overview


### 4.1 Purpose

This chapter describes the frontend’s architectural style, technology stack, layering and runtime topology.


### 4.2 Architecture Goals

- Deliver a reliable MVP with two engineers.
- Keep feature code independent so that two people can work in parallel without conflicts.
- Make the API contract the single source of truth for types.
- Keep the money loop screens simple, testable and honest about uncertainty.
- Stay fast on constrained devices and networks.


### 4.3 Architectural Style: Modular Monorepo

One repository holds two applications and a small set of shared packages. Each application is organised into feature modules that mirror the backend modules. Features communicate through shared packages and the API, never by importing each other’s internals. This is the frontend analogue of the backend’s modular monolith and is enforced by lint rules (§5.4).


### 4.4 Technology Stack (Proposed)

All choices below are Proposed. Exact versions are pinned at project kickoff (FOI-02).

| Concern | Choice (Proposed) | Reason |
|---|---|---|
| Language | TypeScript, strict mode | Generated API types, safer refactoring. |
| Framework | React with Next.js (App Router) | Server rendering for public pages, route-level code splitting, a server layer for the session proxy, mature ecosystem. |
| Repository | pnpm workspaces monorepo | One lockfile, shared packages, simple CI. |
| Server state | TanStack Query | Caching, deduplication, retries, invalidation, polling. |
| Client state | React state and context; a small store only if needed | Little client-only state exists; avoid a global store by default. |
| Forms and validation | React Hook Form with Zod schemas | Typed forms; schemas mirror backend validation and map 422 field errors. |
| API client | Generated from OpenAPI (openapi-typescript with a thin fetch wrapper) | Types without a heavy runtime; wrapper adds envelope, errors and idempotency. |
| Styling | Tailwind CSS with design tokens; accessible headless primitives | Fast, consistent, small output; primitives provide keyboard and ARIA behaviour. |
| Tables and lists | A headless table library for the console | Sorting, selection, virtual rows. |
| Dates and money | Intl APIs plus a small date library | Africa/Lagos display; NGN formatting. |
| Testing | Vitest, Testing Library, Mock Service Worker, Playwright, axe | Unit, component, integration and end-to-end with accessibility checks. |
| Quality | ESLint, Prettier, TypeScript compiler, dependency audit | Automated gates in CI. |
| Monitoring | Error tracker and web-vitals reporting (Sentry with a scrubbing filter, FOI-02) | Observe real-user failures and performance. |


### 4.5 Application Layering

Within each application, code is organised in layers with a one-way dependency rule: upper layers may use lower layers, never the reverse.

![Figure 1. Frontend layering and the session proxy in front of the API](figs/bp_fig_p12.png)

*Figure 1. Frontend layering and the session proxy in front of the API*

| Layer | Responsibility | Must not |
|---|---|---|
| Routes and layouts | URL structure, layouts, route-level data loading, metadata, guards for UX. | Contain business logic or call the API directly. |
| Feature modules | Screens, feature components, hooks wrapping API calls, Zod schemas, copy. | Import another feature’s internals. |
| Shared packages | Design system, generated client and wrapper, formatting, config, test utilities. | Import from feature modules or apps. |
| Platform | Browser and Next.js runtime. | Leak into feature code except through shared adapters. |


### 4.6 Runtime Topology

- The browser talks only to its own application origin. In the Proposed session design, same-origin calls to a thin proxy route attach the bearer token on the server and forward to the API, so the token is never readable by page scripts (§10.3).
- Public pages (job list, job detail, worker list, worker profile) are server-rendered with short revalidation and call the API directly without a token.
- Hosted payment pages are external: the browser is redirected to the gateway and returned to a GigsHive route. File bytes upload through the API (multipart) and are served by signed URL.
- The two applications deploy independently, on separate origins, so that a staff-console issue cannot affect the marketplace and staff cookies are never shared with it.


### 4.7 References

Backend Blueprint §4 (architecture), §9 (API design), §10 (security). Frontend Data and State Design §2 (domain types) and §6 (routes).


---

## 5. Application Structure


### 5.1 Purpose

This chapter defines how the repository, applications and feature modules are laid out so that every engineer can find and change code in a predictable place.


### 5.2 Repository Layout

```
gigshive-frontend/
  apps/
    web/                 marketplace web app (public, client, worker)
      src/app/           routes and layouts (Next.js App Router)
      src/features/      feature modules (see §5.3)
      src/lib/           app-specific glue (session, providers)
    admin/               staff console (same structure)
  packages/
    api-client/          generated types + fetch wrapper + hooks helpers
    ui/                  design system: tokens, components, icons
    config/              eslint, tsconfig, tailwind presets
    testing/             MSW handlers, fixtures, render helpers
  docs/                  ADRs and runbooks
```


### 5.3 Feature Module Layout

Every feature folder uses the same internal structure so that any engineer can work in any feature.

```
features/contracts/
  api/           query and mutation hooks (the only place that calls the client)
  components/    feature-specific presentational components
  screens/       composed screens used by routes
  schemas/       Zod schemas and form types
  state/         UI state machines or reducers, if any
  copy/          user-facing text keys
  index.ts       the public surface of the feature
  __tests__/
```


### 5.4 Module Boundary Rules

1. A feature MUST NOT import from another feature’s folders; it uses that feature’s index.ts, or better, a shared package.
2. Only a feature’s api/ folder calls the API client. Components receive data through hooks.
3. Routes import screens; screens import components; components never import routes.
4. Shared packages MUST NOT import from apps or features.
5. The web app and the console MUST NOT import from each other; common code moves to a package.
6. No component renders a field that the generated type marks as restricted; restricted types exist only in the console (§10.6).
7. Boundaries are enforced by lint rules and an architecture test in CI.


### 5.5 Feature Ownership Map

| Feature module | Backend module | Surface | Priority |
|---|---|---|---|
| auth | Identity | web, admin | P0 |
| profiles | Profiles | web | P0 |
| verification | Verification | web (submit), admin (review) | P0 |
| media | Media | shared upload components | P0 |
| catalog | Catalog | web, admin | P0 |
| jobs | Jobs | web, admin (moderation) | P0 |
| proposals | Proposals | web | P0 |
| contracts | Contracts and Escrow | web, admin (read) | P0 |
| payments | Payments | web (funding), admin (read) | P0 |
| wallet | Wallet and Payouts | web, admin (finance) | P0 |
| admin-ops | Administration | admin | P0 |
| notifications, messaging, reviews, disputes, support, subscriptions | P1 modules | web, admin | P1 |


### 5.6 Naming and File Conventions

- Files and folders in kebab-case; React components in PascalCase; hooks start with use.
- Route segments use the product terms in the API: /jobs, /workers, /contracts, /wallet, /bank-accounts, /payouts.
- Query hooks are named useX for reads and useXMutation (or verb form) for writes, for example useContract and useFundContract.
- Zod schemas end in Schema; inferred form types end in FormValues.
- No default exports except where the framework requires them (pages, layouts).


---

## 6. Feature Module Specifications


### 6.1 Purpose

Each module below states its screens, the API it consumes, the states it must handle and the rules it reflects. Endpoint paths are from the Backend Blueprint §9.9 and are indicative until the generated OpenAPI document is final. Route paths are Proposed and finalised in the Frontend Data and State Design §6.


### 6.2 Specification Template

| Aspect | Meaning |
|---|---|
| Priority and surface | Delivery tier and the application that hosts it. |
| Screens | The user-facing screens and flows. |
| Consumes | The API endpoints used. |
| States to handle | Statuses, empty, loading, error and permission states. |
| Rules reflected | Backend business rules the UI mirrors. |
| Notes | Decisions, risks and dependencies. |


### 6.3 Auth Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web and admin. |
| Screens | Register; verify email (OTP); login; logout; forgot and reset password; verify phone (OTP); change password; account settings. Admin: staff login (email and password), then OTP step. |
| Consumes | POST /auth/register, /auth/verify-email, /auth/login, /auth/logout, /auth/forgot-password, /auth/reset-password; GET /me; admin: POST /admin/auth/login, /admin/auth/verify-otp. |
| States to handle | Invalid credentials (same message for unknown user and wrong password); OTP expired or attempts exhausted; throttled (429); email unverified; session revoked after password change. |
| Rules reflected | BR-02, BR-05 (no public staff sign-up), BR-41. |
| Notes | Token handling follows §10.3. Phone is optional in the MVP: verification is prompted but is not a gate; email verification is (BR-02). OTP inputs support paste and SMS autofill. |


### 6.4 Profiles Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web (own profile); public worker pages; admin review is in admin-ops. |
| Screens | Profile creation wizard (type, basics, location, categories, attributes, media); profile edit; submit for review; status banner; public worker list and worker detail. |
| Consumes | POST /profiles; PATCH /profiles/{id}; POST /profiles/{id}/submit; GET /workers; GET /workers/{id}; GET /me. |
| States to handle | INCOMPLETE (progress checklist), PENDING_REVIEW (read-only with explanation), REJECTED (reason shown, edit and resubmit), ACTIVE, SUSPENDED (reason and optional end date), DELETED. |
| Rules reflected | BR-01, BR-02, BR-03, BR-04. |
| Notes | Attribute forms are generated per worker type and attributes_version. The private address field is only shown to the owner. Whether clients need review is open (OI-04); the UI handles both. |


### 6.5 Verification Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web (submit and track); admin (review queue, in admin-ops). |
| Screens | Verification centre listing required checks; identifier and document submission; status tracking. |
| Consumes | POST /profiles/{id}/verifications; POST /media (private documents); GET /me. |
| States to handle | PENDING, IN_REVIEW (including provider outage fallback shown as in review), VERIFIED, REJECTED (reason, resubmit), EXPIRED. |
| Rules reflected | BR-11, BR-34, BR-42. |
| Notes | Raw identity numbers are typed once, sent, and never stored, cached, logged or shown again; only the last four characters returned by the API are displayed. Required identifiers are configuration (OI-04), so the list of required checks is read from the API, not hard-coded. |


### 6.6 Media Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. Shared components used by profiles, verification, jobs and contracts. |
| Screens | Reusable uploader (drag and drop, camera on mobile), preview, progress, remove; file lists with signed-URL download. |
| Consumes | POST /media (multipart). |
| States to handle | Uploading, success, rejected type or size, network failure with retry, private versus public visibility. |
| Rules reflected | BR-42. |
| Notes | Client-side type and size checks are a courtesy; the backend validates content. Private files are opened through short-lived signed URLs fetched on demand, never stored. Planning defaults: images (PNG, JPG, WebP) up to 5 MB and documents (PDF, DOC, DOCX) up to 10 MB; limits are read from configuration or the API when available. Application files use the collection APPLICATION_ATTACHMENT (private). |


### 6.7 Catalog Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web (pickers and filters); admin (category management). |
| Screens | Category tree picker (two levels); category filter chips; admin category CRUD. |
| Consumes | GET /categories; admin: GET/POST/PATCH /admin/categories. |
| States to handle | Loading, empty, inactive categories hidden. |
| Rules reflected | None specific. |
| Notes | The tree changes rarely and is cached for a long time and prefetched on first load. |


### 6.8 Jobs Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web; moderation in admin-ops. |
| Screens | Public job list with filters, search and cursor pagination; job detail; job composer (draft, publish); my jobs; close and cancel; proposals tab for the owner. Application mode choice and screening-question editor (up to five); owner view of questions. |
| Consumes | GET /jobs; GET /jobs/{id}; POST /jobs; PATCH /jobs/{id}; POST /jobs/{id}/publish, /close, /cancel. |
| States to handle | DRAFT, OPEN, IN_PROGRESS, CLOSED, CANCELLED, EXPIRED, REMOVED (reason shown to the owner); onsite jobs require state and city; budget type FIXED or RANGE. |
| Rules reflected | BR-10, BR-14, BR-15, BR-16, BR-17. |
| Notes | Budgets are entered in naira and converted to integer kobo by one utility. Search is keyword search over title and description; filters sync to the URL so results can be shared. The application mode and the questions are locked as described in BR-16 and BR-17; the composer shows them read-only and the API remains the authority. |


### 6.9 Proposals Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web. |
| Screens | Proposal or application form (cover letter; price and estimated days; availability date; answers to screening questions; portfolio samples; file attachments); my proposals; client proposal list with answers and files, accept and reject; edit while submitted; withdraw. |
| Consumes | POST /jobs/{id}/proposals; PATCH /proposals/{id}; POST /proposals/{id}/attachments; GET /jobs/{id}/proposals; POST /proposals/{id}/accept, /reject, /withdraw. |
| States to handle | SUBMITTED, ACCEPTED, REJECTED, WITHDRAWN (editable and resubmittable), EXPIRED; DUPLICATE_PROPOSAL, PROFILE_NOT_ACTIVE and not-verified errors with guidance; required answer missing (422); attachment upload failed after the proposal was saved (retry); questions locked after the first proposal. |
| Rules reflected | BR-11 to BR-19. |
| Notes | Accepting creates a contract on the server; on success the UI navigates to the new contract. Connects balance is shown only when subscriptions (P1) exist. The application is saved first and files upload afterwards, with progress and retry; a partly uploaded application is shown as submitted with an attachments notice. Accepting an application without a price asks the client for the agreed price in the accept dialog (OI-15 default, request R7). |


### 6.10 Contracts Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web; read models in admin-ops. |
| Screens | Contract list; contract workspace with a status header, price and fee breakdown, timeline, deliverables, revision counter, review deadline, cancellation; deliverable submission; approve and request-revision dialogs. |
| Consumes | GET /contracts; GET /contracts/{id}; POST /contracts/{id}/deliverables, /approve, /request-revision, /cancel. |
| States to handle | PENDING_FUNDING, ACTIVE, DELIVERED, COMPLETED, CANCELLED, DISPUTED; per-role action availability; INVALID_STATE_TRANSITION conflicts after a stale view. |
| Rules reflected | BR-20 to BR-26. |
| Notes | The workspace is the most action-dense screen. Every action shows its consequence before confirming (for example, that approval releases funds). Auto-release can change state while the page is open, so the contract query refetches on focus and after every mutation. For an accepted application without a price, the contract amount is the agreed price the client entered at acceptance; the worker sees it while the contract is PENDING_FUNDING. |


### 6.11 Payments Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web (funding); read views in admin-ops. |
| Screens | Fund contract summary (agreed amount, fee, total charge); redirect to hosted payment page; return page with status polling; retry after failure. |
| Consumes | POST /contracts/{id}/fund (Idempotency-Key required); GET /contracts/{id}. |
| States to handle | Initiating; redirecting; returned and pending; contract ACTIVE (success); failed or abandoned with retry; payment taking longer than expected. |
| Rules reflected | BR-21, BR-30, BR-25. |
| Notes | The funding response is expected to include the gateway authorization URL (the payments entity stores it); the exact response shape is confirmed in OpenAPI (FOI-03). Success is determined only by the contract and payment status from the API, never by the redirect’s query string. See the flow in §8.6. |


### 6.12 Wallet Module

| Aspect | Specification |
|---|---|
| Priority and surface | P0. web (worker); finance views in admin-ops. |
| Screens | Wallet balance and statement; bank account list and add (resolve, confirm, save); payout request and history. |
| Consumes | GET /wallet; GET /wallet/transactions; GET/POST /bank-accounts; DELETE /bank-accounts/{id}; POST /payouts (Idempotency-Key required); GET /payouts. |
| States to handle | Balance zero; KYC not verified; payout REQUESTED, PROCESSING, PAID, FAILED, REVERSED, CANCELLED; name resolution failure; insufficient balance; duplicate request. |
| Rules reflected | BR-31 to BR-35, BR-42. |
| Notes | Bank account numbers are entered once and then shown only as the last four digits. The payout amount shown as received comes from the API, not from client arithmetic, because payout fees are configuration (OI-01). If manual approval is adopted (OI-06) a pending-approval state is added. |


### 6.13 Admin Operations Module (staff console)

| Aspect | Specification |
|---|---|
| Priority and surface | P0. admin. |
| Screens | Dashboard; profile review queue; verification review queue; job moderation; contracts, payments, escrow and payouts read models; failed-webhook view; reconciliation report; platform configuration; audit log; category management; staff accounts (super admin). |
| Consumes | Endpoints under /admin (see Backend Blueprint §9.9): profiles, verifications, jobs, contracts, payments, payouts, config, audit-logs, categories. |
| States to handle | Permission denied (403) per action; empty queues; stale items (another reviewer acted first); reason required on reject, suspend and remove. |
| Rules reflected | BR-40, BR-41, BR-42. |
| Notes | Navigation is built from the permissions the API returns for the current staff user. Admin tables may use page-number pagination (Blueprint §9.5). Restricted data is visible here only where the role permits, with masking by default. |


### 6.14 P1 Modules (summary)

| Module | Planned frontend scope | Dependency |
|---|---|---|
| Notifications | In-app inbox and unread badge; notification preferences. | Backend Slice L |
| Messaging | Conversation list and thread tied to a job or contract; attachments. | Slice M |
| Reviews | Review prompt after completion; ratings on worker profiles. | Slice N |
| Disputes and support | Open and track disputes with evidence; ticket forms; staff handling. | Slice O |
| Subscriptions and connects | Plans, checkout, connect balance on proposals. | Slice P |
| RFQ and skills | Request-for-quote flow reusing job and proposal screens; skills pickers. | Slices Q, R |


### 6.15 Interim Behaviour Until P1 Ships

- Disputes: the contract workspace shows a support contact route explaining that disputes are handled by staff outside the platform until the Disputes module is built (MVP Plan §3.3).
- Notifications: until the notification system exists, users learn of changes by status on dashboards and by email or SMS sent by the backend for OTP only.
- Messaging: no in-platform chat; the interface does not display contact details to bypass platform protections (detail specified with the Messaging module, P1).


---

## 7. API Integration Layer


### 7.1 Purpose

This chapter defines how the frontend talks to the backend: the generated client, the response envelope, error handling, pagination, uploads and idempotency. The API conventions themselves are owned by the Backend Blueprint §9 and are not redefined here.


### 7.2 Generated Client

- The backend publishes an OpenAPI 3 document on every build (Blueprint §9.10). The frontend generates TypeScript types from it into packages/api-client; generated files are committed and never edited by hand.
- CI regenerates the types and fails if the committed output differs from the latest spec (drift check), mirroring the backend’s spec-drift check.
- A thin wrapper around fetch adds the base URL, JSON handling, the response envelope, error mapping, the request-id header capture and idempotency headers. Features never call fetch directly.
- Until the real spec exists, the team works from the endpoint catalogue and a mock server (§11.5). Switching to the generated types should not change feature code.


### 7.3 Envelope Handling

```
// success (single)      { "data": { ... } }
// success (collection)  { "data": [ ... ], "meta": { "next_cursor": "01J...", "per_page": 20 } }
// error                 { "error": { "code": "CONTRACT_NOT_FUNDED", "message": "...",
//                                    "details": { "field": ["..."] }, "request_id": "01J..." } }
```

- The wrapper unwraps data and returns typed values; collections return items plus meta.
- Money is received as { amount_kobo, currency } and kept in that shape until formatted for display (§7.7).
- The X-Request-Id header and error.request_id are captured and attached to every client-side error report and shown to the user as a support reference on unexpected failures.


### 7.4 Pagination

- Lists use cursor pagination: the client sends the cursor from meta.next_cursor to fetch the next page and stops when it is null.
- Feature hooks use infinite-query patterns for job and worker discovery and for statements; a “Load more” control is the default, with infinite scroll optional for discovery.
- Admin tables may use page-number pagination (Blueprint §9.5); table components accept either.
- Cursors are opaque: the client never parses, stores long term or constructs them.


### 7.5 Error Handling

One mapping turns API errors into user experiences. Error code values are part of the API contract and do not change within a version, so the UI may branch on them.

| HTTP | Code (examples) | Client behaviour |
|---|---|---|
| 400 | BAD_REQUEST | Generic failure message with request reference; log with context. |
| 401 | UNAUTHENTICATED | Clear the session and send the user to login, preserving the intended destination. Never loop: one redirect per session. |
| 403 | FORBIDDEN, PROFILE_NOT_ACTIVE | Show a permission or profile-status explanation with the next step (for example, complete verification). |
| 404 | NOT_FOUND | Not-found page. A resource that is not visible to the caller also returns 404, so the page does not hint that it exists. |
| 409 | INVALID_STATE_TRANSITION, DUPLICATE_PROPOSAL, idempotency body mismatch | Refetch the resource, explain what changed, and offer the valid next action. |
| 422 | VALIDATION_FAILED | Map details (field to messages) onto form fields; focus the first error; keep the user’s input. |
| 429 | TOO_MANY_REQUESTS | Disable the action briefly and explain; honour Retry-After if present. |
| 5xx | SERVER_ERROR, PROVIDER_UNAVAILABLE | Friendly retry message with request reference; automatic retry only for safe reads. |

- Unknown error codes fall back to the HTTP-level behaviour; they are never displayed raw.
- Network failures (no response) are distinguished from server errors and shown as connectivity problems with a retry.
- Error copy is mapped from codes to translated strings in each feature’s copy folder; the server message is used only as a fallback.


### 7.6 Idempotency

The API requires an Idempotency-Key header on POST /contracts/{id}/fund, POST /payouts and staff POST /refunds (Blueprint §9.8). The same key with the same body returns the stored result; the same key with a different body returns 409.

1. A key (a UUID or ULID) is generated when the user opens the confirming dialog or form, not when the button is clicked.
2. The key is held in component state for the lifetime of that intent. Retries after a network error or timeout reuse the same key and the same body.
3. If the user changes the form (for example the payout amount), a new key is generated.
4. On success the key is discarded. A new intent always gets a new key.
5. The submit control is disabled while a request is in flight, as a second line of defence.
6. A 409 for a key mismatch is treated as a client bug: report it, and ask the user to start again.


### 7.7 Money, Dates and Identifiers

- Money: one utility formats { amount_kobo, currency } for display (naira symbol, thousands separators, two decimals) and one parses user input in naira to integer kobo. Floating-point arithmetic is never used for stored or submitted amounts; conversions use integer or decimal string handling.
- The client never computes fees, totals or balances that the user is charged or paid. It displays the values from the API (client_fee, total_charge, balance). Previews before contract creation are labelled as estimates and come from the API where possible (FOI-04).
- Dates: the API sends UTC timestamps; a single formatter converts to Africa/Lagos for display. Deadlines (for example the review deadline) are shown with both relative and absolute time.
- Identifiers: ULIDs are opaque strings; the client never derives meaning from them.


### 7.8 File Upload

- Uploads use multipart/form-data to POST /media with the owner and collection the API expects, and report progress to the UI.
- The uploader shows visibility (public or private) so users understand who can see a file.
- Uploaded file ids are then referenced by the owning resource (profile, job, deliverable).
- Private files are opened through signed URLs fetched immediately before use; expired URLs are refetched once on failure.
- Application files: POST /proposals/{id}/attachments after the proposal exists, up to five files of 10 MB each (PDF, DOC, DOCX, PNG, JPG, WebP; OI-16 default). Each file shows its own progress and a retry action.


### 7.9 Rate Limiting and Retries

- Reads retry automatically with exponential backoff, up to a small limit, on network errors and 5xx. Mutations never retry automatically except with the same idempotency key on financial endpoints, and only after a user-visible retry action.
- Search inputs are debounced; filters batch into one request.
- Polling (§8.6) backs off and stops after a bounded time.


---

## 8. State Management and Data Flow


### 8.1 Purpose

This chapter defines where each kind of state lives and how data moves between the API, the cache and the screen.


### 8.2 State Categories

| Category | Examples | Where it lives |
|---|---|---|
| Server state | Contracts, jobs, profiles, wallet, queues | Query cache (TanStack Query), keyed by resource and parameters. |
| Session state | Who is signed in, abilities, profiles, permissions | Server-side session plus a cached /me query. |
| Form state | Draft values, validation errors | Form library; drafts MAY persist locally for non-sensitive composers (job draft). |
| URL state | Filters, sort, search term, cursor position, tab | The URL, so views are shareable and back-button safe. |
| UI state | Dialogs, toasts, expanded rows | Local component state. |
| Never persisted | Identity numbers, bank account numbers, OTP codes, signed URLs | Component memory only; cleared on unmount. |


### 8.3 Query Keys and Invalidation

- Keys follow [resource, scope, params], for example [“contracts”, “detail”, id] and [“jobs”, “list”, filters]. The full key catalogue is in the Frontend Data and State Design §3.
- Each mutation declares the keys it invalidates; features do not invalidate each other’s keys directly, they call an exported invalidation helper from the owning feature.
- After a financial or lifecycle mutation (accept, fund, approve, payout) the related contract, wallet and list queries are invalidated and refetched; the UI does not patch the cache optimistically for these.
- Optimistic updates are limited to low-risk actions (for example marking a notification read).


### 8.4 Cache Lifetimes (Proposed)

| Data | Staleness | Refetch triggers |
|---|---|---|
| Category tree | Long (hours) | Admin category change; app reload. |
| Public job and worker lists | Short (about 1 minute) | Filter change; manual refresh. |
| Job detail | Short | After owner actions. |
| Contract detail | Zero (always revalidate on focus) | Mount, focus, after any mutation, polling during funding. |
| Wallet and payouts | Zero | Mount, focus, after mutations. |
| /me session data | Short | Login, profile changes, 401. |
| Admin queues | Zero, with manual refresh | Focus and after actions. |


### 8.5 Forms

- Every form has a Zod schema that mirrors backend validation. The schema is the first line of feedback; the server remains authoritative and its 422 errors are mapped onto the same fields.
- Multi-step wizards (profile, KYC, job composer) keep step state in the form and persist drafts server-side where the API supports drafts (jobs). Profile data saves per step through PATCH.
- Destructive or financial submissions require explicit confirmation that restates the consequence and amount.
- Unsaved-changes protection is applied to composers; it is not applied to money confirmations.
- The application form keeps its draft in component state, saves the proposal first and then uploads files. Screening answers are validated against the question list and the required flags; unsaved-changes protection applies until the proposal is saved.


### 8.6 Payment Return and Polling

The money loop’s most delicate hand-off is between the gateway’s hosted page and the contract. The frontend treats the redirect as a hint to start looking, never as proof.

1. The client chooses Fund. The funding dialog shows agreed amount, client fee and total charge from the contract (snapshotted, BR-25) and creates an idempotency key.
2. POST /contracts/{id}/fund returns the gateway authorization URL. The app navigates the browser to it.
3. The gateway redirects back to /contracts/{id}/payment-return (Proposed route). Query parameters on this route are ignored for decisions.
4. The return page polls GET /contracts/{id} at a modest interval (Proposed: every 3 seconds, backing off to 10, for up to about 2 minutes; values are configurable; decided) while the contract is PENDING_FUNDING.
5. If the contract becomes ACTIVE, show success and link to the workspace. If the API reports a failed or abandoned payment, show the reason and offer Retry, which starts a new payment (each retry is a new payment on the backend, Database Design §2.13).
6. If time runs out while still pending, say so plainly: the payment may still complete, the user should not pay again, and the contract page will update. Offer a manual refresh and support contact with the reference.

> **Why: **Webhooks may arrive late or out of order, and a user may close the tab at the gateway. The contract page therefore must be correct whenever it is opened, not only on the return route.


### 8.7 Staleness and Concurrency Conflicts

- Another actor or a scheduled job can change a resource while it is open (client approval versus auto-release, staff action versus owner edit). Mutations can therefore return 409.
- On 409 the UI refetches, shows a non-blocking explanation of what changed, and re-renders the valid actions. It does not blindly retry.
- Queues in the console refetch on focus so that reviewers do not act on items already handled.


### 8.8 Session Bootstrap

1. On load the server layer resolves the session cookie and, if present, calls GET /me.
2. The result seeds the cache so first render knows abilities, profiles and profile statuses.
3. Route guards redirect unauthenticated users from private routes and users lacking the needed ability from the wrong surface. Guards are a UX convenience; the API enforces access.
4. A 401 at any time clears the session and returns the user to login with their destination remembered.


---

## 9. UI System and Standards


### 9.1 Purpose

This chapter defines the design system package, the standard states every screen handles, and the accessibility, responsiveness and localisation standards.


### 9.2 Design Tokens and Components

- Tokens (colour, type, spacing, radius, elevation, motion) are defined once in packages/ui and consumed through the Tailwind preset. Brand values come from the design workstream (FOI-05); a neutral placeholder token set is used until then.
- Components wrap accessible headless primitives: button, input, select, combobox, checkbox, radio, dialog, drawer, tabs, toast, tooltip, table, badge, banner, stepper, file uploader, money display, status badge, pagination controls.
- Both applications consume the same package. Console-only components (dense tables, filters) live in the package but are tree-shaken from the web app.
- Storybook (or equivalent) documents components and is the review surface for design (P1 if capacity is short).


### 9.3 Standard Screen States

| State | Requirement |
|---|---|
| Loading | Skeletons that match layout; no layout shift; delayed spinners for fast responses. |
| Empty | Explains why it is empty and offers the next action. |
| Error | Plain-language message, request reference, retry; never raw codes or stack traces. |
| Forbidden or gated | Explains the requirement (verify email, complete profile, await approval) and links to resolve it. |
| Stale or conflict | Refetched view with a short note about what changed. |
| Offline | Detects connectivity loss, preserves form input, retries when back online. |


### 9.4 Status Presentation

- Every status enumeration has one badge definition (label, colour, icon, explanation) in a shared map. Colour is never the only signal; each badge has text.
- Status labels are human text, not the stored value (for example Pending review). The stored value is available to support through a copyable reference.
- Available actions are derived from status, role and permissions in one function per entity (see the Frontend Data and State Design §5).


### 9.5 Accessibility

- WCAG 2.1 AA is the working target (Proposed). Automated checks (axe) run in component and end-to-end tests; manual keyboard and screen-reader checks are part of slice acceptance.
- All interactive elements are keyboard reachable with visible focus; dialogs trap and restore focus.
- Forms: visible labels, programmatic error association, error summaries, autocomplete attributes, correct input modes (numeric, tel, email).
- Colour contrast meets AA; text can scale to 200 percent; motion respects reduced-motion preferences.


### 9.6 Responsive and Low-Bandwidth Design

- Mobile first, with breakpoints defined in the tokens. The web app is fully usable at 360 px.
- Touch targets are at least 44 px. Money-critical buttons are never placed where accidental taps are likely.
- Images are resized and lazy-loaded; media from the API is requested at display size where supported. Fonts are limited and subsetted.
- Large lists are paginated, not infinite by default; admin tables virtualise rows.
- Heavy libraries are loaded only on the routes that need them.


### 9.7 Localisation

- Copy lives in message files keyed by feature, even though English is the only language at launch.
- Naira formatting through Intl; amounts displayed with the naira sign and two decimals.
- Phone inputs default to +234, accept local formats, and send E.164 (for example +2348012345678) as the API expects.
- Display time is Africa/Lagos. Addresses use state and city fields matching the API.


---

## 10. Security


### 10.1 Purpose

This chapter defines frontend security practices. It complements Backend Blueprint §10 and assumes the backend is the enforcement point for authentication, authorisation and validation.


### 10.2 Principles

- Never rely on the client for security. Hidden buttons and guarded routes are usability aids.
- Do not fetch restricted data unless the screen needs it; do not keep it afterwards.
- Treat all API data as untrusted for rendering: no raw HTML injection.
- Least privilege on the client: the console and the web app are separate origins and sessions.


### 10.3 Tokens and Sessions (Proposed)

The backend issues bearer tokens with abilities and expiry; refresh strategy and cookie-based SPA authentication are open (Backend OI-09). The options below are compared so the decision can be taken with the tech lead.

| Option | How it works | Pros | Cons |
|---|---|---|---|
| A. Server-held token (Proposed) | Next.js server layer stores the token in an httpOnly, Secure, SameSite cookie (or server session) and forwards API calls with the bearer header. | Token unreachable by page scripts; works with the backend as designed; same pattern for both apps. | Adds a proxy hop; server layer must be hardened; needs CSRF protection on same-origin mutations. |
| B. In-memory token | Token held in JavaScript memory only; user logs in again on reload. | No persistence; simple. | Poor experience without refresh tokens; still readable by injected scripts. |
| C. Local or session storage | Token stored in browser storage. | Simplest. | Readable by any script on the page. Not recommended. |
| D. Sanctum cookie SPA mode | Backend session cookies on a shared parent domain. | No token handling in the client. | Requires shared parent domain, CSRF setup and a backend change; open decision. |

- Under option A the session cookie is httpOnly, Secure and SameSite=Lax (or Strict where flows allow), with its lifetime aligned to token expiry (decided, FOI-01: 7 days idle and 30 days absolute for the marketplace; 30 minutes idle and 8 hours absolute for the console).
- CSRF: state-changing proxy routes require a CSRF token or a custom header check, plus Origin verification.
- Logout revokes the token on the backend and clears the cookie. A password change or suspension revokes all tokens; the client treats the next 401 as sign-out.
- Staff session: shorter lifetime, no “remember me”, re-authentication for sensitive finance actions (Proposed).


### 10.4 Staff Console Controls

- Staff login is two-step (password, then OTP). The OTP screen is not reachable without a valid first step.
- Navigation, buttons and tables reflect permissions from the API. Forbidden actions are hidden or disabled, and 403 responses are handled.
- The console is served from a separate origin and, where feasible, restricted by network policy (hosting decision, FOI-02).
- Every destructive staff action asks for a reason when the API accepts one; the UI never pre-fills reasons.


### 10.5 Browser Hardening

- Content Security Policy that disallows inline script where possible, allows only the app, the API and the gateway domains required, and reports violations.
- Standard security headers: HSTS, X-Content-Type-Options, frame-ancestors none (the payment page is a redirect, not an iframe), Referrer-Policy, Permissions-Policy.
- No dangerouslySetInnerHTML for user content. User text is rendered as text. Where rich text is ever introduced, it passes through a vetted sanitiser.
- External links to user-supplied URLs (portfolio links) use rel=noopener noreferrer.
- Third-party scripts are minimised and reviewed; analytics never receive restricted data.
- Dependencies are audited in CI and updated on a schedule.


### 10.6 Sensitive Data on the Client

| Class (Database Design Appendix B) | Frontend handling |
|---|---|
| Public: display name, headline, category, public attributes, job content, ratings | May be rendered on public pages and cached. |
| Internal: contract amounts and status, proposals, payment status, application answers, availability and files | Authenticated parties only. No public caching. Not sent to analytics. |
| Restricted: email, phone, address, KYC records, bank details, wallet and ledger data, audit logs | Shown only to the owner or authorised staff; masked by default (last four); not stored in browser storage; never logged or sent to the error tracker. |
| Secret: tokens, OTPs, keys | Never exposed to page scripts where avoidable; never logged; OTP fields cleared after use. |

- Error and analytics payloads pass through a scrubber that removes field values for forms flagged sensitive (identity number, account number, OTP, password).
- Autofill is disabled for identity number and OTP fields; password managers are supported for login and reset.
- Screenshots, session replay or similar tools are not used on authenticated or console pages unless sensitive fields are masked and legal approves (OI-11).


### 10.7 Payments Security

- Card and bank details are entered only on the gateway’s hosted page; GigsHive pages never see or transmit them.
- The browser trusts only API state for payment outcomes (BR-30).
- Redirect targets for the gateway come from the API response, not from URL parameters, to avoid open-redirect abuse; the app allow-lists the gateway host.
- Idempotency keys and disabled submit controls prevent double payment and double payout.


### 10.8 OWASP Considerations

| Risk | Frontend control |
|---|---|
| Injection and XSS | Framework escaping, no raw HTML, strict CSP, sanitisation if rich text is added. |
| Broken access control | Server enforces; client guards for UX; tests confirm forbidden screens fail closed. |
| Cryptographic failures | HTTPS only; no secrets in the bundle; no custom crypto. |
| Insecure design | Money flows reviewed against §8.6 and §7.6; threat review at Slice acceptance. |
| Security misconfiguration | Headers and CSP verified in CI; environment variables reviewed. |
| Vulnerable components | Dependency audit in CI; lockfile reviews; minimal dependencies. |
| Authentication failures | Generic login errors; throttling messages; session handling per §10.3. |
| Data integrity failures | Generated types; signed URLs; no trust of query-string flags. |
| Logging failures | Request ids on every error; scrubbed error reports. |
| SSRF | Not applicable to the browser; the Next.js proxy only forwards to the configured API origin. |


---

## 11. Testing Strategy


### 11.1 Purpose

The frontend’s riskiest behaviour is wrong money presentation and wrong access presentation. Tests are weighted accordingly.


### 11.2 Testing Levels

| Level | Tooling (Proposed) | What it covers |
|---|---|---|
| Static | TypeScript, ESLint, Prettier | Types, boundaries, formatting. |
| Unit | Vitest | Money and date utilities, schemas, status maps, action-availability functions. |
| Component | Testing Library, axe | Components and screens with mocked API; accessibility checks; all standard states. |
| Contract | Generated types plus MSW handlers built from the spec | Handlers conform to the OpenAPI document so mocks cannot drift from the real API. |
| Integration | Vitest or Playwright against a staging API | Real API behaviour for P0 flows. |
| End to end | Playwright | Critical journeys in a browser, including mobile viewport. |
| Visual (optional) | Storybook snapshots | Design-system regressions (P1). |
| Performance | Lighthouse CI, bundle budgets | Regressions against budgets. |


### 11.3 Coverage Expectations

- Utilities that touch money, dates and idempotency: complete branch coverage.
- Every status map and action-availability function: every status and role combination.
- Every form: valid submit, each validation error, a mapped 422, a 409 and a network failure.
- Every screen: loading, empty, error, forbidden.
- Numeric coverage thresholds are set in FOI-07; the rules above take precedence over percentages.


### 11.4 Priority Scenarios

1. Register, verify email, create worker profile, submit, see rejection and resubmit.
2. KYC submission shows only last four characters afterwards; no identity number appears in any rendered response, stored state or error payload (automated check).
3. Client posts and publishes a job; worker proposes; duplicate proposal is blocked; client accepts.
4. Funding: idempotent submission, redirect, return with pending then ACTIVE; failed and abandoned payments; refresh and double-click safety; return page ignores a forged success query string.
5. Deliverable, revision request until limit, approval, auto-release occurring while the page is open (409 handling).
6. Add bank account with name resolution failure then success; payout over balance blocked; payout KYC gate; duplicate click creates one request.
7. Staff login with OTP; permission-limited navigation; forbidden actions return 403 gracefully; reject without reason is blocked.
8. Public pages show no private fields (address, restricted attributes).
9. Keyboard-only completion of registration, proposal submission and funding.
10. 401 mid-session returns to login and restores the destination.
11. Application job: the client sets application mode and screening questions; the worker submits answers, availability, portfolio samples and files; a missing required answer blocks submit; questions lock after the first proposal; an upload failure leaves a recoverable application; the client accepts an unpriced application by entering the agreed price.


### 11.5 Test Data and Mocking

- Fixtures are factories keyed to generated types, so schema changes fail compilation.
- MSW handlers are the shared mock layer for unit, component and local development, enabling the frontend to progress before backend slices ship (MVP Plan §6 slice order).
- Staging acceptance uses the backend’s sandbox payment and fake KYC providers; no real money or identity data is used outside production.
- No real personal data is used in fixtures.


---

## 12. CI/CD


### 12.1 Purpose

The pipeline keeps the main branch deployable and catches contract drift early.


### 12.2 Branching Strategy

- Trunk-based development with short-lived feature branches and pull requests (Proposed), mirroring the backend workflow.
- Every pull request is reviewed by the other frontend engineer; backend changes that affect the spec trigger a notification to the frontend channel.
- Preview deployments per pull request for design and QA review.


### 12.3 Pipeline Stages

1. Install with a frozen lockfile; restore caches.
2. Generate API types from the latest spec; fail on drift.
3. Lint, type-check and format check.
4. Unit and component tests with accessibility checks.
5. Build both applications; enforce bundle-size budgets.
6. Dependency audit and secret scan.
7. End-to-end tests on the preview build against staging or a mock API.
8. Deploy preview; on merge, deploy to staging; production by manual approval.


### 12.4 Environments

| Environment | API target | Purpose |
|---|---|---|
| Local | Mock service worker or local backend containers | Day-to-day development. |
| Preview | Staging API | Per-pull-request review. |
| Staging | Staging API with provider sandboxes | Slice acceptance and end-to-end runs. |
| Production | Production API | Live users. |


### 12.5 Quality Gates

- [ ] Types generated and unchanged from the committed output.
- [ ] No lint or type errors; no import-boundary violations.
- [ ] All tests pass; accessibility checks pass on changed screens.
- [ ] Bundle budgets respected.
- [ ] No high-severity dependency advisories without a documented exception.
- [ ] Pull request description references the task id and, where relevant, business-rule ids.


---

## 13. Deployment Strategy


### 13.1 Purpose

Hosting is undecided (FOI-02, aligned with Backend OI-08). This chapter states requirements so that the choice can be made against them.


### 13.2 Requirements

- Two independently deployable applications on separate origins (marketplace and console).
- Node runtime for server rendering and the session proxy; static assets served from a CDN.
- Edge or regional presence suited to users in Nigeria; low latency to the API region.
- Atomic deployments with instant rollback to the previous build.
- Per-environment configuration through environment variables; no secrets in the repository.
- Health endpoint for each application and uptime monitoring.


### 13.3 Configuration

| Setting | Notes |
|---|---|
| API base URL | Per environment; used only by the server layer for authenticated calls. |
| Public site URL | For metadata, canonical links and payment return URLs. |
| Session secret and cookie settings | Secret store only. |
| Allowed gateway redirect host | Allow-list for the hosted payment page. |
| Error tracker and analytics keys | Public keys in the client, private keys on the server. |
| Feature flags | Simple environment or config-driven flags for P1 modules and TBD policies. |


### 13.4 Release Process

1. Merge to main deploys to staging automatically.
2. Run the acceptance checklist for the slice on staging.
3. Promote to production with a manual approval. Money-flow changes require both frontend engineers and a backend reviewer to sign off.
4. Monitor error rates and web vitals for the first hour; roll back on regression.
5. Coordinate breaking API changes (v2) with the backend; v1 stays additive (Blueprint §9.3).


### 13.5 Observability

- Client error tracking with release version, route, request id and scrubbed context.
- Web-vitals reporting per route and device class.
- Business funnel events at coarse granularity (for example, funding started, funding returned as ACTIVE) containing no personal or financial values.
- Alerts on error-rate spikes, failed funding returns and elevated 401 or 5xx rates.


---

## 14. Performance and Scalability


### 14.1 Purpose

Performance affects conversion and trust, especially on mobile networks. Numeric targets are set in FOI-07; the working targets below guide design until they are confirmed.


### 14.2 Working Targets (Proposed)

| Metric | Working target | Notes |
|---|---|---|
| Largest Contentful Paint (public pages) | Under 2.5 s on a mid-range phone, 4G | Server rendering and image sizing. |
| Interaction responsiveness | Good threshold of web vitals | Avoid long tasks on routes. |
| Initial JavaScript per route | Budget set in CI (FOI-07) | Route-level splitting. |
| Time to usable discovery results | Fast first page, cached second view | Cursor pagination. |


### 14.3 Techniques

- Server rendering with revalidation for public pages; client rendering behind authentication.
- Route-level code splitting; dynamic imports for heavy components (uploader previews, charts).
- Prefetch likely next routes (job detail from list) on intent.
- Query cache deduplicates requests; list results reuse detail data where shapes match.
- Image optimisation, lazy loading and explicit dimensions.
- Self-hosted, subsetted fonts with fallback stacks.
- Virtualised rows for large console tables.


### 14.4 Scaling the Team and Codebase

- Feature modules and import rules allow more engineers to join without collisions.
- Shared packages can be extracted for a future native app or third-party client.
- If the console grows significantly it can already deploy on its own cadence.


---

## 15. Engineering Standards


### 15.1 Purpose

These standards keep the code consistent regardless of who wrote it.


### 15.2 Coding Standards

- TypeScript strict mode; no any without a justified comment; no non-null assertions in feature code.
- Functional components and hooks; derive state instead of duplicating it.
- Small components; extract logic to hooks and pure functions that can be unit tested.
- No business logic in route files; no direct fetch outside the API client.
- Prefer composition over configuration flags on components.
- Accessibility attributes are part of the component, not an afterthought.


### 15.3 Error and Logging Standards

- Throw typed errors from the API wrapper; catch them at the hook or boundary level.
- Each route group has an error boundary with a friendly fallback and a request reference.
- Log structured events with route, release and request id; never log values from sensitive fields.
- No console output in production builds beyond the structured logger.


### 15.4 Git Workflow and Code Review

- Small pull requests tied to one task id; description states what, why and how it was tested.
- Reviewer checklist: boundaries respected, states handled, accessibility checked, no sensitive data in rendering or logs, money handled through utilities, OpenAPI types regenerated.
- Conventional, imperative commit messages.
- Decisions that change this Blueprint are recorded as an architecture decision note and the Blueprint is updated in the same pull request.


### 15.5 Documentation Standards

- Each feature has a short README: purpose, routes, API used, states, rules.
- This Blueprint, the Frontend Data and State Design and the Frontend MVP Plan are updated when decisions change.
- Runbooks cover deployment, rollback and incident response for the money screens.


---

## 16. Changelog and Open Items


### 16.1 Document History

| Version | Date | Summary |
|---|---|---|
| 1.0 (Draft) | October 2026 | Initial draft: architecture, stack (Proposed), feature modules, API integration, state, security, testing, delivery and standards. |
| 1.1 (Draft) | November 2026 | Aligned with Backend Blueprint v1.1 and Database Design v1.1: job applications as proposals on application-mode jobs (FD-09, BR-16 to BR-18, §6.8, §6.9), several profiles per user (FD-10). Every open question now carries a planning default (§16.3, §16.4). Employer vacancies and candidate profiles from the Careers design proposal are recorded as not planned. |


### 16.2 Proposed Decisions Awaiting Confirmation

| ID | Proposal | Where |
|---|---|---|
| PFD-01 | Next.js App Router monorepo with two applications | §4.4, FD-01 |
| PFD-02 | Server-held token behind a session proxy (option A) | §10.3, FD-04 |
| PFD-03 | TanStack Query for server state; no global client store by default | §8 |
| PFD-04 | Zod plus React Hook Form for forms | §8.5 |
| PFD-05 | Tailwind and headless primitives for the design system | §9.2 |
| PFD-06 | WCAG 2.1 AA as the working accessibility target | §9.5 |
| PFD-07 | Payment return polling parameters | §8.6 |
| PFD-08 | Application files upload after the proposal is saved, with per-file retry | §6.9, §7.8 |
| PFD-09 | Unpriced applications: the client enters the agreed price in the accept dialog (Backend OI-15) | §6.9, §6.10 |


### 16.3 Open Items

| # | Question | Decision (planning default) | Confirmed by |
|---|---|---|---|
| FOI-01 | Token handling and session lifetime (Backend OI-09). | Server-held session cookie. Each Next.js app keeps the Sanctum bearer token on the server and sets an opaque HttpOnly, Secure, SameSite=Lax cookie; the browser never sees the token. Marketplace session: 7 days idle, 30 days absolute. Console session: 30 minutes idle, 8 hours absolute, mandatory OTP. No client-side refresh in the MVP: a 401 clears the session and returns to login with the destination restored. | Tech lead |
| FOI-02 | Node and framework versions, hosting, CI provider, error tracker. | Node 24 LTS, the current stable Next.js major with React 19, TypeScript strict, pnpm and Turborepo. Two separate hosting projects on separate domains. GitHub Actions for CI. Sentry for errors and web vitals, with a scrubbing filter. Versions are pinned in .nvmrc and package.json at kickoff. | Tech lead |
| FOI-03 | Exact response shapes (funding, /me, uploads, payouts, own-resource reads). | The generated OpenAPI document is authoritative. Until it covers a shape, the frontend builds against the shapes in the Data and State Design and mocks them. Endpoints the frontend needs that Backend Blueprint §9.9 does not list are raised as requests R1 to R14 in Data and State Design Appendix C. | Backend and frontend |
| FOI-04 | Fee and total preview before contract creation. | No preview before the contract exists. Fees are calculated once when the contract is created (BR-25) and shown from the contract. The accept dialog says that fees are added when the contract is created. | Product owner |
| FOI-05 | Design deliverables and brand tokens. | A neutral placeholder token set (Tailwind preset) is used until brand tokens arrive. Tokens are due by the end of Slice 0; screens are delivered one slice ahead in Figma. Components follow the tokens, so brand changes need no screen rework. | Product owner and design |
| FOI-06 | Whether one user may hold both profile types (Backend OI-05). | Yes. One user may hold a client and a worker profile on one login. The profile switcher appears whenever the user has more than one profile; suspension stays per profile (BR-04). | Product owner |
| FOI-07 | Numeric performance budgets and test coverage thresholds. | Public pages on a mid-range phone over 4G: LCP at most 2.5 s, INP at most 200 ms, CLS at most 0.1. First-load JavaScript at most 170 KB gzipped on public pages and 250 KB on authenticated pages. Coverage: 100 percent of branches in the money utility, state machines and availableActions functions; 80 percent of lines in shared packages; 70 percent in features. | Tech lead |
| FOI-08 | Analytics and session-replay tooling, and what legal permits (Backend OI-11). | Cookieless, page-level analytics with no personal data. No session replay in the MVP. Restricted and Internal data is never sent to analytics or the error tracker. Counsel confirms before public launch. | Owner and counsel |
| FOI-09 | Languages beyond English at launch. | English only at launch. All copy is externalised so Nigerian Pidgin, Yoruba, Hausa and Igbo can follow without code changes. | Product owner |

> **How to use these decisions: **Each question above has a planning default so work is not blocked. The person named in the last column confirms or changes it; a change is a one-line edit here and in the Data and State Design. Defaults that touch the backend are repeated in §16.4.


### 16.4 Assumed Defaults for Backend Open Items

These are the backend’s open items (Backend Blueprint §16.3 and Database Design §7) with the default the frontend builds to. Values are configuration read from the API; the interface never hard-codes them.

| # | Question | Frontend planning default | Owner |
|---|---|---|---|
| OI-01 | Fee model values, rounding, payout fees. | Planning values for staging only: worker service fee 10 percent, client fee 0 percent, half-up rounding to the kobo, no payout fee. All values are configuration; the client never calculates them. | Product owner |
| OI-02 | Review window, revision limit, auto-release. | Review window 7 days; 2 revisions; funds auto-release when the window ends without a decision (BR-22). | Product owner |
| OI-03 | Refund policy, client fee refundability. | Full refund of the escrowed amount when a contract is cancelled before any deliverable is submitted. After the contract is ACTIVE and work has been delivered, only a dispute outcome (P1) refunds. The client fee is not refunded once the contract is ACTIVE. Counsel confirms the wording. | Product owner and legal |
| OI-04 | KYC provider and required identifiers; client profile review. | Workers submit BVN or NIN plus a government ID document. Clients need no KYC and no staff review: a client profile is ACTIVE once the email is verified. A fake provider with a manual staff review path is used until a provider is chosen. | Product owner and tech lead |
| OI-05 | One user holding both a client and a worker profile. | Allowed. See FOI-06. | Product owner |
| OI-06 | Payout processing: automatic or staff-approved. | Automatic below a configurable threshold. Staff approval above NGN 500,000 and for the first payout to a new bank account. | Product owner and finance |
| OI-07, OI-08, OI-12 | SMS, email and storage providers; hosting and CI; PHP and Laravel versions. | No frontend dependency: the frontend talks only to the API. Frontend hosting and CI are decided in FOI-02. | Tech lead |
| OI-09 | Cookie-based SPA auth versus bearer tokens. | Bearer tokens on the API (backend default); the web apps hold them server-side behind a session cookie (FOI-01). No shared parent domain is needed. | Tech lead and frontend |
| OI-10 | Pre-publication moderation of jobs. | Off at launch. Jobs publish immediately and staff remove after publication or after a report. It is switchable by configuration; the interface shows any extra status the API returns using a neutral default. | Product owner |
| OI-11 | Legal review: terms, privacy, data protection, escrow model. | Counsel review before public launch. The interface uses factual wording and makes no legal claims about escrow. | Owner and counsel |
| OI-13 | Numeric non-functional targets and rate limits. | Frontend budgets in FOI-07. The interface handles 429 with a cooldown message and never retries automatically. | Tech lead |
| OI-14 | Confirm the P0, P1 and Later split. | Confirmed as documented, with job application submission in P0 Slice E (Backend v1.1). | Product owner |
| OI-15 | Pricing flow for job applications without a price. | The client enters the agreed price in the accept dialog. It is sent with the accept request (agreed_amount_kobo, required when the proposal has no amount, within the job’s limits) and becomes the contract amount; the proposal is unchanged. The worker sees the amount on the PENDING_FUNDING contract and may cancel it there. This needs backend support (request R7). | Product owner |
| OI-16 | Screening-question and attachment limits; SHORTLISTED status. | Up to 5 screening questions (text, required flag); each answer up to 2,000 characters. Up to 5 uploaded files, each up to 10 MB (PDF, DOC, DOCX, PNG, JPG, WebP), and up to 5 portfolio samples. No SHORTLISTED status in the MVP. Status maps have a default entry, so adding it later needs no screen change. | Product owner |


---

## Appendix A: Referenced Documents

| Document | Used for |
|---|---|
| Backend Engineering Blueprint v1.1 | API conventions (§9), business rules (§3.5, BR-16 to BR-18 for applications), security (§10), module specifications (§6). |
| Database Design Documentation v1.1 (Draft) | Entities, enumerations (Appendix A), data sensitivity (Appendix B). |
| MVP Scope and Implementation Plan v1.1 (Draft) | Backend priorities, slices and acceptance criteria; slice order the frontend follows. |
| Frontend Data and State Design Documentation v1.1 | Types, keys, routes, UI state machines. |
| Frontend MVP Scope and Implementation Plan v1.1 | Frontend slices, tasks and acceptance. |


---

## Appendix B: Glossary

| Term | Meaning |
|---|---|
| Application | A proposal on a job in application mode: cover letter, optional price, screening answers, availability, portfolio samples and files. |
| Artisan / Creator | Worker types: physical trades versus digital professionals. |
| Contract | The agreement created from an accepted proposal; the business entity, distinct from programming interfaces. |
| Escrow | The platform’s recorded obligation to hold a contract’s funds until release or refund. |
| Idempotency key | A client-generated value that makes a repeated financial request return the original result. |
| Kobo | One hundredth of a naira; the integer unit for all money. |
| KYC | Know your customer: identity verification. |
| Payout | A withdrawal from a worker’s wallet to a bank account. |
| Session proxy | The server-side layer in each Next.js app that attaches the token and forwards API calls. |
| Signed URL | A short-lived link to a private file. |
| Surface | A deployed frontend application. |
| Wallet | A worker’s earned balance, derived from an append-only ledger. |


---

*END OF GIGSHIVE FRONTEND ENGINEERING BLUEPRINT v1.1 (DRAFT)*

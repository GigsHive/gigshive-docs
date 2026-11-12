# MVP Scope & Implementation Plan

*What the GigsHive frontend builds first, in what order, and how we know it is done*

**Version 1.1 (Draft) · Frontend Engineering Team**

Initial draft. Defines the frontend MVP scope, delivery priorities, feature-module ownership, build slices aligned to the backend slices, task catalogue and acceptance criteria for the GigsHive web application and staff console. Scope and priorities follow the backend MVP plan and are proposals pending confirmation by the product owner. No calendar dates are given: sizing is relative until the team confirms estimates. Version 1.1 aligns the plan with Backend v1.1 (job applications in Slice E) and gives every decision a planning default.

## Document control

| Item | Value |
|---|---|
| Document | GigsHive Frontend MVP Scope & Implementation Plan |
| Version | 1.1 (Draft) |
| Status | Draft: scope and priorities pending confirmation |
| Date | November 2026 |
| Owner | Frontend Engineering Team |
| Team | 2 frontend engineers; 2 backend engineers (providers of the API); design workstream (FOI-05) |
| Related documents | Frontend Engineering Blueprint v1.1; Frontend Data and State Design Documentation v1.1; Backend Engineering Blueprint v1.1; Database Design Documentation v1.1 (Draft); MVP Scope & Implementation Plan v1.1 (Draft) |
| Implementation status | Planning only. No code has been written. |

## Contents

- [1. Purpose and Scope](#1-purpose-and-scope)
- [2. MVP Definition](#2-mvp-definition)
- [3. Feature Priorities](#3-feature-priorities)
- [4. Module Map](#4-module-map)
- [5. Team and Ownership](#5-team-and-ownership)
- [6. Build Slices](#6-build-slices)
- [7. Slice Dependency Graph](#7-slice-dependency-graph)
- [8. Task Catalogue](#8-task-catalogue)
- [9. Shared Interfaces and Cross-Feature Communication](#9-shared-interfaces-and-cross-feature-communication)
- [10. Definition of Done](#10-definition-of-done)
- [11. Acceptance Criteria](#11-acceptance-criteria)
- [12. Risks and Mitigations](#12-risks-and-mitigations)
- [13. Out of Scope and Open Items](#13-out-of-scope-and-open-items)
- [14. Changelog](#14-changelog)


---

## 1. Purpose and Scope

This plan turns the architecture in the Frontend Engineering Blueprint and the model in the Frontend Data and State Design into a deliverable sequence of work. It defines what is in the frontend MVP, what comes later, who builds what, in what order, and what “done” means. It deliberately mirrors the slice structure of the backend MVP plan so that every frontend slice has a matching backend slice to integrate with.


### 1.1 What This Plan Covers

- Frontend scope only: the marketplace web app and the staff console, including the shared packages (API client, design system, utilities, test tooling).
- Priorities for every intended feature, so that nothing is forgotten and nothing unplanned slips into the MVP.
- Build slices, task catalogue, dependencies, ownership and acceptance criteria.


### 1.2 What It Does Not Cover

- Backend implementation (see the backend MVP plan).
- Brand identity, visual design artefacts and copywriting, which are produced by the design workstream and consumed here (§13).
- Native mobile applications, marketing sites and help-centre content.
- Calendar dates. These are set after the team confirms sizing (§8.1).

> **Status of this plan: **Everything here is a proposal derived from the backend plan and the product description. The product owner confirms scope and priorities (backend OI-14). Items depending on undecided policies are flagged TBD.


---

## 2. MVP Definition


### 2.1 Definition

The frontend MVP is the smallest user interface that lets real people complete the core marketplace loop with real money, and lets staff operate it safely:

1. A client registers, verifies email and creates a profile; posts and publishes a job.
2. A verified worker finds the job and submits a proposal or job application.
3. The client accepts, funds the contract through the gateway’s hosted page, and sees the contract become active only after the backend confirms payment.
4. The worker delivers; the client approves, requests a revision, or the review window lapses.
5. The worker sees the wallet credited, adds a bank account and withdraws.
6. Staff verify users, moderate content and oversee every financial step in the console.


### 2.2 MVP Principles

- The money loop comes first. Anything that does not serve it is P1 or later.
- Honest money screens. Amounts, fees and statuses come from the API; the redirect from the gateway is never treated as proof of payment.
- Build against the contract, not the calendar. The generated types and mocks let frontend work proceed before each backend slice ships; integration is verified on staging.
- Policy is configuration. Undecided values (fees, windows, limits) are read from the API, so screens never block on a business decision.
- Every slice is demonstrable. Each slice ends with something the backend team and product owner can click through on staging.
- Accessible and mobile first from the first slice, not retrofitted.


### 2.3 MVP Success Criteria

- [ ] A complete funded job is taken from posting to worker payout in the staging environment through the user interface, using provider sandbox accounts.
- [ ] No restricted field is rendered, stored in the browser or sent to logs and analytics outside the permitted screens (automated tests).
- [ ] Every money action is protected against double submission (tests for double click, retry and refresh).
- [ ] The funding return page ignores forged query strings and is correct when the contract is opened later.
- [ ] Staff can review profiles and verifications, moderate jobs, and see payments, escrow and payouts in the console, with permission-aware navigation.
- [ ] The web app meets the accessibility and performance targets agreed in the Blueprint for the critical journeys.
- [ ] Frontend types are generated from the final OpenAPI specification with no drift.


---

## 3. Feature Priorities


### 3.1 Priority Definitions

| Priority | Meaning |
|---|---|
| P0 | MVP core. Required for the money loop and for safe operation. Must ship. |
| P1 | MVP extended. Desired for launch quality; scheduled immediately after P0 and may ship with it if capacity allows. |
| P2 | Post-launch improvements already understood but not required for launch. |
| Later | Planned and designed for, but unscheduled. |


### 3.2 P0: MVP Core

| Feature | Feature module | Surface | Why it is P0 |
|---|---|---|---|
| Register, email and phone OTP, login, reset, session | auth | web | Entry point for every user. |
| Staff login with OTP; permission-aware console shell | auth, admin-ops | admin | Needed to approve users and operate the platform. |
| Profile wizard, submit, status banners | profiles | web | Marketplace identity and trust gate. |
| KYC submission and tracking | verification | web | Worker trust and payout eligibility. |
| Uploads with visibility and signed URLs | media | shared | KYC, job files, deliverables. |
| Category picker and filters | catalog | web | Required to post and find jobs. |
| Job discovery, composer (priced or application mode, screening questions) and lifecycle | jobs | web | Demand side of the marketplace. |
| Proposals and job applications: submit (answers, availability, samples, files), edit, withdraw, review, accept | proposals | web | Supply side. |
| Contract workspace, deliverables, revisions, approval, cancellation | contracts | web | The agreement lifecycle. |
| Funding hand-off, return handling | payments | web | Funds in. |
| Wallet, bank accounts, payouts | wallet | web | Funds out. |
| Review queues, finance views, configuration, audit, dashboards | admin-ops | admin | Operability and accountability. |


### 3.3 P1: MVP Extended

| Feature | Feature module | Notes |
|---|---|---|
| Notifications (in-app inbox, preferences) | notifications | Until built, status is visible on dashboards. |
| Messaging between client and worker | messaging |  |
| Reviews and ratings | reviews | Review prompt after completion; ratings on profiles. |
| Disputes with escrow freeze and resolution | disputes | Until built, the interface directs users to support. |
| Support tickets | support |  |
| Subscription plans and proposal connects | subscriptions | Prices and allowances are set with the Subscriptions module (P1). |
| Request for Quote (RFQ) | jobs, proposals | Reuses existing screens. |
| Skills taxonomy | catalog |  |


### 3.4 P2 and Later

| Feature | Priority | Notes |
|---|---|---|
| Contact-detail leakage warnings in messages | P2 | Depends on backend moderation enhancement. |
| Authenticator-app (TOTP) enrolment UI for staff | P2 |  |
| Paid add-ons (featured jobs, extended review, extra revisions) | Later | Space reserved in contract and job screens. |
| Milestone escrow and part-payment | Later | Extends the contract workspace. |
| Additional payment providers | Later | Funding screen is provider-neutral. |
| Employer vacancies, candidate CV profiles, hiring pipeline, resume parsing (Careers) | Later | Not in Backend v1.1. /vacancies and /careers are reserved. Job applications use the worker profile (P0, Slice E). |
| Native mobile apps; public API | Later | Shared packages keep this open. |
| Additional languages | Later | Copy is externalised from day one. |

> **Confirmation needed: **This split mirrors the backend proposal and is not yet confirmed (backend OI-14). Please move features between tiers as needed.


---

## 4. Module Map

Each feature module, its priority, proposed owner and the shared pieces and backend modules it depends on. Owners are role placeholders: FE1 and FE2 are the two frontend engineers, paired with backend Dev A and Dev B respectively.

| Module | Priority | Owner (Proposed) | Depends on (frontend) | Backend module |
|---|---|---|---|---|
| Shared packages (ui, utilities, api-client, testing) | P0 | FE1 (ui, utilities), FE2 (api-client, testing) | — | Shared kernel |
| Session proxy and infrastructure | P0 | FE2 | api-client | Identity |
| auth | P0 | FE1 | Shared, session proxy | Identity |
| admin-ops (console) | P0 | FE2 (shell, queues), FE1 (operations) | auth, ui, tables | Administration |
| media | P0 | FE2 | ui | Media |
| catalog | P0 | FE1 | ui | Catalog |
| profiles | P0 | FE1 | auth, media, catalog | Profiles |
| verification | P0 | FE1 | profiles, media | Verification |
| jobs | P0 | FE1 | profiles, catalog, media | Jobs |
| proposals | P0 | FE1 | jobs, profiles | Proposals |
| payments (funding UI) | P0 | FE2 | Shared money components, session | Payments and Escrow |
| wallet | P0 | FE2 | Money components, verification | Wallet and Payouts |
| contracts | P0 | FE2 (FE1 on proposal acceptance and deliverables) | proposals, payments, wallet, media | Contracts |
| notifications, messaging, reviews, support | P1 | FE1 | All emitters | P1 modules |
| disputes, subscriptions | P1 | FE2 | contracts, payments | P1 modules |


---

## 5. Team and Ownership


### 5.1 Roles

| Role | Responsibility |
|---|---|
| Frontend Dev 1 (FE1) | Owns the design system, shared utilities and the identity-to-proposals chain on the web app (auth, profiles, verification, catalog, jobs, proposals), console operations (finance read views, configuration, audit) and P1 social features. |
| Frontend Dev 2 (FE2) | Owns the API client, session proxy, CI/CD and hosting, uploads, the console shell and review queues, and the entire money chain on the web app (funding, contracts, wallet, payouts) plus P1 finance features. |
| Client-model owner | Reviews changes to the Frontend Data and State Design and to generated type usage. Assigned to one of the two engineers (default: FE1). |
| Backend Dev A and B | Provide the API slice by slice, keep the OpenAPI document current, and review frontend pull requests that change contract assumptions. |
| Designer(s) | Provide tokens, component specifications and screen designs ahead of each slice (FOI-05 default: tokens by the end of Slice 0). |
| Product owner | Confirms scope, priorities, copy for consequential actions and the open policy decisions (§13). |


### 5.2 Working Agreements

- Every pull request is reviewed by the other frontend engineer; money-flow changes also get a backend reviewer.
- A module has one owner but either engineer may change it with the owner’s review.
- Features use shared packages and each other’s public exports only; boundaries are enforced by lint and tests.
- Client-model changes start by amending the Frontend Data and State Design, then the code.
- API assumption changes are raised with the backend team in the same pull request thread; the spec is the arbiter.
- No slice is accepted without keyboard and accessibility checks on its screens.
- Frontend does not depend on unmerged backend behaviour: unfinished endpoints are mocked behind the same generated types.

> **Capacity: **With two frontend engineers, Slices F and G (funding and wallet UI) run in parallel with Slices A to E. FE2 also carries the console shell and early review queues, which makes FE2 the more loaded engineer through Slices A to D. Slice H is the first point where both tracks must meet. That is the main schedule risk (§12).


---

## 6. Build Slices

Work is organised in vertical slices that mirror the backend slices, so each frontend slice has a backend counterpart. Each slice ends with demonstrable, tested behaviour. Slices A to K make up the P0 MVP; Slices L onward are P1.

| Slice | Name | Contents | Backend slice | Primary owner |
|---|---|---|---|---|
| 0 | Foundation | Monorepo, CI, two app shells, design tokens and base components, API client generation and mocks, session proxy, shared utilities, error and state patterns, test and observability baseline. | 0 | FE1 + FE2 |
| A | Auth and session | Register, OTP, login, reset, session bootstrap and guards; console shell with staff login and OTP. | A | FE1 (web), FE2 (console) |
| B | Profiles, Media, Catalog | Uploader, category picker, profile wizard with type-specific attributes, submit and status banners, public worker browse, console profile review. | B | FE1 (FE2: media, console) |
| C | Verification | KYC centre, write-only submission, private documents, status tracking, console verification review. | C | FE1 (FE2: console) |
| D | Jobs | Discovery with URL-state filters, job detail, composer, lifecycle, console moderation. Application mode choice and screening-question editor in the composer. | D | FE1 |
| E | Proposals | Proposal form, my proposals, client review and rejection. Acceptance completes in Slice H. Includes job applications: answers, availability, portfolio samples, files, and client review of them. | E | FE1 |
| F | Funding and payments UI | Money components, funding dialog with idempotency, payment return page with bounded polling, status and action framework. | F | FE2 |
| G | Wallet and bank accounts | Wallet and statement, bank accounts with name resolution and write-only handling, gates. | G | FE2 |
| H | Contracts and escrow | Accept proposal, contract workspace, deliverables, revisions, approval, review deadline, cancellation, conflict handling. | H | FE2 (FE1: acceptance and deliverables) |
| I | Payouts | Payout request and history, failure and reversal messaging, optional console approval. | I | FE2 |
| J | Console operations | Operational tables, failed webhooks, reconciliation, configuration, audit viewer, dashboards, categories, staff accounts. | J | FE1 |
| K | Hardening and MVP acceptance | End-to-end scenarios, security, accessibility and performance reviews, staging acceptance, handover, production readiness. | K | FE1 + FE2 |
| L–R | P1 slices | Notifications, Messaging, Reviews, Disputes, Support, Subscriptions and connects, RFQ, Skills. | L–R | FE1 / FE2 |


---

## 7. Slice Dependency Graph

Solid arrows are hard dependencies between frontend slices. The dashed arrow is a soft dependency: proposal eligibility messaging can use verification status once it exists. Every frontend slice also depends on its backend counterpart for integration on staging, but not for development, because mocks generated from the endpoint catalogue and the OpenAPI document stand in until the real endpoint ships.

![Figure 1. P0 frontend slice dependencies (green: foundation, amber: money chain, red: convergence point, purple: acceptance)](figs/mvp_fig_p10.png)

*Figure 1. P0 frontend slice dependencies (green: foundation, amber: money chain, red: convergence point, purple: acceptance)*

- Slices F and G depend only on Slice 0 and can start as soon as the foundation exists, in parallel with Slices A to E.
- Slice H is the convergence point: it needs Proposals (E), Funding UI (F) and Wallet UI (G).
- Slice K cannot start until Payouts (I) and Console operations (J) are complete.
- The console shell (Slice A) is a hard dependency of every console queue, which is why the review queues for profiles, verifications and jobs are delivered inside Slices B, C and D: staff must be able to approve users for the marketplace loop to be demonstrated on staging.


---

## 8. Task Catalogue


### 8.1 Reading the Catalogue

- Size is relative effort: S small, M medium, L large. Calendar estimates are set after the team reviews sizes together.
- Owner is a proposal; either engineer may swap. FE1 and FE2 are defined in §5.1.
- Depends on lists blocking tasks. Where a task needs a backend endpoint that has not shipped, it proceeds against mocks (FE-005) and is verified on staging when the endpoint lands.
- Policy-dependent tasks read values from the API and use placeholders until the decision is made (§13).


#### Slice 0: Foundation

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-001 | Monorepo (pnpm workspaces), TypeScript strict, ESLint, Prettier, PR template | Shared | FE1 | — | S |
| FE-002 | Next.js application skeletons for web and admin: layouts, environment config, providers | Shared | FE1 | FE-001 | M |
| FE-003 | CI pipeline: install, lint, types, tests, build, audit, secret scan, bundle budgets | Infra | FE2 | FE-001 | M |
| FE-004 | API client package: OpenAPI type generation, drift check, fetch wrapper (envelope, errors, request id, idempotency header support) | api-client | FE2 | FE-002 | L |
| FE-005 | Mock layer: MSW handlers from the spec and endpoint catalogue; typed fixture factories | testing | FE2 | FE-004 | M |
| FE-006 | Design tokens, Tailwind preset, base components (button, inputs, dialog, toast, badge, banner, stepper) | ui | FE1 | FE-002 | L |
| FE-007 | Shared utilities: money parse and format, dates (Africa/Lagos), ids, idempotency-key helper, status-map framework | Shared | FE1 | FE-001 | M |
| FE-008 | Session proxy layer: server-held session, token attach, CSRF, logout (per FOI-01) | Session | FE2 | FE-004 | L |
| FE-009 | Error boundaries and standard screen states: loading, empty, error, forbidden, not found | Shared | FE1 | FE-006 | M |
| FE-010 | Import-boundary lint rules and architecture tests | Shared | FE1 | FE-002 | S |
| FE-011 | Observability: error tracker hook, web vitals, request-id surfacing, log and payload scrubber | Infra | FE2 | FE-002 | S |
| FE-012 | Test tooling: Vitest, Testing Library, axe, Playwright skeleton | testing | FE2 | FE-003 | M |


#### Slice A: Auth and Session

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-013 | Register and email OTP verification screens | auth | FE1 | FE-006, FE-008 | M |
| FE-014 | Login and logout, return path handling, throttling messages | auth | FE1 | FE-008 | M |
| FE-015 | Forgot, reset and change password | auth | FE1 | FE-014 | S |
| FE-016 | Phone verification and account settings | auth | FE1 | FE-013 | S |
| FE-017 | Session bootstrap: /me seeding, route guards, 401 handling, verify-email prompts | auth | FE2 | FE-008 | M |
| FE-018 | Console shell: layout, permission-aware navigation, staff login with OTP | admin-ops | FE2 | FE-008 | L |
| FE-019 | Role-aware web dashboard shell with status banners | auth | FE1 | FE-017 | S |


#### Slice B: Profiles, Media and Catalog

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-020 | Media uploader and signed-URL file viewer (visibility-aware, progress, retry) | media | FE2 | FE-006 | L |
| FE-021 | Category tree picker and filter chips | catalog | FE1 | FE-004 | S |
| FE-022 | Profile wizard with per-type attribute forms and Zod schemas | profiles | FE1 | FE-021 | L |
| FE-023 | Submit for review, completeness checklist, status banners and rejection resubmit | profiles | FE1 | FE-022 | M |
| FE-024 | Public worker browse and detail pages (server rendered, public fields only) | profiles | FE1 | FE-021 | M |
| FE-025 | Console: profile review queue and detail with approve, reject, suspend, reinstate and reasons | admin-ops | FE2 | FE-018 | M |


#### Slice C: Verification

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-026 | Verification centre: required checks from the API, status tracking | verification | FE1 | FE-023 | M |
| FE-027 | KYC submission with write-only identifier and private documents | verification | FE1 | FE-026, FE-020 | M |
| FE-028 | Console: verification review queue with masked data and signed document viewer | admin-ops | FE2 | FE-025, FE-020 | M |


#### Slice D: Jobs

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-029 | Discovery: filters, keyword search, URL state, cursor list, server rendering | jobs | FE1 | FE-021 | L |
| FE-030 | Job detail with public and owner variants | jobs | FE1 | FE-029 | M |
| FE-031 | Job composer: wizard, drafts, naira budget input, publish, application mode and screening questions | jobs | FE1 | FE-023, FE-007 | L |
| FE-032 | My jobs, close and cancel, removal reason display | jobs | FE1 | FE-031 | M |
| FE-033 | Console: job moderation with recorded removal reason | admin-ops | FE2 | FE-028 | S |


#### Slice E: Proposals

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-034 | Proposal and application form (create, edit, resubmit): price optional on application jobs, eligibility messaging | proposals | FE1 | FE-030, FE-026 | M |
| FE-035 | Worker proposals list and withdraw | proposals | FE1 | FE-034 | S |
| FE-036 | Client proposal and application review (answers, files), reject, accept confirmation with agreed-price entry for unpriced applications (completes in Slice H) | proposals | FE1 | FE-032, FE-073 | M |
| FE-073 | Screening answers, availability and portfolio samples: form sections, validation of required answers, client-side display | proposals | FE1 | FE-031, FE-034, GH-073 | M |
| FE-074 | Application attachments: upload after the proposal is saved, per-file progress and retry, signed-URL viewing for the client | proposals, media | FE1 | FE-020, FE-034, GH-074 | M |


#### Slice F: Funding and Payments UI

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-037 | Money components: MoneyDisplay, MoneyInput; exhaustive formatting and parsing tests | Shared | FE2 | FE-007 | M |
| FE-038 | Funding dialog: fee breakdown, idempotency key, redirect allow-list | payments | FE2 | FE-037, FE-008 | L |
| FE-039 | Payment return page: bounded polling, all states, timeout, forged-query-string test | payments | FE2 | FE-038 | L |
| FE-040 | Status badge and action-availability framework for contracts and payments | Shared | FE2 | FE-009 | M |


#### Slice G: Wallet and Bank Accounts

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-041 | Wallet overview and statement (infinite query, as-returned balances) | wallet | FE2 | FE-037 | M |
| FE-042 | Bank accounts: bank list, resolve, confirm name, save, delete; write-only number | wallet | FE2 | FE-037 | L |
| FE-043 | Verification and balance gates on wallet screens | wallet | FE2 | FE-041, FE-026 | S |


#### Slice H: Contracts and Escrow

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-044 | Contract list and workspace shell: header, price and fee breakdown, timeline | contracts | FE2 | FE-040 | L |
| FE-045 | Accept-proposal flow end to end, navigation to the new contract | contracts | FE1 | FE-036, FE-044 | M |
| FE-046 | Deliverable submission with private uploads | contracts | FE1 | FE-044, FE-020 | L |
| FE-047 | Approve, request revision, review deadline display, refresh on auto-release | contracts | FE2 | FE-046 | L |
| FE-048 | Cancellation with configurable consequence copy | contracts | FE2 | FE-044 | M |
| FE-049 | Conflict (409) handling and focus refetch across the workspace | contracts | FE2 | FE-047 | M |


#### Slice I: Payouts

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-050 | Payout request: balance, verification gate, idempotency, fee and net from the API | wallet | FE2 | FE-041, FE-042 | L |
| FE-051 | Payout history and status tracking; failure and reversal messaging | wallet | FE2 | FE-050 | M |
| FE-052 | Console payout approval UI (only if adopted, OI-06) | admin-ops | FE2 | FE-050 | M |


#### Slice J: Console Operations

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-053 | Reusable console table and operational read views: contracts, payments, escrow, payouts | admin-ops | FE1 | FE-025 | L |
| FE-054 | Failed webhooks and reconciliation report views | admin-ops | FE1 | FE-053 | M |
| FE-055 | Platform configuration editor with previous-value display | admin-ops | FE1 | FE-018 | M |
| FE-056 | Audit-log viewer with filters | admin-ops | FE1 | FE-053 | S |
| FE-057 | Dashboard aggregates, category management, staff accounts | admin-ops | FE1 | FE-053 | M |


#### Slice K: Hardening and MVP Acceptance

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-058 | End-to-end money-loop Playwright scenarios, including failure paths and mobile viewport | All | FE1+FE 2 | FE-051, FE-057 | L |
| FE-059 | Security review: access-matrix tests, no restricted data in DOM, storage or logs, CSP and headers | All | FE1+FE 2 | FE-051 | L |
| FE-060 | Accessibility audit: keyboard-only flows, screen-reader pass, fixes | All | FE1 | FE-058 | M |
| FE-061 | Performance baseline: Lighthouse runs, bundle budgets, low-end device testing | All | FE2 | FE-029 | M |
| FE-062 | Staging acceptance with provider sandbox accounts | payments | FE2 | FE-058 | M |
| FE-063 | Frontend handover, runbook, final OpenAPI sign-off with the backend team | All | FE1 | FE-058 | M |
| FE-064 | Production readiness: hosting, environments, headers, monitoring, rollback rehearsal | Infra | FE2 | FE-062 | L |


#### P1 Slices (L to R)

| ID | Task | Module | Owner | Depends on | Size |
|---|---|---|---|---|---|
| FE-065 | Slice L: Notifications inbox, unread badge, preferences | notifications | FE1 | FE-064 | L |
| FE-066 | Slice M: Messaging | messaging | FE1 | FE-065 | L |
| FE-067 | Slice N: Reviews and ratings | reviews | FE1 | FE-064 | M |
| FE-068 | Slice O: Disputes (raise, evidence, timeline) and console handling | disputes | FE2 | FE-064 | L |
| FE-069 | Slice O: Support tickets | support | FE1 | FE-064 | M |
| FE-070 | Slice P: Subscriptions and connects | subscriptions | FE2 | FE-064 | L |
| FE-071 | Slice Q: Request for Quote reusing job and proposal screens | jobs | FE1 | FE-064 | M |
| FE-072 | Slice R: Skills pickers and matching display | catalog | FE1 | FE-064 | M |


---

## 9. Shared Interfaces and Cross-Feature Communication

Features interact only through shared packages and each feature’s public exports (Blueprint §5.4). The table lists the interfaces the P0 slices create. Consumers depend on the export, never on a feature’s internals.

| Export | Owner | Used by | Purpose |
|---|---|---|---|
| useSession(), SessionGuard | auth | All features | Current user, profiles, abilities, permissions; route gating. |
| apiClient and typed query helpers | api-client | Feature api/ folders | Calls, envelope, errors, idempotency. |
| MoneyDisplay, MoneyInput, formatMoney, parseNaira | Shared | jobs, proposals, contracts, payments, wallet, console | Single place for money presentation and input. |
| StatusBadge and status maps | Shared | All lifecycle features | Consistent labels and tones. |
| availableActions functions | Each entity’s feature | Screens in the feature | Derived, tested action sets. |
| Uploader, SignedFileLink | media | profiles, verification, jobs, proposals, contracts | Attach files and open private files. |
| CategoryPicker, CategoryFilter | catalog | profiles, jobs | Validate and choose categories. |
| useIdempotentMutation | Shared | payments, wallet, console refunds | Key per intent, safe retry, double-submit guard. |
| Invalidation helpers (invalidateContract and similar) | Each feature | Other features after mutations | Cross-feature cache refresh without sharing keys. |
| ConsoleTable | admin-ops | All console queues | Sorting, selection, pagination, virtual rows. |

> **Slice order and interfaces: **Proposal acceptance needs the contract screens, so it is completed in Slice H, not E. Slice E ships the accept confirmation and a navigation stub with a mocked contract so that Proposals can be tested before Contracts exists.


---

## 10. Definition of Done


### 10.1 Task Level

- [ ] Code merged to main through a reviewed pull request with a green pipeline.
- [ ] Tests written for new behaviour, including loading, empty, error and forbidden states and every status the screen can show; business-rule ids cited where relevant.
- [ ] Accessibility: axe checks pass; keyboard path verified; labels, focus and errors correct.
- [ ] Responsive at 360 px width for web screens; console usable on tablet.
- [ ] Generated types current; no hand-edited generated code; no use of any without justification.
- [ ] No restricted data in rendering beyond permitted screens, in browser storage, in logs or in analytics payloads.
- [ ] User-facing text externalised in the feature’s copy folder; error codes mapped to messages.
- [ ] Import boundaries respected; the Frontend Data and State Design updated if the client model changed.


### 10.2 Slice Level

- [ ] All slice tasks done; acceptance criteria (§11) demonstrated on staging against the real API.
- [ ] Backend counterpart reviewed the integration and confirmed contract assumptions.
- [ ] Design reviewed the implemented screens against the design workstream’s specifications.
- [ ] Blueprint, data design and this plan updated for decisions taken.
- [ ] Mocks updated to match the final spec so local development stays realistic.


### 10.3 Money-Related Work (Additional)

- [ ] Idempotency proven by tests: double click, retry after network error with the same key, refresh during in-flight request, and a changed body producing a new key.
- [ ] No client-side arithmetic produces any amount the user is charged, credited or paid.
- [ ] Confirmation dialogs restate the amount and the consequence before the action.
- [ ] Conflict (409) and stale-state paths tested, including auto-release occurring while the page is open.
- [ ] Polling is bounded, pauses when hidden and has a tested timeout state.
- [ ] Funding return handling is correct from a cold open of the contract page, and ignores forged query parameters.
- [ ] Write-only values (account numbers, identifiers) are absent from cache, storage, URLs and logs after submission.


---

## 11. Acceptance Criteria

| Slice | Acceptance criteria |
|---|---|
| 0 | CI green on an empty feature; a cross-feature import fails the architecture test; types regenerate from the spec and a stale commit fails; mocks serve the endpoint catalogue; both apps deploy a preview. |
| A | A user can register, verify email, log in and out, and reset a password; unverified users see the prompt and gated actions; a 401 returns to login and restores the destination; staff complete password and OTP and see navigation limited to their permissions. |
| B | A user can complete and submit a profile with type-specific attributes; status banners show pending, rejected (with reason and resubmit) and suspended; public worker pages never show private fields; uploads show correct visibility; staff can approve, reject and suspend with reasons. |
| C | A worker can submit verification; the identifier is never visible after submit and never appears in storage or logs; provider outage appears as “in review”; staff can review with masked data and signed documents. |
| D | An active client can compose, publish and close jobs; discovery filters and search sync to the URL and paginate by cursor; removal reasons are shown to owners; staff can remove with a reason. The composer offers priced or application mode and up to five screening questions, locked after the first proposal. |
| E | An active, verified worker can submit, edit and withdraw one proposal or application per job; on application jobs price and days are optional and required screening answers block submit; files upload after the proposal is saved with retry; ineligible users see the correct explanation; the client can review answers and files, reject, and sees the accept confirmation, including price entry for an unpriced application. |
| F | The funding dialog shows the contract’s snapshotted amounts; a payment completes in the sandbox and the contract shows ACTIVE only after the API says so; failed, abandoned and timed-out cases behave as specified; double submission is impossible; forged query strings change nothing. |
| G | Balance and statement match the API exactly; bank accounts resolve and require name confirmation before save; account numbers are masked afterwards; gates explain unverified KYC. |
| H | Accepting a proposal opens the contract; the worker can deliver only when ACTIVE; the client can approve or request revisions within the limit; the review deadline and auto-release are explained and the page refreshes correctly; cancellation shows consequences per configuration; conflicts resolve gracefully. |
| I | A payout request reserves funds (balance updates from the API), duplicates are impossible, and success, failure and reversal each show the correct status and message. |
| J | Staff can work every queue and see payments, escrow, payouts and failed webhooks; configuration changes show previous values and appear in the audit viewer. |
| K | The full money loop passes end to end on staging with sandbox accounts through the UI; security, accessibility and performance reviews pass; runbook and handover are delivered; production readiness checklist is complete. |


---

## 12. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Backend slices ship later than frontend needs them | Idle time; late integration surprises | Generated types and mocks from day one; staging integration checked per slice; weekly contract review with the backend team. |
| OpenAPI document incomplete or drifting | Rework; wrong assumptions | Drift check in CI; unresolved shapes tracked as FOI-03; pull requests that change assumptions involve a backend reviewer. |
| Token and session approach decided late (FOI-01) | Rework in auth, console and uploads | Session proxy isolated behind one module; both bearer and cookie variants kept compatible until the decision. |
| Design assets late (FOI-05) | Screens blocked or inconsistent | Tokens and base components first; unstyled but accessible screens behind the design system; design review at slice boundaries. |
| Two-engineer capacity; FE2 overloaded in Slices A to D | Schedule slip in the money chain | Shared table and form patterns; swap console queue tasks to FE1 where possible; strict slice scope; P1 deferred. |
| Gateway return and hosted-page behaviour differs from expectation | Funding failures; user confusion | Early spike in Slice F against the sandbox; return page designed to be correct on cold open; polling parameters configurable. |
| Money display bug (rounding, wrong field, stale state) | Loss of trust; support load | Single money utility with exhaustive tests; no client arithmetic; API values displayed as returned; end-to-end checks on amounts. |
| Restricted data leaks into DOM, storage or logs | Privacy and compliance exposure | Separate staff types, write-only forms, scrubbers, automated leakage tests in CI. |
| Undecided policies (fees, refunds, review window, KYC, payout approval) | Copy and flow rework | Values read from the API; copy templated; decisions required before the relevant slice (§13). |
| Poor performance on low-end phones and slow networks | Drop-off at registration or discovery | Bundle budgets, server rendering for public pages, device testing in Slice K. |
| Accessibility debt | Exclusion; late rework | Checks in every task’s definition of done; audit in Slice K. |
| Legal and regulatory uncertainty (escrow wording, data protection) | Launch blocker | Factual product wording; legal review of consequential copy (OI-11); analytics limited to non-personal events. |
| Pricing flow for unpriced applications changes or is unsupported by accept (OI-15) | Rework in the accept dialog and contract creation | Default built: the agreed-price field appears only when the proposal has no amount; backend confirms request R7 before Slice E acceptance. |


---

## 13. Out of Scope and Open Items


### 13.1 Out of Scope for This Plan

- Backend, infrastructure for the API, and database work.
- Brand, visual design production, illustration and copywriting (consumed, not produced).
- Native mobile apps, marketing site, help centre content.
- Features classed Later in §3.4.


### 13.2 Decisions Needed, by When

These decisions unblock work. Each has a planning default so development does not wait; the owner confirms or changes it before the slice named. Business values are read from the API, so a changed value is a configuration change.

| Decision | Needed before | Reference | Planning default |
|---|---|---|---|
| Node and framework versions; hosting, CI provider, error tracker | Slice 0 | FOI-02 | Node 24 LTS, the current stable Next.js major with React 19, TypeScript strict, pnpm and Turborepo. Two separate hosting projects on separate domains. GitHub Actions for CI. Sentry for errors and web vitals, with a scrubbing filter. Versions are pinned in .nvmrc and package.json at kickoff. |
| Confirm the P0, P1 and Later split | Slice 0 | OI-14 | Confirmed as documented, with job application submission in P0 Slice E (Backend v1.1). |
| Design deliverables, brand tokens and handoff format | Slice 0 (tokens), each slice (screens) | FOI-05 | A neutral placeholder token set (Tailwind preset) is used until brand tokens arrive. Tokens are due by the end of Slice 0; screens are delivered one slice ahead in Figma. Components follow the tokens, so brand changes need no screen rework. |
| Token handling and session lifetime | Slice A | FOI-01, OI-09 | Server-held session cookie. Each Next.js app keeps the Sanctum bearer token on the server and sets an opaque HttpOnly, Secure, SameSite=Lax cookie; the browser never sees the token. Marketplace session: 7 days idle, 30 days absolute. Console session: 30 minutes idle, 8 hours absolute, mandatory OTP. No client-side refresh in the MVP: a 401 clears the session and returns to login with the destination restored. |
| Exact response shapes (funding, /me, own-resource reads) | Slice A (/me), Slice F (funding) | FOI-03 | The generated OpenAPI document is authoritative. Until it covers a shape, the frontend builds against the shapes in the Data and State Design and mocks them. Endpoints the frontend needs that Backend Blueprint §9.9 does not list are raised as requests R1 to R14 in Data and State Design Appendix C. |
| Several profiles per user; client review policy; KYC requirements | Slice B | OI-04, OI-05 | Yes. One user may hold a client and a worker profile on one login. The profile switcher appears whenever the user has more than one profile; suspension stays per profile (BR-04). Workers submit BVN or NIN plus a government ID document. Clients need no KYC and no staff review: a client profile is ACTIVE once the email is verified. A fake provider with a manual staff review path is used until a provider is chosen. |
| Pricing flow for unpriced applications | Slice E | OI-15 | The client enters the agreed price in the accept dialog. It is sent with the accept request (agreed_amount_kobo, required when the proposal has no amount, within the job’s limits) and becomes the contract amount; the proposal is unchanged. The worker sees the amount on the PENDING_FUNDING contract and may cancel it there. This needs backend support (request R7). |
| Screening and attachment limits; whether SHORTLISTED is needed | Slice E | OI-16 | Up to 5 screening questions (text, required flag); each answer up to 2,000 characters. Up to 5 uploaded files, each up to 10 MB (PDF, DOC, DOCX, PNG, JPG, WebP), and up to 5 portfolio samples. No SHORTLISTED status in the MVP. Status maps have a default entry, so adding it later needs no screen change. |
| Fee values and rounding; fee preview; review window; revision limit | Slice H | OI-01, OI-02, FOI-04 | Planning values for staging only: worker service fee 10 percent, client fee 0 percent, half-up rounding to the kobo, no payout fee. All values are configuration; the client never calculates them. Review window 7 days; 2 revisions; funds auto-release when the window ends without a decision (BR-22). No preview before the contract exists. Fees are calculated once when the contract is created (BR-25) and shown from the contract. The accept dialog says that fees are added when the contract is created. |
| Refund policy including client fee | Slice H (FE-048 copy) | OI-03 | Full refund of the escrowed amount when a contract is cancelled before any deliverable is submitted. After the contract is ACTIVE and work has been delivered, only a dispute outcome (P1) refunds. The client fee is not refunded once the contract is ACTIVE. Counsel confirms the wording. |
| Payout approval model | Slice I (FE-052) | OI-06 | Automatic below a configurable threshold. Staff approval above NGN 500,000 and for the first payout to a new bank account. |
| Numeric performance budgets and coverage thresholds | Slice K | FOI-07 | Public pages on a mid-range phone over 4G: LCP at most 2.5 s, INP at most 200 ms, CLS at most 0.1. First-load JavaScript at most 170 KB gzipped on public pages and 250 KB on authenticated pages. Coverage: 100 percent of branches in the money utility, state machines and availableActions functions; 80 percent of lines in shared packages; 70 percent in features. |
| Analytics and session-replay tooling | Before public launch | FOI-08, OI-11 | Cookieless, page-level analytics with no personal data. No session replay in the MVP. Restricted and Internal data is never sent to analytics or the error tracker. Counsel confirms before public launch. |
| Languages beyond English at launch | Before public launch | FOI-09 | English only at launch. All copy is externalised so Nigerian Pidgin, Yoruba, Hausa and Igbo can follow without code changes. |


---

## 14. Changelog

| Version | Date | Summary |
|---|---|---|
| 1.0 (Draft) | October 2026 | Initial draft. Defines the frontend MVP, priorities, module map, ownership, build slices (0, A–K, L–R), 72-task catalogue, shared interfaces, definition of done, acceptance criteria, risks and decisions needed. |
| 1.1 (Draft) | November 2026 | Aligned with Backend MVP Plan v1.1: job applications in Slice E (FE-031 and FE-034 extended, FE-036 extended, FE-073 and FE-074 added; 74-task catalogue), Later row for employer vacancies, acceptance and risk updates. Every decision in §13.2 now has a planning default. |


---

*END OF GIGSHIVE FRONTEND MVP SCOPE & IMPLEMENTATION PLAN v1.1 (DRAFT)*

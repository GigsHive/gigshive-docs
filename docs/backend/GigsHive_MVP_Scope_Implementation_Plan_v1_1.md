**GIGSHIVE**

**MVP Scope & Implementation Plan**

*What GigsHive builds first, in what order, and how we know it is done*

**Version 1.1 (Draft) · Backend Engineering Team**

*Initial draft. Defines the MVP scope, delivery priorities, module ownership, build slices, task catalogue and acceptance criteria for the GigsHive backend. Scope and priorities are proposals pending confirmation by the product owner. No calendar dates are given: sizing is relative until the team confirms estimates. Version 1.1 adds job application submission for creator (worker) profiles.*

| **Document control**  |                                                                                |
|-----------------------|--------------------------------------------------------------------------------|
| Document              | GigsHive MVP Scope & Implementation Plan                                       |
| Version               | 1.1 (Draft)                                                                    |
| Status                | Draft: scope and priorities pending confirmation                               |
| Date                  | November 2026                                                                  |
| Owner                 | Backend Engineering Team                                                       |
| Team                  | 2 backend engineers; 2 frontend engineers (consumers of the API)               |
| Related documents     | Backend Engineering Blueprint v1.1; Database Design Documentation v1.1 (Draft) |
| Implementation status | Planning only. No code has been written.                                       |

**What changed in v1.1 (job application submission)**

- Slice E (Proposals) now includes job application submission: screening questions on jobs, screening answers, availability, portfolio samples and file attachments, with price optional on APPLICATION jobs.

- GH-029, GH-033, GH-034 and the Slice E acceptance criteria updated; new tasks GH-073 and GH-074. Slice E estimates to be reconfirmed.

- Decision needed from the product owner on the pricing flow for unpriced applications (Database Design OI-15). No other slice changes.

Contents

1\. Purpose and Scope

2\. MVP Definition

3\. Feature Priorities

4\. Module Map

5\. Team and Ownership

6\. Build Slices

7\. Slice Dependency Graph

8\. Task Catalogue

9\. Cross-Module Communication

10\. Definition of Done

11\. Acceptance Criteria

12\. Risks and Mitigations

13\. Out of Scope and Open Items

14\. Changelog

1\. Purpose and Scope

This plan turns the architecture in the Backend Engineering Blueprint and the schema in the Database Design Documentation into a deliverable sequence of work. It defines what is in the MVP, what comes later, who builds what, in what order, and what “done” means.

1.1 What This Plan Covers

- Backend scope only: the Laravel REST API, database, background jobs, integrations and operations.

- Priorities for every intended feature, so that nothing is forgotten and nothing unplanned slips into the MVP.

- Build slices, task catalogue, dependencies, ownership and acceptance criteria.

1.2 What It Does Not Cover

- Frontend implementation (web, admin console, mobile). Frontend engineers consume the generated OpenAPI specification.

- Product, marketing and legal workstreams, except where they block backend work (§13).

- Calendar dates. These are set after the team confirms sizing (§8.1).

> **Status of this plan:** Everything in this plan is a proposal derived from the product description. The product owner confirms scope and priorities (OI-14). Items depending on undecided policies are flagged **TBD**.

2\. MVP Definition

2.1 Definition

The MVP is the smallest version of GigsHive that proves the core marketplace loop end to end with real money and real verified users:

1.  A client registers and posts a job.

2.  A verified worker submits a proposal or job application.

3.  The client accepts it and funds the contract; funds are held in escrow.

4.  The worker delivers; the client approves (or the review window lapses).

5.  The worker’s wallet is credited and the worker withdraws to a bank account.

6.  Staff can verify users, moderate content and oversee every financial step.

2.2 MVP Principles

- **The money loop comes first.** Anything that does not serve the loop above is P1 or later.

- **Correctness before convenience.** Escrow, ledger and payouts are not shipped without their tests and reconciliation checks.

- **Replace, do not rewrite.** Providers sit behind interfaces so vendor decisions do not block progress; fakes are used until the real vendor is chosen.

- **Policy is configuration.** Undecided values (fees, windows, limits) are runtime configuration, so development is never blocked by a business decision.

- **Every slice is demonstrable.** Each slice ends with something the frontend team can call and staff can verify.

2.3 MVP Success Criteria

☐ A complete funded job can be taken from posting to worker payout in the staging environment using provider sandbox accounts.

☐ Ledger and escrow invariants hold after the full scenario suite (including concurrency tests).

☐ No restricted field appears in any non-staff API response (automated test).

☐ Staff can review profiles and verifications, moderate jobs, and see payments, escrow and payouts.

☐ The OpenAPI specification is complete for every P0 endpoint and the frontend team has integrated against it.

3\. Feature Priorities

3.1 Priority Definitions

| **Priority** | **Meaning**                                                                                                                |
|--------------|----------------------------------------------------------------------------------------------------------------------------|
| P0           | MVP core. Required for the money loop and for safe operation. Must ship.                                                   |
| P1           | MVP extended. Strongly desired for launch quality; scheduled immediately after P0 and may ship with it if capacity allows. |
| P2           | Post-launch improvements already understood but not required for launch.                                                   |
| Later        | Planned and designed-for, but unscheduled.                                                                                 |

3.2 P0: MVP Core

| **Feature**                                                           | **Module**     | **Why it is P0**                                         |
|-----------------------------------------------------------------------|----------------|----------------------------------------------------------|
| Registration, email/phone OTP, login, password reset                  | Identity       | Entry point for every user.                              |
| Staff accounts, RBAC, staff OTP login                                 | Identity       | Needed to approve users and operate the platform safely. |
| Client and worker profiles, submit for review, approve/reject/suspend | Profiles       | Marketplace identity and trust gate.                     |
| KYC submission and review, provider-ready                             | Verification   | Worker trust and payout eligibility.                     |
| File uploads (private/public, signed URLs)                            | Media          | KYC documents, job files, deliverables.                  |
| Category tree                                                         | Catalog        | Required to post and find jobs.                          |
| Job posting, publish, discovery, moderation                           | Jobs           | Demand side of the marketplace.                          |
| Proposals and job applications: submit, withdraw, accept, reject      | Proposals      | Supply side of the marketplace.                          |
| Contracts, deliverables, revisions, approval, cancellation            | Contracts      | The agreement lifecycle.                                 |
| Gateway payments, webhooks, refunds                                   | Payments       | Funds in.                                                |
| Escrow hold, release, refund                                          | Payments       | Trust mechanism.                                         |
| Wallet, ledger, bank accounts, payouts                                | Wallet         | Funds out.                                               |
| Configuration, audit log, moderation events, staff dashboards         | Administration | Operability and accountability.                          |

3.3 P1: MVP Extended

| **Feature**                                | **Module**         | **Notes**                                                                                      |
|--------------------------------------------|--------------------|------------------------------------------------------------------------------------------------|
| Notifications (in-app, email, SMS)         | Notifications      | OTP delivery in P0 uses the SMS/email interfaces directly; the full notification system is P1. |
| Messaging between client and worker        | Messaging          |                                                                                                |
| Reviews and ratings                        | Reviews            |                                                                                                |
| Disputes with escrow freeze and resolution | Disputes & Support | Until built, disputes are handled manually by staff outside the platform.                      |
| Support tickets                            | Disputes & Support |                                                                                                |
| Subscription plans and proposal connects   | Subscriptions      | Plan prices and allowances TBD.                                                                |
| Request for Quote (RFQ)                    | Jobs, Proposals    | Reuses existing tables.                                                                        |
| Skills taxonomy                            | Catalog            |                                                                                                |

3.4 P2 and Later

| **Feature**                                                    | **Priority** | **Notes**                         |
|----------------------------------------------------------------|--------------|-----------------------------------|
| Contact-detail leakage detection in messages                   | P2           | Moderation enhancement.           |
| Optional authenticator-app (TOTP) for staff                    | P2           |                                   |
| Paid add-ons (featured jobs, extended review, extra revisions) | Later        | Schema hooks exist.               |
| Milestone escrow and part-payment (mobilization)               | Later        | Extends Contracts and escrow.     |
| Additional payment providers                                   | Later        | Enabled by the gateway interface. |
| Career hub, resume parsing                                     | Later        |                                   |
| Public/third-party API; mobile-specific endpoints              | Later        |                                   |

> **Confirmation needed:** This split is my proposal built from the product description and reference material. It is not yet confirmed (OI-14). Please move features between tiers as needed.

4\. Module Map

Each module, its priority, proposed owner, and the modules it depends on through public service interfaces. Owners are role placeholders: **Dev A** and **Dev B** are the two backend engineers.

| **Module**                                                   | **Priority** | **Owner (Proposed)**          | **Depends on**                                    |
|--------------------------------------------------------------|--------------|-------------------------------|---------------------------------------------------|
| Shared kernel (Money, API envelope, exceptions, idempotency) | P0           | Dev A                         | —                                                 |
| Integrations (payment, KYC, SMS interfaces, fakes)           | P0           | Dev B                         | Shared                                            |
| Identity                                                     | P0           | Dev A                         | Shared, Integrations (SMS), Administration        |
| Administration (config, audit, moderation)                   | P0           | Dev B                         | Shared                                            |
| Profiles                                                     | P0           | Dev A                         | Identity, Media, Verification, Administration     |
| Media                                                        | P0           | Dev B                         | Shared                                            |
| Catalog                                                      | P0           | Dev A                         | Administration                                    |
| Verification                                                 | P0           | Dev A                         | Profiles, Media, Integrations (KYC)               |
| Jobs                                                         | P0           | Dev A                         | Profiles, Catalog, Media                          |
| Proposals                                                    | P0           | Dev A                         | Jobs, Profiles, Contracts (interface)             |
| Payments & Escrow                                            | P0           | Dev B                         | Integrations (payment), Wallet, Contracts (read)  |
| Wallet & Payouts                                             | P0           | Dev B                         | Integrations (payment/payout), Verification       |
| Contracts                                                    | P0           | Dev B (Dev A on deliverables) | Proposals, Jobs, Payments, Wallet, Administration |
| Notifications                                                | P1           | Dev A                         | Integrations (SMS), all event emitters            |
| Messaging                                                    | P1           | Dev A                         | Profiles, Jobs, Contracts, Media                  |
| Reviews                                                      | P1           | Dev A                         | Contracts, Profiles                               |
| Disputes & Support                                           | P1           | Dev B                         | Contracts, Payments & Escrow, Media               |
| Subscriptions                                                | P1           | Dev B                         | Payments, Proposals, Profiles                     |

5\. Team and Ownership

5.1 Roles

| **Role**             | **Responsibility**                                                                                                                              |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Backend Dev A        | Owns the shared kernel and the identity-to-proposals chain (Identity, Profiles, Verification, Catalog, Jobs, Proposals) and P1 social features. |
| Backend Dev B        | Owns infrastructure, CI/CD, integrations and the entire money chain (Payments, Escrow, Wallet, Payouts, Contracts) and P1 finance features.     |
| Schema owner         | Reviews every migration for impact and ordering (Blueprint §5.2). Assigned to one of the two backend engineers (TBD).                           |
| Frontend Dev 1 and 2 | Consume the OpenAPI specification; raise contract issues early; do not depend on unmerged backend behaviour.                                    |
| Product owner        | Confirms scope, priorities and the open policy decisions (§13).                                                                                 |

5.2 Working Agreements

- Every pull request is reviewed by the other backend engineer.

- A module has one owner but either engineer may change it with the owner’s review.

- Cross-module work goes through public service interfaces, even when the same engineer owns both sides.

- Schema changes start by amending the Database Design Documentation, then the migration.

- API changes regenerate the OpenAPI specification in the same pull request.

> **Capacity:** With two backend engineers, Slices F and G (payment foundation, wallet) run in parallel with Slices B to E. Slice H is the first point where both tracks must meet. That is the main schedule risk (§12).

6\. Build Slices

Work is organised in vertical slices ordered by dependency: the thing that must exist first is built first. Each slice ends with demonstrable, tested behaviour. Slices A to K make up the P0 MVP; Slices L onward are P1.

| **Slice** | **Name**                         | **Contents**                                                                                                                                           | **Primary owner**            |
|-----------|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| 0         | Foundation                       | Repository, Docker, CI, module skeleton, shared kernel, architecture tests, OpenAPI tooling, integration interfaces and fakes, observability baseline. | A + B                        |
| A         | Identity and Administration core | Registration, OTP, login, staff and RBAC, configuration, audit log.                                                                                    | A (Identity), B (Admin core) |
| B         | Profiles, Media, Catalog         | Categories, media service, profiles with type-specific attributes, review workflow, public worker browse.                                              | A (B: Media)                 |
| C         | Verification                     | KYC submission, private documents, async provider check with fallback, staff review, activation check.                                                 | A                            |
| D         | Jobs                             | Job lifecycle, discovery and search, expiry, moderation.                                                                                               | A                            |
| E         | Proposals                        | Submit proposals and job applications, edit, withdraw, client review and rejection. (Acceptance completes in Slice H.)                                 | A                            |
| F         | Payment foundation               | Payment gateway interface, Paystack adapter, webhook pipeline, reconciliation.                                                                         | B                            |
| G         | Wallet and Ledger                | Wallets, ledger with invariants, bank accounts with name resolution.                                                                                   | B                            |
| H         | Contracts and Escrow             | Contract creation from acceptance, funding, deliverables, revisions, approval, release, cancellation and refunds.                                      | B (A: deliverables)          |
| I         | Payouts                          | Payout request and reservation, transfer adapter, failure and reversal handling.                                                                       | B                            |
| J         | Admin operations                 | Staff queues, finance views, failed-webhook view, dashboards.                                                                                          | A                            |
| K         | Hardening and MVP acceptance     | End-to-end scenarios, security review, performance review, sandbox acceptance, production readiness.                                                   | A + B                        |
| L–R       | P1 slices                        | Notifications, Messaging, Reviews, Disputes, Support, Subscriptions and connects, RFQ, Skills.                                                         | A / B                        |

7\. Slice Dependency Graph

Solid arrows are hard dependencies. The dashed arrow is a soft dependency: proposal eligibility can use verification status once it exists.

<img src="media/e429342731b6fd85d329d40a2b5f0be9df9120d8.png" title="Figure 1. P0 slice dependencies (green: foundation, amber: money chain, red: convergence point, purple: acceptance)" style="width:2.625in;height:6.66667in" alt="Figure 1. P0 slice dependencies (green: foundation, amber: money chain, red: convergence point, purple: acceptance)" />

*Figure 1. P0 slice dependencies (green: foundation, amber: money chain, red: convergence point, purple: acceptance)*

- Slices F and G depend only on Slice 0 and can start as soon as the foundation exists, in parallel with Slices A to E.

- Slice H is the convergence point: it needs Proposals (E), Payments (F) and Wallet (G).

- Slice K cannot start until Payouts (I) and Admin operations (J) are complete.

8\. Task Catalogue

8.1 Reading the Catalogue

- **Size** is relative effort: **S** small, **M** medium, **L** large. Calendar estimates are set after the team reviews sizes together.

- **Owner** is a proposal; either engineer may swap.

- **Depends on** lists blocking tasks. Provider-dependent tasks use fakes until the vendor is chosen.

Slice 0: Foundation

| **ID** | **Task**                                                                                            | **Module**   | **Owner** | **Depends on** | **Size** |
|--------|-----------------------------------------------------------------------------------------------------|--------------|-----------|----------------|----------|
| GH-001 | Create repository and Laravel project; Pint, Larastan, strict types, PR template                    | Shared       | A         | —              | S        |
| GH-002 | Docker Compose (PHP, web server, MySQL, Redis, mail catcher) and .env.example                       | Infra        | B         | GH-001         | M        |
| GH-003 | CI pipeline: style, static analysis, tests on MySQL + Redis, audit, migration check                 | Infra        | B         | GH-001         | M        |
| GH-004 | Module convention: skeleton, service-provider loader, route loading                                 | Shared       | A         | GH-001         | M        |
| GH-005 | Shared kernel: Money, ULID helpers, API envelope, exception base and handler, request-id middleware | Shared       | A         | GH-004         | L        |
| GH-006 | Idempotency middleware and idempotency_keys table                                                   | Shared       | B         | GH-005         | M        |
| GH-007 | Architecture tests enforcing module boundaries                                                      | Shared       | A         | GH-004         | S        |
| GH-008 | OpenAPI generation and CI spec-drift check                                                          | Infra        | B         | GH-003, GH-005 | S        |
| GH-009 | Integration interfaces (payment, payout, KYC, SMS), DTOs, managers and fakes                        | Integrations | B         | GH-004         | M        |
| GH-010 | Structured logging, health endpoints, error tracker hook                                            | Infra        | B         | GH-002         | S        |

Slice A: Identity and Administration Core

| **ID** | **Task**                                                                                | **Module**     | **Owner** | **Depends on** | **Size** |
|--------|-----------------------------------------------------------------------------------------|----------------|-----------|----------------|----------|
| GH-011 | Migrations: users, staff_profiles, otp_codes, tokens, RBAC tables (schema owner review) | Identity       | A         | GH-004         | M        |
| GH-012 | Registration and email OTP verification                                                 | Identity       | A         | GH-011, GH-009 | M        |
| GH-013 | Login, logout, token abilities, throttling                                              | Identity       | A         | GH-011         | M        |
| GH-014 | Password reset and change with token revocation                                         | Identity       | A         | GH-013         | S        |
| GH-015 | Phone OTP verification through the SMS interface                                        | Identity       | A         | GH-012         | S        |
| GH-016 | Staff accounts, role and permission seeding, staff login with OTP                       | Identity       | A         | GH-013         | L        |
| GH-017 | Migrations: platform_configs, audit_logs, moderation_events                             | Administration | B         | GH-004         | S        |
| GH-018 | Audit helper and cached configuration service with staff endpoints                      | Administration | B         | GH-017, GH-016 | M        |
| GH-076 | Public configuration endpoint (GET /config/public) from platform_configs                | Administration | B         | GH-018         | S        |

Slice B: Profiles, Media and Catalog

| **ID** | **Task**                                                                                  | **Module** | **Owner** | **Depends on** | **Size** |
|--------|-------------------------------------------------------------------------------------------|------------|-----------|----------------|----------|
| GH-019 | Migrations: categories, profiles, profile_categories, media                               | Profiles   | A         | GH-011         | M        |
| GH-020 | Category seed, public tree endpoint, staff CRUD                                           | Catalog    | A         | GH-019, GH-018 | M        |
| GH-021 | Media service: validation, disks, signed URLs, cleanup job                                | Media      | B         | GH-019         | L        |
| GH-022 | Profile create/update with per-type attribute validation                                  | Profiles   | A         | GH-019         | L        |
| GH-023 | Submit for review; staff approve, reject, suspend, reinstate (audited)                    | Profiles   | A         | GH-022, GH-018 | M        |
| GH-024 | Public worker browse and view with safe Resources                                         | Profiles   | A         | GH-023         | M        |
| GH-078 | Signed-URL endpoint for private media (GET /media/{id}/signed-url) with visibility checks | Media      | B         | GH-021         | S        |

Slice C: Verification

| **ID** | **Task**                                                                            | **Module**   | **Owner** | **Depends on** | **Size** |
|--------|-------------------------------------------------------------------------------------|--------------|-----------|----------------|----------|
| GH-025 | Migration: kyc_verifications                                                        | Verification | A         | GH-019         | S        |
| GH-026 | Submission with identifier hashing and private documents                            | Verification | A         | GH-025, GH-021 | M        |
| GH-027 | Async provider check job with UNAVAILABLE fallback to manual review (fake provider) | Verification | B         | GH-026, GH-009 | M        |
| GH-028 | Staff review queue; approve/reject; profile activation check                        | Verification | A         | GH-026, GH-023 | M        |

Slice D: Jobs

| **ID** | **Task**                                                                                      | **Module** | **Owner** | **Depends on** | **Size** |
|--------|-----------------------------------------------------------------------------------------------|------------|-----------|----------------|----------|
| GH-029 | Migration: job_posts (incl. application_mode, screening questions) (including FULLTEXT index) | Jobs       | A         | GH-019         | S        |
| GH-030 | Create, edit, publish, close, cancel with validation and rules BR-10                          | Jobs       | A         | GH-029, GH-023 | L        |
| GH-031 | Discovery: filters, keyword search, cursor pagination, caching                                | Jobs       | A         | GH-030         | L        |
| GH-032 | Expiry command; staff removal with moderation event                                           | Jobs       | A         | GH-030, GH-018 | M        |

Slice E: Proposals

| **ID** | **Task**                                                                                             | **Module** | **Owner** | **Depends on** | **Size** |
|--------|------------------------------------------------------------------------------------------------------|------------|-----------|----------------|----------|
| GH-033 | Migration: proposals (incl. application fields)                                                      | Proposals  | A         | GH-029         | S        |
| GH-034 | Submit, edit, withdraw with eligibility rules BR-11 to BR-15                                         | Proposals  | A         | GH-033, GH-028 | M        |
| GH-035 | Client proposal list and reject; expiry on job closure                                               | Proposals  | A         | GH-034         | M        |
| GH-073 | Application fields: screening answers, availability, portfolio samples; validation per BR-16, BR-17  | Proposals  | A         | GH-034         | M        |
| GH-074 | Application attachments via Media (APPLICATION_ATTACHMENT) with limits and signed-URL access (BR-18) | Proposals  | B         | GH-033, GH-021 | M        |
| GH-075 | Accept with agreed_amount_kobo for unpriced applications (BR-19); validation within job limits       | Proposals  | A         | GH-035         | S        |

Slice F: Payment Foundation

| **ID** | **Task**                                                           | **Module** | **Owner** | **Depends on** | **Size** |
|--------|--------------------------------------------------------------------|------------|-----------|----------------|----------|
| GH-036 | Migrations: payments, payment_webhook_events, refunds              | Payments   | B         | GH-004         | S        |
| GH-037 | Payment gateway interface, fake gateway, conformance test suite    | Payments   | B         | GH-009, GH-036 | M        |
| GH-038 | Paystack adapter: initialise, verify, signature validation, refund | Payments   | B         | GH-037         | L        |
| GH-039 | Webhook endpoint, raw event storage, queued idempotent processor   | Payments   | B         | GH-037, GH-006 | L        |
| GH-040 | Reconciliation and abandonment scheduled commands                  | Payments   | B         | GH-038         | M        |

Slice G: Wallet and Ledger

| **ID** | **Task**                                                                                  | **Module** | **Owner** | **Depends on** | **Size** |
|--------|-------------------------------------------------------------------------------------------|------------|-----------|----------------|----------|
| GH-041 | Migrations: wallets, ledger_entries, bank_accounts, payouts                               | Wallet     | B         | GH-036         | M        |
| GH-042 | Wallet service: ledger-only credit/debit, row locking, invariants                         | Wallet     | B         | GH-041         | L        |
| GH-043 | Bank accounts with gateway account-name resolution; encryption                            | Wallet     | B         | GH-041, GH-009 | M        |
| GH-044 | Nightly ledger verification command and concurrency tests                                 | Wallet     | B         | GH-042         | M        |
| GH-077 | Bank list and account-name resolution endpoints (GET /banks, POST /bank-accounts/resolve) | Wallet     | B         | GH-043         | S        |

Slice H: Contracts and Escrow

| **ID** | **Task**                                                                         | **Module** | **Owner** | **Depends on**         | **Size** |
|--------|----------------------------------------------------------------------------------|------------|-----------|------------------------|----------|
| GH-045 | Migrations: contracts, deliverables, escrow_holds                                | Contracts  | B         | GH-033, GH-036         | M        |
| GH-046 | Proposal acceptance creates contract with fee snapshot; job to IN_PROGRESS       | Contracts  | B         | GH-045, GH-035, GH-018 | L        |
| GH-047 | Fund contract (idempotent); payment success creates escrow hold, contract ACTIVE | Contracts  | B         | GH-046, GH-039         | L        |
| GH-048 | Deliverables: submit, request revision, approve; review deadline                 | Contracts  | A         | GH-047, GH-021         | L        |
| GH-049 | Escrow release: worker credit, platform fee, ledger, auto-release command        | Escrow     | B         | GH-047, GH-042         | L        |
| GH-050 | Cancellation and refunds flow (policy TBD, configurable)                         | Contracts  | B         | GH-049, GH-038         | L        |

Slice I: Payouts

| **ID** | **Task**                                                                 | **Module** | **Owner** | **Depends on** | **Size** |
|--------|--------------------------------------------------------------------------|------------|-----------|----------------|----------|
| GH-051 | Payout request: reserve funds, idempotent, KYC and balance checks        | Wallet     | B         | GH-049, GH-043 | M        |
| GH-052 | Payout gateway adapter: transfer, verify, webhook (Paystack)             | Wallet     | B         | GH-038, GH-051 | L        |
| GH-053 | Payout processing job; failure and reversal compensation; reconciliation | Wallet     | B         | GH-052         | L        |
| GH-054 | Payout approval and dual-approval thresholds (only if adopted, OI-06)    | Wallet     | B         | GH-051         | M        |

Slice J: Admin Operations

| **ID** | **Task**                                                                         | **Module**     | **Owner** | **Depends on** | **Size** |
|--------|----------------------------------------------------------------------------------|----------------|-----------|----------------|----------|
| GH-055 | Staff queues and read models: profiles, verifications, jobs                      | Administration | A         | GH-028, GH-032 | M        |
| GH-056 | Finance views: payments, escrow, payouts, failed webhooks, reconciliation report | Administration | A         | GH-053         | M        |
| GH-057 | Dashboard aggregates                                                             | Administration | A         | GH-055, GH-056 | S        |
| GH-058 | Audit-log viewer and configuration endpoints finalisation                        | Administration | A         | GH-018         | S        |

Slice K: Hardening and MVP Acceptance

| **ID** | **Task**                                                                         | **Module** | **Owner** | **Depends on** | **Size** |
|--------|----------------------------------------------------------------------------------|------------|-----------|----------------|----------|
| GH-059 | End-to-end money-loop scenarios, including failure paths                         | All        | A + B     | GH-053         | L        |
| GH-060 | Security review: authorisation matrix tests, Resource leakage tests, rate limits | All        | A + B     | GH-053         | L        |
| GH-061 | Performance baseline and index review with EXPLAIN                               | All        | B         | GH-031         | M        |
| GH-062 | Staging acceptance with provider sandbox accounts                                | Payments   | B         | GH-059         | M        |
| GH-063 | Final OpenAPI, frontend handover, operations runbook                             | All        | A         | GH-059         | M        |
| GH-064 | Production readiness: backups, alerts, secrets, deployment rehearsal             | Infra      | B         | GH-062         | L        |

P1 Slices (L to R)

| **ID** | **Task**                                                            | **Module**    | **Owner** | **Depends on** | **Size** |
|--------|---------------------------------------------------------------------|---------------|-----------|----------------|----------|
| GH-065 | Slice L: Notifications (in-app, email, SMS), templates, preferences | Notifications | A         | GH-064         | L        |
| GH-066 | Slice M: Messaging                                                  | Messaging     | A         | GH-065         | L        |
| GH-067 | Slice N: Reviews and ratings                                        | Reviews       | A         | GH-064         | M        |
| GH-068 | Slice O: Disputes with escrow freeze and resolution                 | Disputes      | B         | GH-064         | L        |
| GH-069 | Slice O: Support tickets                                            | Support       | A         | GH-064         | M        |
| GH-070 | Slice P: Subscriptions and connects                                 | Subscriptions | B         | GH-064         | L        |
| GH-071 | Slice Q: Request for Quote (RFQ)                                    | Jobs          | A         | GH-064         | M        |
| GH-072 | Slice R: Skills taxonomy and matching                               | Catalog       | A         | GH-064         | M        |

9\. Cross-Module Communication

Modules interact only through public service interfaces and domain events (Blueprint §5.5). The table lists the interfaces that the P0 slices create; consumers MUST depend on the interface, never on the implementation or models.

| **Interface**                     | **Owner module** | **Used by**                              | **Purpose**                                              |
|-----------------------------------|------------------|------------------------------------------|----------------------------------------------------------|
| ProfileServiceInterface           | Profiles         | Jobs, Proposals, Contracts, Wallet       | Fetch profile; assert active client/worker.              |
| VerificationServiceInterface      | Verification     | Profiles, Wallet, Proposals              | Is this profile verified for X?                          |
| MediaServiceInterface             | Media            | Profiles, Verification, Jobs, Contracts  | Attach files; signed URLs.                               |
| CatalogServiceInterface           | Catalog          | Jobs, Profiles                           | Validate category; read tree.                            |
| JobServiceInterface               | Jobs             | Proposals, Contracts                     | Read open job; mark in progress, reopen, close.          |
| ProposalServiceInterface          | Proposals        | Contracts                                | Read submitted proposal; mark accepted; reject others.   |
| ContractServiceInterface          | Contracts        | Proposals, Payments, Disputes            | Create from proposal; read; mark funded; mark completed. |
| PaymentServiceInterface           | Payments         | Contracts, Subscriptions                 | Initiate payment; verify.                                |
| EscrowServiceInterface            | Payments         | Contracts, Disputes                      | Hold, freeze, release, refund.                           |
| WalletServiceInterface            | Wallet           | Payments (escrow release), Subscriptions | Credit/debit through the ledger; balance.                |
| ConfigServiceInterface            | Administration   | All                                      | Read configuration (cached).                             |
| AuditServiceInterface             | Administration   | All                                      | Record an audit entry.                                   |
| NotificationServiceInterface (P1) | Notifications    | All                                      | Send in-app, email, SMS.                                 |

> **Slice order and interfaces:** Proposal acceptance (needs ContractServiceInterface) is built in Slice H, not E. Slice E ships the interface contract and a fake implementation so Proposals can be tested before Contracts exists.

Domain events (for example ContractFunded, EscrowReleased, ProfileActivated) are catalogued in Blueprint §6.20 and are dispatched after the database transaction commits.

10\. Definition of Done

10.1 Task Level

☐ Code merged to main through a reviewed pull request with a green pipeline.

☐ Tests written for new behaviour, citing business-rule IDs (BR-nn); state transitions tested.

☐ Authorisation covered: policy/permission and cross-user access tests.

☐ Migrations reviewed by the schema owner; Database Design Documentation updated if schema changed.

☐ OpenAPI specification regenerated and committed.

☐ No restricted data in Resources or logs.

☐ Audit entries written for privileged actions; events dispatched after commit.

10.2 Slice Level

☐ All slice tasks done; acceptance criteria (§11) demonstrated on staging.

☐ Frontend team has reviewed the endpoints and can integrate.

☐ Blueprint and plan updated for any decisions taken.

☐ Scheduled jobs for the slice are registered and verified.

10.3 Money-Related Work (Additional)

☐ Idempotency proven by tests (duplicate request, duplicate webhook).

☐ Concurrency test where two actors can race (for example approval versus auto-release).

☐ Ledger and escrow invariants (I1, I2) verified after the scenario.

☐ Reconciliation or sweep coverage exists for the state it can strand.

11\. Acceptance Criteria

| **Slice** | **Acceptance criteria**                                                                                                                                                                                                                                         |
|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0         | Pipeline green on an empty module; architecture test fails when a cross-module model import is introduced; fake providers resolve from configuration.                                                                                                           |
| A         | A user can register, verify email, log in and out, reset a password. Tokens are revoked on password change. Staff must complete OTP. Configuration changes appear in the audit log.                                                                             |
| B         | A user can create and submit a profile; staff can approve, reject and suspend with reasons; public browse never exposes private fields; files upload with correct visibility.                                                                                   |
| C         | A worker can submit verification; raw identity numbers are never stored; provider outage leaves the case in manual review; approval can activate the profile.                                                                                                   |
| D         | An active client can post, publish and close jobs; discovery filters and search work with cursor pagination; staff can remove a job with a recorded reason.                                                                                                     |
| E         | An active worker can submit, edit and withdraw one proposal or job application per job; ineligible users are rejected with correct error codes; the client can review and reject. Accepting an application without a price requires the client’s agreed amount. |
| F         | A payment can be initialised and completed in the sandbox; duplicate and out-of-order webhooks are safe; invalid signatures are rejected; stuck payments are reconciled.                                                                                        |
| G         | Balances equal the ledger after all test scenarios, including concurrent postings; no wallet can go negative; bank names are resolved before save.                                                                                                              |
| H         | Accepting a proposal creates a contract with a fee snapshot; funding moves the contract to ACTIVE only after verified payment; approval and auto-release credit the worker exactly once; cancellation refunds per configured policy.                            |
| I         | A payout reserves funds immediately; success, failure and reversal all leave consistent ledgers; duplicate requests do not create duplicate transfers.                                                                                                          |
| J         | Staff can work every queue and see payments, escrow, payouts and failed webhooks; every staff action is audited.                                                                                                                                                |
| K         | The full money loop passes end to end on staging with sandbox accounts; security tests pass; runbook and OpenAPI are delivered; production readiness checklist is complete.                                                                                     |

12\. Risks and Mitigations

| **Risk**                                                            | **Impact**                             | **Mitigation**                                                                                        |
|---------------------------------------------------------------------|----------------------------------------|-------------------------------------------------------------------------------------------------------|
| Fee, refund and review-window policies are undecided                | Rework in Contracts and Payments       | Configuration-driven design; snapshots on contracts; decisions required before Slice H (§13).         |
| Payment provider sandbox or API behaviour differs from expectations | Delay in Slices F, H, I                | Interface plus conformance tests; early spike in Slice F; fakes keep other work moving.               |
| KYC provider not chosen or unavailable                              | Blocks automated verification          | Manual review baseline; UNAVAILABLE is a first-class outcome.                                         |
| Two-engineer capacity; Slice H convergence                          | Schedule slip                          | Parallel tracks (A–E and F–G); strict slice scope; P1 is explicitly deferred.                         |
| Ledger or escrow bug causes financial discrepancy                   | Direct financial loss and trust damage | Append-only ledger, invariants, nightly verification, reconciliation, concurrency tests, dual review. |
| Frontend and backend drift                                          | Rework and integration delay           | OpenAPI generated from code; spec-drift check in CI; endpoints reviewed per slice.                    |
| Module boundaries erode under time pressure                         | Monolith becomes tangled               | Architecture tests in CI; review checklist.                                                           |
| Legal and regulatory uncertainty (escrow model, data protection)    | Launch blocker                         | Start legal review now (OI-11); keep product wording factual.                                         |
| Third-party outages (gateway, SMS)                                  | Degraded user flows                    | Queues with retry; reconciliation; clear error codes; status monitoring.                              |

13\. Out of Scope and Open Items

13.1 Out of Scope for This Plan

- Frontend, mobile and design work.

- Marketing, content, customer-support operations.

- Legal documents (terms, privacy policy).

- Features classed Later in §3.4.

13.2 Decisions Needed, by When

These decisions unblock work. Without them, development proceeds with configuration placeholders and fakes, but the listed slice cannot be accepted.

| **Decision**                                                                                               | **Needed before**                         | **Reference**                                                            |
|------------------------------------------------------------------------------------------------------------|-------------------------------------------|--------------------------------------------------------------------------|
| PHP and Laravel versions to pin; hosting and CI provider                                                   | Slice 0                                   | Blueprint OI-08, OI-12 (decided: docs/ARCHITECTURE_DECISIONS.md)         |
| Confirm P0/P1/Later feature split                                                                          | Slice 0                                   | OI-14 (decided: docs/ARCHITECTURE_DECISIONS.md)                          |
| Pricing flow for unpriced job applications; attachment and screening limits; whether SHORTLISTED is needed | Slice E                                   | OI-15, OI-16 (Database Design) (decided: docs/ARCHITECTURE_DECISIONS.md) |
| Whether a user may hold both profile types; client review policy; KYC requirements                         | Slice B                                   | OI-04, OI-05 (decided: docs/ARCHITECTURE_DECISIONS.md)                   |
| KYC provider                                                                                               | Slice C acceptance (fake used until then) | OI-04 (decided: docs/ARCHITECTURE_DECISIONS.md)                          |
| Token expiry and refresh; cookie vs bearer                                                                 | Slice A                                   | OI-09 (decided: docs/ARCHITECTURE_DECISIONS.md)                          |
| Fee model values and rounding; review window; revision limit                                               | Slice H                                   | OI-01, OI-02 (decided: docs/ARCHITECTURE_DECISIONS.md)                   |
| Refund policy including client fee                                                                         | Slice H (GH-050)                          | OI-03 (decided: docs/ARCHITECTURE_DECISIONS.md)                          |
| Payout approval model                                                                                      | Slice I                                   | OI-06 (decided: docs/ARCHITECTURE_DECISIONS.md)                          |
| SMS, email and storage providers                                                                           | Slice A acceptance (fakes until then)     | OI-07 (decided: docs/ARCHITECTURE_DECISIONS.md)                          |
| Legal review of escrow model and data protection                                                           | Before public launch                      | OI-11 (decided: docs/ARCHITECTURE_DECISIONS.md)                          |

14\. Changelog

| **Version**   | **Date**      | **Summary**                                                                                                                                                                                                 |
|---------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1.0 (Draft)   | October 2026  | Initial draft. Defines MVP, priorities, module map, ownership, build slices (0, A–K, L–R), 72-task catalogue, cross-module interfaces, definition of done, acceptance criteria, risks and decisions needed. |
| 1.1 (Draft)   | November 2026 | Slice E extended for job application submission; GH-029, GH-033, GH-034 updated; GH-073, GH-074 added; new decision row.                                                                                    |
| 1.1 (aligned) | November 2026 | Aligned with Frontend v1.1 and the Architecture Decisions: tasks GH-075 to GH-078 added, decisions in the table above are closed with planning defaults, Slice E acceptance updated.                        |

**END OF GIGSHIVE MVP SCOPE & IMPLEMENTATION PLAN v1.1 (DRAFT)**

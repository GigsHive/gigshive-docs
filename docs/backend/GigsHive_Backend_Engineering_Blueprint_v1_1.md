**GIGSHIVE**

**Backend Engineering Blueprint**

*Internal engineering reference for the GigsHive backend team*

**Version 1.1 · Backend Engineering Team**

*Initial release. Defines the target architecture for the GigsHive backend before implementation begins: Laravel modular monolith, MySQL, Redis, REST API, provider-neutral integrations, escrow and wallet design, security, testing and delivery standards. Companion to Database Design Documentation v1.1 and MVP Scope & Implementation Plan v1.1. Version 1.1 adds job application submission for creator (worker) profiles.*

| **Document control**  |                                                                          |
|-----------------------|--------------------------------------------------------------------------|
| Document              | GigsHive Backend Engineering Blueprint                                   |
| Version               | 1.1                                                                      |
| Status                | Draft for team review                                                    |
| Date                  | November 2026                                                            |
| Owner                 | Backend Engineering Team                                                 |
| Audience              | Backend and frontend engineers, technical stakeholders                   |
| Related documents     | Database Design Documentation v1.1; MVP Scope & Implementation Plan v1.1 |
| Implementation status | Design only. No code has been written.                                   |

**What changed in v1.1 (job application submission)**

- Proposals now also serve as job applications (job application_mode: PRICED_BID or APPLICATION); price and timeline are optional for applications. See §6.9 and rules BR-16 to BR-18.

- New API operations: edit a proposal, upload application attachments; submit request accepts screening answers, availability and portfolio samples.

- Application files reuse the Media module; no new module. Contracts are unchanged. Open points are tracked as OI-15 and OI-16 in the Database Design Documentation v1.1.

# Contents

1\. Introduction

2\. Product Overview

3\. Business Domain Design

4\. Architecture Overview

5\. Domain Architecture

6\. Module Specifications

7\. Integrations and Provider Abstraction

8\. Database Architecture

9\. API Design

10\. Security

11\. Testing Strategy

12\. CI/CD

13\. Deployment Strategy

14\. Scalability

15\. Engineering Standards

16\. Changelog and Open Items

Appendix A: Referenced Documents

Appendix B: Glossary

# 1. Introduction

## 1.1 Overview

The GigsHive Backend Engineering Blueprint is the engineering handbook for the GigsHive backend. It records the architecture, engineering standards, design decisions and technical guidelines that govern how the backend is built, operated and evolved.

GigsHive is a Nigerian online marketplace that connects clients (companies and individuals) with verified digital creators and skilled physical artisans. Clients post jobs; workers submit proposals; accepted work is protected by escrow until delivery is approved; and workers are paid out to their bank accounts.

This blueprint is the single source of truth for backend engineers, technical stakeholders and future contributors. It explains not only *what* is built but *why*, so that decisions are not re-litigated or silently reversed as the team grows.

> **Status:** No GigsHive backend code exists yet. This document is a forward-looking design. Every statement describes the intended implementation. Items that are not yet decided are marked **TBD** and collected in §16.3 (Open Items).

## 1.2 Purpose

The blueprint establishes one engineering standard for the backend and gives clear guidance for designing, implementing, testing, deploying and maintaining the platform. Specifically, it aims to:

- Define the architectural vision of the GigsHive backend.

- Establish engineering principles, standards and conventions.

- Document business domains, their responsibilities and their boundaries.

- Keep every backend module consistent in structure and behaviour.

- Make financial flows (payments, escrow, wallet, payout) explicit, auditable and safe.

- Reduce ambiguity during implementation and technical decision-making.

- Preserve architectural decisions and their rationale for future engineers.

## 1.3 Scope

This blueprint covers all backend engineering for the GigsHive platform:

- Software architecture, domain design and backend modules.

- Business rules and state machines.

- Database design principles (field-level detail lives in the Database Design Documentation).

- REST API design standards.

- Authentication, authorization and security practices.

- Third-party integration architecture and provider abstraction.

- Coding standards, error handling, logging and monitoring.

- Testing strategy, CI/CD, deployment and scalability.

It does not define frontend implementation, mobile application architecture, UI/UX design, branding, or business operating procedures, except where they directly influence backend decisions.

## 1.4 Intended Audience

- Backend engineers (primary audience).

- Frontend engineers consuming the REST API.

- Technical founders and decision makers.

- DevOps and QA contributors, and future team members.

## 1.5 Engineering Philosophy

### Business First

Technical decisions support business objectives. Architecture exists to enable the business, not to satisfy technical preference.

### Simplicity Over Complexity

The simplest solution that adequately solves the problem is preferred. A single Contract entity with a state machine is preferred over several booking entities; Proposal is reused for both job proposals and RFQ quotations; and provider abstractions are introduced only where a real second implementation is plausible (payments, KYC, SMS).

### Modularity

The system is organised into clearly defined business modules with high cohesion, low coupling and explicit boundaries.

### Money Is Sacred

Financial correctness outranks every other concern. Money is stored as integers, every movement is recorded in an append-only ledger, every external call is idempotent, and every state change is transactional and auditable.

### Security by Design

Security is built into every layer. Restricted data (identity numbers, documents, bank details) is isolated from ordinary marketplace data by construction, not by filtering logic.

### Consistency

Standards, naming, patterns and structure are identical across modules so that any engineer can work in any module.

## 1.6 Guiding Principles

- Domain-oriented design with explicit module boundaries.

- Separation of concerns, high cohesion, low coupling.

- Single Responsibility and Dependency Inversion (depend on interfaces, not vendors).

- Convention over configuration, using Laravel conventions unless there is a documented reason not to.

- Secure by default; least privilege.

- Observability: if it cannot be observed, it cannot be operated.

- Continuous improvement: this document evolves with the product.

## 1.7 Assumptions

- The backend is built with **PHP and the Laravel framework** as a **modular monolith**.

- **MySQL** is the system of record; **Redis** is a required dependency for caching, queues and rate limiting.

- The backend is delivered as a **REST API** consumed by separate frontend applications (web and admin console first; mobile later).

- Paystack is the first payment provider, integrated behind provider-neutral interfaces so it can be replaced or complemented without changing business code.

- Fee and commission values are **not decided** and are treated as runtime-editable configuration (§6.10, §6.13).

- The backend team is two engineers; the frontend team is two engineers. Workflow and ownership rules in this document are sized accordingly.

## 1.8 Document Conventions

| **Term**                 | **Meaning**                                                                                                                     |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| MUST / MUST NOT          | Mandatory requirement.                                                                                                          |
| SHOULD / SHOULD NOT      | Strong recommendation unless there is a justified, documented exception.                                                        |
| MAY                      | Optional, based on project needs.                                                                                               |
| TBD                      | To be decided. Tracked in §16.3.                                                                                                |
| Proposed                 | A design recommendation the team has not yet formally confirmed.                                                                |
| Domain / Module          | A business capability / its implementation inside app/Modules.                                                                  |
| Public service interface | The PHP interface through which other modules use a module. (The word “contract” is reserved for the business entity Contract.) |
| P0 / P1 / P2 / Later     | Delivery priority. P0 = MVP core; P1 = MVP extended; P2 = post-MVP; Later = planned, unscheduled.                               |

## 1.9 Companion Documents

- **GigsHive Database Design Documentation v1.1**: authoritative field-level schema reference.

- **GigsHive MVP Scope & Implementation Plan v1.1**: scope, priorities, slices, ownership and acceptance criteria.

> **Precedence:** If documents disagree: the Database Design Documentation wins on schema; this Blueprint wins on architecture and standards; the MVP Plan wins on scope, order and priority.

# 2. Product Overview

## 2.1 Purpose

This chapter gives the business context for the architecture: what GigsHive is, who it serves, and the capabilities that shape backend design.

## 2.2 About GigsHive

GigsHive is an online marketplace for the Nigerian market. It connects clients with two kinds of workers: **creators** (developers, designers, writers, marketers and similar digital professionals) and **artisans** (tailors, carpenters, plumbers, electricians, event planners and similar skilled physical trades).

## 2.3 Vision

To be the most trusted place in Nigeria to hire and get hired for digital and skilled-trade work, where both sides are protected by verified identities and secured payments.

## 2.4 Mission

Remove the trust gap in informal work by combining identity verification, escrow-protected payments and transparent dispute handling in one platform.

## 2.5 Problem Statement

- Clients struggle to find reliable, verified workers and fear paying before work is delivered.

- Workers struggle to find steady work and fear delivering without payment.

- Existing channels (social media, word of mouth) provide no identity checks, no payment protection and no dispute resolution.

## 2.6 Marketplace Model

1.  A **client** posts a job (or, later, a request for quote).

2.  Eligible **workers** submit proposals with a price and timeline.

3.  The client accepts one proposal, which creates a **contract**.

4.  The client funds the contract through the payment gateway. Funds are held in **escrow**.

5.  The worker delivers. The client approves, requests a revision, or lets the review window lapse.

6.  On approval (or automatic release), the escrowed amount is credited to the worker’s **wallet**.

7.  The worker withdraws wallet funds to a verified **bank account** (payout).

> **Revenue model: Fee values are planning defaults (worker fee 10 percent, client fee 0 percent) held in configuration. The architecture supports a client-side service fee, an optional worker-side platform fee, and worker subscriptions. All are runtime-editable configuration (§6.13) and are snapshotted on each contract so historical amounts never change retroactively.**

## 2.7 Stakeholders

| **Group**                   | **Role in the system**                                                                                             |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------|
| Client                      | Posts jobs, accepts proposals, funds and approves work, rates workers.                                             |
| Worker (Creator or Artisan) | Completes onboarding and verification, submits proposals, delivers work, manages wallet and payouts.               |
| Staff                       | Reviews verifications, moderates content, handles disputes and support, oversees finance, configures the platform. |
| Platform owner              | Defines product and fee policy; accountable for legal and regulatory posture.                                      |
| System                      | Scheduled jobs, webhook receivers and queue workers that act without a human user.                                 |

## 2.8 Core Platform Features

All intended features are listed below with their delivery priority. Priorities are defined in the MVP Plan and may be revised there.

| **Feature**                                                    | **Priority** | **Notes**                                                             |
|----------------------------------------------------------------|--------------|-----------------------------------------------------------------------|
| Authentication, OTP, staff RBAC                                | P0           | Foundation for everything else.                                       |
| Profiles (client and worker) and onboarding                    | P0           | Worker profiles are gated by review.                                  |
| Identity verification (KYC)                                    | P0           | Provider-backed where available; admin manual review as the baseline. |
| Media and attachments                                          | P0           | Avatars, portfolio, KYC documents, job and delivery files.            |
| Categories (digital and physical)                              | P0           |                                                                       |
| Job posting and discovery                                      | P0           | Search, filter, pagination.                                           |
| Proposals                                                      | P0           |                                                                       |
| Contracts, deliverables and escrow                             | P0           | Core money loop.                                                      |
| Payments (gateway), refunds                                    | P0           | Provider-neutral; Paystack first.                                     |
| Wallet, ledger, bank accounts, payouts                         | P0           |                                                                       |
| Administration, configuration, audit log, moderation           | P0           |                                                                       |
| Notifications (in-app, email, SMS)                             | P1           |                                                                       |
| Messaging between client and worker                            | P1           |                                                                       |
| Reviews and ratings                                            | P1           |                                                                       |
| Disputes and customer support tickets                          | P1           |                                                                       |
| Subscription plans and proposal “connects”                     | P1           |                                                                       |
| Request for Quote (RFQ)                                        | P1           | Reuses job and proposal tables.                                       |
| Skills taxonomy                                                | P1           |                                                                       |
| Paid add-ons (featured jobs, extended review, extra revisions) | Later        | Hooks reserved.                                                       |
| Milestone escrow and part-payment (mobilization)               | Later        | Contract model is designed to extend to milestones.                   |
| Additional payment providers                                   | Later        | Enabled by the gateway interface.                                     |
| Career hub and resume parsing                                  | Later        |                                                                       |
| Public/third-party API, mobile-specific endpoints              | Later        |                                                                       |

## 2.9 Non-Functional Requirements

| **Area**        | **Requirement**                                                                                                                                         |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| Correctness     | No lost, duplicated or unaccounted money. Every payment, escrow and payout operation is idempotent and ledgered.                                        |
| Security        | Least-privilege RBAC; encrypted or hashed sensitive data; signed-webhook verification; OWASP Top 10 addressed (§10).                                    |
| Availability    | Stateless application tier that scales horizontally; background work isolated in queues. Numeric targets: set before launch (frontend budgets: FOI-07). |
| Performance     | Interactive endpoints respond quickly under normal load; heavy work is queued. Numeric targets: set before launch (frontend budgets: FOI-07).           |
| Auditability    | Privileged and financial actions are attributable to an actor and time.                                                                                 |
| Maintainability | Consistent module structure, enforced boundaries, automated quality gates.                                                                              |
| Data protection | Design for Nigerian data-protection obligations (legal review required; see §16.3).                                                                     |
| Localisation    | Nigerian Naira (NGN), Nigerian phone formats, Africa/Lagos business timezone; storage in UTC.                                                           |

## 2.10 High-Level System Context

<img src="media/image1.png" title="Figure 1. GigsHive system context" style="width:6.25in;height:4.54167in" alt="Figure 1. GigsHive system context" />

*Figure 1. GigsHive system context*

## 2.11 Key Architectural Decisions

| **\#** | **Decision**                                                          | **Rationale**                                                                                                               |
|--------|-----------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| AD-01  | Laravel modular monolith                                              | Fastest path to a reliable MVP for a two-person backend team, while module boundaries keep service extraction possible.     |
| AD-02  | REST API for separate frontends                                       | Frontend and backend teams work in parallel against a documented contract; the same API serves web, admin and later mobile. |
| AD-03  | MySQL as system of record                                             | Team decision; mature, transactional, widely hosted.                                                                        |
| AD-04  | Redis required                                                        | Backs caching, queues, rate limiting and locks. Treated as infrastructure, not an optional add-on.                          |
| AD-05  | Provider interfaces for payments, KYC, SMS                            | Vendors will change. Business code depends on interfaces; adapters are swappable by configuration.                          |
| AD-06  | Money as integer kobo                                                 | Eliminates floating-point errors.                                                                                           |
| AD-07  | Append-only ledger for wallet and escrow movements                    | Provides an auditable history and enables reconciliation.                                                                   |
| AD-08  | ULID primary keys                                                     | Non-enumerable, time-sortable, index-friendly in MySQL.                                                                     |
| AD-09  | Admin approval gates worker marketplace participation                 | Protects clients; separates restricted KYC data from marketplace data.                                                      |
| AD-10  | Fees as runtime configuration with per-contract snapshots             | Fee policy is undecided and likely to change; history must not.                                                             |
| AD-11  | Architecture decisions are recorded in docs/ARCHITECTURE_DECISIONS.md | One agreed record for both teams; changed only by pull request.                                                             |

## 2.12 Future Considerations

- Milestone-based escrow and part-payment.

- Paid add-ons and extended subscription features.

- Additional payment gateways; alternative KYC vendors.

- Extraction of high-churn or independently scalable modules into services (§14.6).

- Resume parsing and career-hub features.

# 3. Business Domain Design

## 3.1 Purpose

This chapter defines the actors, the profile model, the business services and the business rules that the backend must enforce.

## 3.2 Platform Actors

| **Actor** | **Description**                       | **Authentication**                                |
|-----------|---------------------------------------|---------------------------------------------------|
| Client    | Company or individual who hires.      | Email + password; email (and phone) verification. |
| Worker    | Creator or Artisan who is hired.      | Same as client; plus profile review and KYC.      |
| Staff     | Internal user with one or more roles. | Email + password + mandatory OTP (Proposed).      |
| System    | Scheduler, queue workers, webhooks.   | Internal; webhooks verified by signature.         |

## 3.3 User and Profile Model

A **User** exists only to authenticate. A **Profile** holds marketplace identity, status and reputation. This separation lets a single bad profile be suspended without locking the person out of the platform.

- ProfileType is CLIENT or WORKER.

- A worker profile has a WorkerType of CREATOR or ARTISAN.

- Type-specific marketplace fields live in Profile.attributes (JSON), validated by the application layer per type and version.

- Restricted onboarding and KYC information is **never** stored in attributes. It lives in KycVerification and private Media (§6.5, §10.6).

- One User may hold a client and a worker profile (OI-05, decided). The schema supports it; policy can restrict it.

## 3.4 Business Services

| **Service**                                                          | **Responsibility**                                                |
|----------------------------------------------------------------------|-------------------------------------------------------------------|
| Identity & Access                                                    | Registration, OTP, login, tokens, staff RBAC.                     |
| Profiles                                                             | Profile lifecycle, attributes, activation and suspension.         |
| Verification                                                         | KYC submission, provider checks, manual review.                   |
| Catalog                                                              | Categories (and later skills).                                    |
| Jobs                                                                 | Job lifecycle, discovery, moderation.                             |
| Proposals                                                            | Proposal submission and decisions.                                |
| Contracts                                                            | Agreement lifecycle, deliverables, review window, revisions.      |
| Payments & Escrow                                                    | Gateway payments, webhooks, refunds, escrow holds and release.    |
| Wallet & Payouts                                                     | Ledger, balances, bank accounts, payouts.                         |
| Administration                                                       | Platform configuration, audit log, moderation events, dashboards. |
| Notifications, Messaging, Reviews, Disputes & Support, Subscriptions | P1 capabilities, specified in §6.                                 |

## 3.5 Business Rules

Rules carry identifiers (BR-nn) so tests, tickets and reviews can reference them. Numeric values shown as planning defaults are configuration keys, not hard-coded constants.

### Users and Profiles

| **ID** | **Rule**                                                                                           |
|--------|----------------------------------------------------------------------------------------------------|
| BR-01  | A User authenticates; a Profile participates in the marketplace.                                   |
| BR-02  | Email must be verified before a profile can be submitted or any marketplace action taken.          |
| BR-03  | A worker profile enters PENDING_REVIEW on submission and becomes ACTIVE only after staff approval. |
| BR-04  | Suspension applies to a Profile, not to the User.                                                  |
| BR-05  | Staff accounts cannot be created through public registration.                                      |

### Jobs and Proposals

| **ID** | **Rule**                                                                                                                                                                                                                                  |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| BR-10  | Only an ACTIVE client profile may publish a job.                                                                                                                                                                                          |
| BR-11  | Only an ACTIVE, verified worker profile may submit a proposal.                                                                                                                                                                            |
| BR-12  | A worker may submit at most one proposal per job. A withdrawn proposal may be edited and resubmitted.                                                                                                                                     |
| BR-13  | A client may not propose on their own job.                                                                                                                                                                                                |
| BR-14  | Accepting a proposal rejects all other open proposals for that job and moves the job to IN_PROGRESS.                                                                                                                                      |
| BR-15  | Proposal amounts are positive integers in kobo and respect the job’s configured limits.                                                                                                                                                   |
| BR-16  | A job’s application_mode (PRICED_BID or APPLICATION) is set before publishing and cannot change afterwards. PRICED_BID proposals require a price and delivery days; for APPLICATION jobs both are optional.                               |
| BR-17  | Every required screening question must be answered on submit. Screening questions are locked once the job has received a proposal.                                                                                                        |
| BR-18  | A proposal may carry up to 5 portfolio samples (the worker’s own PORTFOLIO media only) and up to 5 uploaded files (proposed limits, configurable). Application files are private to the applicant, the job’s client and authorised staff. |
| BR-19  | Accepting a proposal that has no amount requires agreed_amount_kobo from the client, positive and within the job’s limits (BR-15). It becomes the contract amount; the proposal is unchanged.                                             |

### Contracts and Escrow

| **ID** | **Rule**                                                                                                                    |
|--------|-----------------------------------------------------------------------------------------------------------------------------|
| BR-20  | A contract is created from exactly one accepted proposal.                                                                   |
| BR-21  | Work does not begin until the contract is funded: PENDING_FUNDING → ACTIVE only after a verified successful payment.        |
| BR-22  | Escrowed funds are released only by: client approval, review-window expiry, or a staff dispute resolution.                  |
| BR-23  | The review window length is configuration (REVIEW_WINDOW_DAYS, default 7).                                                  |
| BR-24  | Revisions are limited per contract (DEFAULT_REVISION_LIMIT, default 2).                                                     |
| BR-25  | Fees are calculated once at contract creation and snapshotted; later configuration changes do not alter existing contracts. |
| BR-26  | A disputed contract freezes its escrow until resolved.                                                                      |

### Payments, Wallet and Payouts

| **ID** | **Rule**                                                                                                                                         |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| BR-30  | Payment success is determined by a verified webhook or server-side verification, never by a client-supplied flag.                                |
| BR-31  | Every payment, release, refund and payout produces ledger entries; ledger entries are immutable.                                                 |
| BR-32  | A wallet balance can never be negative.                                                                                                          |
| BR-33  | Payouts may only go to a bank account owned by the worker and whose account name has been resolved and recorded.                                 |
| BR-34  | A payout cannot exceed the wallet’s available balance and cannot be requested while KYC is unverified.                                           |
| BR-35  | A failed or reversed payout returns funds to the wallet through a compensating ledger entry.                                                     |
| BR-36  | A client may be refunded only through a recorded Refund tied to a Payment; refund policy is decided in OI-03 and enforced through configuration. |

### Moderation and Administration

| **ID** | **Rule**                                                                                                                 |
|--------|--------------------------------------------------------------------------------------------------------------------------|
| BR-40  | Every privileged staff action is written to the audit log with actor, subject, before/after values and request metadata. |
| BR-41  | Staff actions are authorised by role-based permissions; no endpoint is protected by role name checks in controllers.     |
| BR-42  | Sensitive fields (identity numbers, documents, bank numbers, tokens) never appear in ordinary API responses or logs.     |

# 4. Architecture Overview

## 4.1 Purpose

This chapter describes the architectural style, technology stack, application layering and runtime topology of the backend.

## 4.2 Architecture Goals

- Deliver the MVP quickly without compromising financial correctness.

- Keep modules independent enough to be extracted later.

- Make the system easy to test, operate and reason about.

- Allow two backend engineers to work in parallel with minimal collisions.

## 4.3 Architectural Style: Modular Monolith

GigsHive is a single deployable Laravel application, internally divided into business modules. Modules own their code and (logically) their tables, and communicate only through public service interfaces and domain events. One codebase, one database and one deployment unit give the team simplicity today; strict boundaries preserve the option to extract services tomorrow.

> **Why not microservices now:** Microservices add distributed-systems cost (network failure, eventual consistency, observability, deployment complexity) that a two-person team does not need before the product is validated. Escrow in particular benefits from ACID transactions inside one database.

## 4.4 Technology Stack

| **Concern**                         | **Choice**                                                               | **Status**                            |
|-------------------------------------|--------------------------------------------------------------------------|---------------------------------------|
| Language                            | PHP (version supported by the chosen Laravel release; pinned at kickoff) | Confirmed: PHP                        |
| Framework                           | Laravel (current stable release; pinned in composer.lock)                | Confirmed                             |
| Database                            | MySQL 8.0 or later (InnoDB, utf8mb4)                                     | Confirmed: MySQL                      |
| Cache / queue / locks / rate limits | Redis                                                                    | Confirmed: required                   |
| API style                           | REST over HTTPS, JSON, URI-versioned (/api/v1)                           | Confirmed                             |
| API authentication                  | Laravel Sanctum bearer tokens                                            | Proposed                              |
| RBAC                                | spatie/laravel-permission                                                | Proposed                              |
| Queue supervision                   | Laravel Horizon                                                          | Proposed                              |
| Payments                            | Paystack, behind PaymentGatewayInterface                                 | Confirmed (first provider)            |
| KYC, SMS, Email, Object storage     | Providers behind interfaces / Laravel drivers                            | Providers chosen later (OI-07, OI-08) |
| Testing                             | Pest (on PHPUnit) or PHPUnit                                             | TBD                                   |
| Code quality                        | Laravel Pint, Larastan (PHPStan)                                         | Proposed                              |
| API documentation                   | OpenAPI 3 generated from code (tool TBD)                                 | Proposed                              |
| Containers                          | Docker                                                                   | Proposed                              |

## 4.5 Application Layering

Laravel is MVC by convention. GigsHive adapts it for an API: the **View** is replaced by JSON API Resources, and the **Model** layer is split so that business rules live in services rather than in controllers or models.

<img src="media/image2.png" title="Figure 2. Application layering inside a module" style="width:6.25in;height:2.5in" alt="Figure 2. Application layering inside a module" />

*Figure 2. Application layering inside a module*

| **Layer**           | **Responsibility**                                                                 | **MUST NOT**                                            |
|---------------------|------------------------------------------------------------------------------------|---------------------------------------------------------|
| Routes / Middleware | URL mapping, authentication, throttling, locale, request id.                       | Contain logic.                                          |
| Controller          | Translate HTTP to a service call and the result to a Resource. Thin.               | Contain business rules or queries beyond trivial reads. |
| FormRequest         | Input validation and basic authorization.                                          | Perform side effects.                                   |
| Service / Action    | Business rules, orchestration, database transactions, dispatching events and jobs. | Know about HTTP.                                        |
| Model               | Persistence mapping, relationships, casts, scopes.                                 | Call external providers or contain workflows.           |
| Policy              | Per-record authorization.                                                          | Mutate state.                                           |
| Resource            | Shape of API output; hides sensitive fields.                                       | Query the database.                                     |
| Adapter             | Implements a provider interface for one vendor.                                    | Leak vendor types into the domain.                      |

## 4.6 Runtime Topology

| **Process**                | **Purpose**                                                            | **Scaling**                              |
|----------------------------|------------------------------------------------------------------------|------------------------------------------|
| Web (PHP-FPM + web server) | Serves /api/v1 and webhook endpoints. Stateless.                       | Horizontally, behind a load balancer.    |
| Queue workers (Horizon)    | Notifications, webhook processing, reconciliation, KYC calls, payouts. | By queue and priority.                   |
| Scheduler                  | Runs scheduled commands (§13.4). Exactly one active scheduler.         | Single instance with overlap protection. |
| MySQL                      | System of record.                                                      | Vertical first; replicas later (§14.5).  |
| Redis                      | Cache, queues, locks, throttles.                                       | Managed or replicated.                   |

## 4.7 References

- Database Design Documentation v1.1 — §5 Implementation Notes.

- This Blueprint — §5 Domain Architecture, §13 Deployment Strategy.

# 5. Domain Architecture

## 5.1 Purpose

This chapter specifies how the codebase is organised into modules, what each module owns, and the rules that keep boundaries intact.

## 5.2 Module Organisation

Each business module lives under app/Modules/\<Module\> and follows the same internal structure. Modules are registered through their own service provider.

> app/
>
> Modules/
>
> Contracts/ \# example module (business entity "Contract")
>
> Data/ \# DTOs (readonly classes)
>
> Enums/ \# Backed enums (statuses, types)
>
> Events/ Listeners/ \# Domain events and reactions
>
> Http/
>
> Controllers/ Requests/ Resources/ Middleware/
>
> Interfaces/ \# Public service interfaces (module API)
>
> Jobs/ \# Queued work
>
> Models/ Policies/ \# Eloquent models and authorization
>
> Providers/ContractsServiceProvider.php
>
> Services/ \# Business rules (implement Interfaces/)
>
> routes.php \# Module routes (loaded under /api/v1)
>
> Payments/ Wallet/ Jobs/ ... \# other modules, same shape
>
> Shared/
>
> Support/ \# Money, Ulid helpers, Pagination, ApiResponse
>
> Exceptions/ \# Base domain exceptions + handler mapping
>
> Integrations/
>
> Payments/ Kyc/ Sms/ \# Interfaces, DTOs, Manager, Adapters
>
> database/
>
> migrations/ \# ONE ordered history, owned by the schema owner
>
> seeders/ factories/
>
> config/ routes/ tests/ \# tests mirror module structure
>
> **Why central migrations:** Tables reference each other across modules. A single, timestamp-ordered migration history avoids ordering conflicts. Module owners propose schema changes through pull requests; the schema owner reviews migration impact.

## 5.3 Module Responsibilities

| **Module**         | **Owns (entities)**                                           | **Priority** |
|--------------------|---------------------------------------------------------------|--------------|
| Identity           | User, StaffProfile, OtpCode, access tokens, roles/permissions | P0           |
| Profiles           | Profile                                                       | P0           |
| Verification       | KycVerification                                               | P0           |
| Media              | Media                                                         | P0           |
| Catalog            | Category (Skill in P1)                                        | P0           |
| Jobs               | JobPost                                                       | P0           |
| Proposals          | Proposal                                                      | P0           |
| Contracts          | Contract, Deliverable                                         | P0           |
| Payments           | Payment, PaymentWebhookEvent, Refund, EscrowHold              | P0           |
| Wallet             | Wallet, LedgerEntry, BankAccount, Payout                      | P0           |
| Administration     | PlatformConfig, AuditLog, ModerationEvent                     | P0           |
| Notifications      | Notification                                                  | P1           |
| Messaging          | Conversation, ConversationParticipant, Message                | P1           |
| Reviews            | Review                                                        | P1           |
| Disputes & Support | Dispute, DisputeEvent, SupportTicket                          | P1           |
| Subscriptions      | SubscriptionPlan, Subscription, ConnectsLedger                | P1           |

## 5.4 Shared Components

| **Component**               | **Purpose**                                                                           |
|-----------------------------|---------------------------------------------------------------------------------------|
| Money                       | Value object wrapping integer kobo and currency; the only way to do money arithmetic. |
| ApiResponse / error mapping | Uniform success and error envelopes (§9.5, §9.7).                                     |
| Base exceptions             | DomainException hierarchy mapped to HTTP statuses centrally.                          |
| Integration managers        | Resolve the configured adapter for payments, KYC and SMS.                             |
| Auditing helper             | Writes AuditLog entries from services (§6.13).                                        |
| Idempotency support         | Idempotency-key storage and middleware for unsafe, money-affecting endpoints.         |

Shared MUST remain small and free of business rules. Anything with business meaning belongs in a module.

## 5.5 Module Boundary Rules

1.  A module MUST NOT use another module’s Eloquent models, queries or services directly. It MUST depend on the other module’s **public service interface** (Interfaces/), which returns DTOs.

2.  Database-level foreign keys across modules ARE allowed (one database), but Eloquent relationships across modules MUST NOT be traversed in business code.

3.  Loose reactions (for example “contract completed” → send notification) SHOULD use domain events, not direct calls.

4.  Module routes MUST be declared in the module and loaded by its service provider.

5.  Boundary rules are enforced automatically by architecture tests (§11.2) in CI.

> Allowed: ContractService -\> EscrowServiceInterface -\> EscrowService -\> EscrowHold (model)
>
> Forbidden: ContractService -\> EscrowHold::query() (cross-module model access)
>
> Forbidden: ContractService -\> PaystackAdapter (vendor leaking into domain)

## 5.6 References

- MVP Scope & Implementation Plan v1.1 — §4 Module Map, §9 Cross-Module Communication.

# 6. Module Specifications

## 6.1 Purpose

This chapter specifies every backend module: its responsibility, the entities it owns, its main operations, the public interfaces it depends on, the events it emits and the business rules it enforces. Field-level detail is in the Database Design Documentation.

## 6.2 Specification Template

All modules are specified with the same aspects so they can be compared and reviewed consistently. State machines are given where an entity has a lifecycle. P1 and later modules are specified at a lighter level and will be expanded when scheduled.

## 6.3 Identity Module

| **Aspect**                   | **Specification**                                                                                                                                                                                          |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                                                                                         |
| Responsibility               | Registration, email and phone OTP verification, login and logout, password reset, token issuance and revocation, staff authentication and role-based access control.                                       |
| Owns entities                | User, StaffProfile, OtpCode, personal access tokens, roles and permissions.                                                                                                                                |
| Key operations               | Register; verify email/phone; login; logout (revoke token); forgot/reset password; change password (revokes other tokens); staff login with mandatory OTP; assign roles; suspend or reactivate an account. |
| Consumes (public interfaces) | Notifications (send OTP via email/SMS provider interfaces); Administration (audit).                                                                                                                        |
| Emits events                 | UserRegistered, EmailVerified, PasswordChanged, StaffLoggedIn, AccountSuspended.                                                                                                                           |
| Business rules               | BR-02, BR-05, BR-41.                                                                                                                                                                                       |

> **Staff roles (Proposed):** SUPER_ADMIN, VERIFICATION_OFFICER, MODERATOR, SUPPORT, FINANCE. Roles map to permissions; controllers check permissions via policies, never role names.

## 6.4 Profiles Module

| **Aspect**                   | **Specification**                                                                                                                                                                 |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                                                                |
| Responsibility               | Marketplace identity for clients and workers: profile creation and editing, type-specific attributes, submission for review, activation, rejection, suspension and soft deletion. |
| Owns entities                | Profile.                                                                                                                                                                          |
| Key operations               | Create profile; update attributes; submit for review; staff approve / reject / suspend / reinstate; list and view public profiles; delete (soft).                                 |
| Consumes (public interfaces) | Identity (current user); Verification (KYC status check on submit); Media (avatar, portfolio); Administration (audit, ModerationEvent).                                           |
| Emits events                 | ProfileSubmitted, ProfileActivated, ProfileRejected, ProfileSuspended, ProfileReinstated, ProfileDeleted.                                                                         |
| Business rules               | BR-01, BR-03, BR-04.                                                                                                                                                              |

### Profile status lifecycle

| **From**       | **To**         | **Trigger / guard**                                                                                         |
|----------------|----------------|-------------------------------------------------------------------------------------------------------------|
| INCOMPLETE     | PENDING_REVIEW | Owner submits a complete profile; email verified (BR-02).                                                   |
| PENDING_REVIEW | ACTIVE         | Staff approves (BR-03). Worker approval additionally requires required KYC to be satisfied (OI-04 default). |
| PENDING_REVIEW | REJECTED       | Staff rejects with a reason.                                                                                |
| REJECTED       | PENDING_REVIEW | Owner corrects and resubmits.                                                                               |
| ACTIVE         | SUSPENDED      | Staff action or automated moderation rule; optional suspended_until.                                        |
| SUSPENDED      | ACTIVE         | Staff reinstates or suspension expires.                                                                     |
| Any            | DELETED        | Soft delete; terminal. Financial history is retained.                                                       |

> **Client activation (TBD):** Whether client profiles also require staff review, or become ACTIVE after email/phone verification, is an open policy decision (§16.3). The state machine supports both.

## 6.5 Verification (KYC) Module

| **Aspect**                   | **Specification**                                                                                                                                                                    |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                                                                   |
| Responsibility               | Collects identity evidence, performs provider checks where available, supports manual staff review, and records the outcome. Keeps restricted identity data out of marketplace data. |
| Owns entities                | KycVerification.                                                                                                                                                                     |
| Key operations               | Submit verification (type, identifier, documents); call KYC provider asynchronously; staff review queue; approve / reject with reason; expire.                                       |
| Consumes (public interfaces) | Profiles (target profile); Media (private documents); KYC provider interface (§7.5); Administration (audit).                                                                         |
| Emits events                 | VerificationSubmitted, VerificationApproved, VerificationRejected, VerificationExpired.                                                                                              |
| Business rules               | BR-03, BR-34, BR-42.                                                                                                                                                                 |

- Identity numbers (for example NIN or BVN) are **never stored in clear text**. Only a keyed hash (HMAC-SHA256) for duplicate detection and the last four characters for display are stored.

- Documents are stored as private Media and are only retrievable by authorised staff through short-lived signed URLs.

- Provider calls run on a queue. A provider outage MUST NOT block submission; the verification stays PENDING and can fall back to IN_REVIEW for manual handling.

- Which identifiers are required per profile type is **TBD** and driven by configuration, not code.

### Verification status lifecycle

| **From**            | **To**    | **Trigger / guard**                                                    |
|---------------------|-----------|------------------------------------------------------------------------|
| PENDING             | IN_REVIEW | Provider check inconclusive or unavailable; or manual review required. |
| PENDING / IN_REVIEW | VERIFIED  | Provider confirms, or staff approves.                                  |
| PENDING / IN_REVIEW | REJECTED  | Provider mismatch or staff rejects with reason.                        |
| VERIFIED            | EXPIRED   | Validity window ends (if the verification type expires).               |

## 6.6 Media Module

| **Aspect**                   | **Specification**                                                                                                                    |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                   |
| Responsibility               | Metadata and storage references for every uploaded file. Provides validation, private/public visibility and signed access.           |
| Owns entities                | Media (polymorphic owner).                                                                                                           |
| Key operations               | Upload (validated for type and size); attach to an owner; generate signed URL; soft delete; background virus/type scanning (SHOULD). |
| Consumes (public interfaces) | Object storage via Laravel filesystem disk.                                                                                          |
| Emits events                 | MediaUploaded, MediaDeleted.                                                                                                         |
| Business rules               | BR-42.                                                                                                                               |

> **Polymorphic ownership:** Media references its owner by owner_type + owner_id. MySQL cannot enforce a foreign key on a polymorphic column; integrity is enforced by the owning module’s service and covered by tests.

## 6.7 Catalog Module

| **Aspect**                   | **Specification**                                                                                                                    |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                   |
| Responsibility               | Taxonomy for jobs and worker profiles: a hierarchical category tree split between digital and physical work. Skills are added in P1. |
| Owns entities                | Category (Skill, P1).                                                                                                                |
| Key operations               | List/tree categories (cached); staff CRUD; activate/deactivate.                                                                      |
| Consumes (public interfaces) | Administration (audit).                                                                                                              |
| Emits events                 | CategoryChanged (invalidates cache).                                                                                                 |
| Business rules               | —                                                                                                                                    |

## 6.8 Jobs Module

| **Aspect**                   | **Specification**                                                                                                          |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                         |
| Responsibility               | Job posting, publication, discovery (search, filter, sort, paginate), closure and moderation.                              |
| Owns entities                | JobPost.                                                                                                                   |
| Key operations               | Create draft; publish; edit while open; close; cancel; list with filters (category, budget, location, type); staff remove. |
| Consumes (public interfaces) | Profiles (client must be ACTIVE); Catalog; Media (attachments); Administration (ModerationEvent).                          |
| Emits events                 | JobPublished, JobClosed, JobRemoved, JobExpired.                                                                           |
| Business rules               | BR-10.                                                                                                                     |

### Job status lifecycle

| **From**           | **To**             | **Trigger / guard**                                                          |
|--------------------|--------------------|------------------------------------------------------------------------------|
| DRAFT              | OPEN               | Client publishes (BR-10). Pre-publication moderation: off at launch (OI-10). |
| OPEN               | IN_PROGRESS        | A proposal is accepted and a contract created (BR-14).                       |
| IN_PROGRESS        | OPEN               | Contract cancelled while PENDING_FUNDING (Proposed).                         |
| IN_PROGRESS        | CLOSED             | Contract completed.                                                          |
| OPEN               | CLOSED / CANCELLED | Client closes or cancels.                                                    |
| OPEN               | EXPIRED            | Scheduled job after JOB_EXPIRY_DAYS.                                         |
| OPEN / IN_PROGRESS | REMOVED            | Staff moderation action (audited).                                           |

**Discovery.** Initial discovery uses indexed MySQL queries with filters and cursor or page pagination. A dedicated search engine is deferred (§14.5). post_type reserves the value RFQ for request-for-quote (P1) so no migration is needed later.

## 6.9 Proposals Module

| **Aspect**                   | **Specification**                                                                                                                                                                                                                                                         |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                                                                                                                                                        |
| Responsibility               | Workers submit proposals or job applications (priced, or with optional price) on open jobs; clients review and decide; workers may withdraw.                                                                                                                              |
| Owns entities                | Proposal.                                                                                                                                                                                                                                                                 |
| Key operations               | Submit (with screening answers, availability and portfolio samples); attach files; edit while submitted; withdraw; list by job (client) and by worker; accept; reject; expire on job closure. Accepting a proposal without an amount requires agreed_amount_kobo (BR-19). |
| Consumes (public interfaces) | Jobs; Profiles; Contracts (create contract on acceptance); Subscriptions (P1: spend a connect).                                                                                                                                                                           |
| Emits events                 | ProposalSubmitted, ProposalAccepted, ProposalRejected, ProposalWithdrawn.                                                                                                                                                                                                 |
| Business rules               | BR-11 to BR-19.                                                                                                                                                                                                                                                           |

| **From**  | **To**    | **Trigger / guard**                                                                                       |
|-----------|-----------|-----------------------------------------------------------------------------------------------------------|
| SUBMITTED | ACCEPTED  | Client accepts. In one transaction: contract created, other proposals rejected, job moved to IN_PROGRESS. |
| SUBMITTED | REJECTED  | Client rejects, or another proposal is accepted.                                                          |
| SUBMITTED | WITHDRAWN | Worker withdraws before a decision.                                                                       |
| SUBMITTED | EXPIRED   | Job closed, cancelled, expired or removed.                                                                |

## 6.10 Contracts Module

| **Aspect**                   | **Specification**                                                                                                                                                                                                                                           |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                                                                                                                                          |
| Responsibility               | The agreement between client and worker created from an accepted proposal: pricing snapshot, funding status, delivery, revisions, approval, cancellation and review-window deadline.                                                                        |
| Owns entities                | Contract, Deliverable.                                                                                                                                                                                                                                      |
| Key operations               | Create from proposal; initiate funding; submit deliverable; approve; request revision; cancel; auto-complete when the review window lapses; open dispute. For an unpriced proposal the contract amount is the agreed amount supplied at acceptance (BR-19). |
| Consumes (public interfaces) | Proposals/Jobs/Profiles (read via interfaces); Payments (EscrowServiceInterface, PaymentServiceInterface); Wallet (credit on release); Administration (fee configuration).                                                                                  |
| Emits events                 | ContractCreated, ContractFunded, DeliverableSubmitted, RevisionRequested, ContractCompleted, ContractCancelled.                                                                                                                                             |
| Business rules               | BR-20 to BR-26.                                                                                                                                                                                                                                             |

**Fee snapshot.** At creation the Contracts module asks Administration for the current fee configuration, computes client_fee_kobo and worker_fee_kobo, and stores them with agreed_amount_kobo and total_charge_kobo. Formulas are TBD; the snapshot mechanism is fixed (BR-25).

### Contract status lifecycle

| **From**           | **To**                | **Trigger / guard**                                                     |
|--------------------|-----------------------|-------------------------------------------------------------------------|
| PENDING_FUNDING    | ACTIVE                | Payment verified as successful and escrow hold created (BR-21).         |
| PENDING_FUNDING    | CANCELLED             | Client or worker cancels, or funding deadline lapses. No money moved.   |
| ACTIVE             | DELIVERED             | Worker submits a deliverable; review_deadline_at is set.                |
| DELIVERED          | COMPLETED             | Client approves, or the review window expires (scheduled auto-release). |
| DELIVERED          | ACTIVE                | Client requests a revision within the revision limit (BR-24).           |
| ACTIVE / DELIVERED | DISPUTED              | Either party opens a dispute; escrow is frozen (BR-26).                 |
| DISPUTED           | COMPLETED / CANCELLED | Staff resolution: release, refund or split.                             |
| ACTIVE             | CANCELLED             | Agreed cancellation or staff action; escrow refunded per OI-03.         |

## 6.11 Payments & Escrow Module

| **Aspect**                   | **Specification**                                                                                                                                                                    |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                                                                   |
| Responsibility               | Collects client payments through the gateway, holds funds in escrow, releases or refunds them, and processes gateway webhooks. Contains no vendor-specific code in the domain layer. |
| Owns entities                | Payment, PaymentWebhookEvent, Refund, EscrowHold.                                                                                                                                    |
| Key operations               | Initialise payment (idempotent); verify payment; handle webhook; create escrow hold; release escrow to worker; refund; reconcile pending payments; expire abandoned payments.        |
| Consumes (public interfaces) | Contracts (read); Wallet (credit worker and platform wallets); PaymentGatewayInterface (§7.3); Administration (audit).                                                               |
| Emits events                 | PaymentInitiated, PaymentSucceeded, PaymentFailed, EscrowHeld, EscrowReleased, EscrowFrozen, RefundCompleted.                                                                        |
| Business rules               | BR-21, BR-22, BR-26, BR-30, BR-31, BR-36.                                                                                                                                            |

### Funding flow

1.  Client calls POST /contracts/{id}/fund. The service creates a Payment (INITIATED) with a unique reference and idempotency key, and asks the gateway adapter to initialise a transaction.

2.  The API returns the gateway’s authorization URL/reference to the frontend. Payment becomes PENDING.

3.  The client pays on the gateway-hosted page.

4.  The gateway calls the webhook endpoint. The signature is verified, the raw event is stored in payment_webhook_events (unique per gateway event id), and a queued job is dispatched. The endpoint answers 200 immediately.

5.  The job re-verifies the transaction with the gateway (never trust the payload alone), then, in **one database transaction**: marks the Payment SUCCEEDED, creates the EscrowHold (HELD), moves the Contract to ACTIVE, and writes an audit/event record.

6.  Events notify both parties. Duplicate webhooks are no-ops because processing is idempotent.

### Release flow

1.  Approval (or the scheduled auto-release) calls EscrowService::release(contract) inside a transaction, locking the contract and escrow rows.

2.  The worker’s wallet is credited agreed_amount − worker_fee; the platform wallet is credited fees; ledger entries are written for each credit.

3.  EscrowHold is updated (released_kobo) and becomes SETTLED when released plus refunded equals the held amount.

4.  Contract becomes COMPLETED; ContractCompleted and EscrowReleased are emitted.

### Payment and escrow state machines

| **From**             | **To**                         | **Trigger / guard**                                                                                    |
|----------------------|--------------------------------|--------------------------------------------------------------------------------------------------------|
| Payment INITIATED    | PENDING                        | Gateway transaction created.                                                                           |
| Payment PENDING      | SUCCEEDED / FAILED / ABANDONED | Verified webhook or verification call; abandoned by scheduled job after PAYMENT_ABANDON_AFTER_MINUTES. |
| Escrow PENDING       | HELD                           | Payment succeeded.                                                                                     |
| Escrow HELD          | FROZEN                         | Dispute opened.                                                                                        |
| Escrow HELD / FROZEN | SETTLED                        | Fully released and/or refunded.                                                                        |

> **Funds location:** Escrowed funds physically sit in the payment provider’s merchant balance until paid out. The platform holds them as a recorded obligation, not in a separate bank account. Legal review of this model is an open item (§16.3). Public statements about “escrow” must remain factual.

## 6.12 Wallet & Payouts Module

| **Aspect**                   | **Specification**                                                                                                                                                                                                          |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                                                                                                         |
| Responsibility               | Worker earnings wallet, the immutable ledger behind every balance, bank-account management and withdrawals to bank accounts through the payout gateway.                                                                    |
| Owns entities                | Wallet, LedgerEntry, BankAccount, Payout.                                                                                                                                                                                  |
| Key operations               | Credit/debit through the ledger only; get balance and statement; add and resolve bank account; request payout; process payout; handle transfer webhooks; compensate failed payouts; reconcile balances against the ledger. |
| Consumes (public interfaces) | Verification (KYC status); PayoutGatewayInterface (§7.4); Administration (audit, configuration such as minimum payout).                                                                                                    |
| Emits events                 | WalletCredited, PayoutRequested, PayoutPaid, PayoutFailed, PayoutReversed.                                                                                                                                                 |
| Business rules               | BR-31 to BR-35.                                                                                                                                                                                                            |

- **Ledger is append-only.** Balances are updated in the same transaction as the ledger entry, under a row lock on the wallet. balance_after_kobo is stored on each entry.

- **Invariant I1:** wallet balance equals the sum of its ledger credits minus debits. A nightly job verifies this and alerts on drift.

- **Invariant I2:** for every escrow hold, released_kobo + refunded_kobo ≤ amount_kobo.

- A payout request debits the wallet immediately (funds reserved), then calls the gateway on a queue. Failure, reversal or cancellation writes a compensating credit (BR-35).

- Bank account numbers are encrypted at rest; only the last four digits are displayed. The account name returned by the gateway’s resolve call is stored and compared to the profile’s verified name (OI-04 default).

- Payouts are automatic up to PAYOUT_AUTO_APPROVE_MAX_KOBO and staff-approved above it or on a new bank account (OI-06); the schema carries approved_by/approved_at to support either.

### Payout state machine

| **From**   | **To**     | **Trigger / guard**                                        |
|------------|------------|------------------------------------------------------------|
| REQUESTED  | PROCESSING | Queue job submits transfer to the gateway.                 |
| REQUESTED  | CANCELLED  | Worker or staff cancels before submission; funds returned. |
| PROCESSING | PAID       | Verified transfer-success webhook or status check.         |
| PROCESSING | FAILED     | Gateway failure; funds returned via compensating entry.    |
| PAID       | REVERSED   | Gateway later reverses the transfer; funds returned.       |

## 6.13 Administration Module

| **Aspect**                   | **Specification**                                                                                                                                                        |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priority                     | P0                                                                                                                                                                       |
| Responsibility               | Runtime platform configuration, the audit log, moderation records and read models for the staff dashboard. Owns no business entity from another module.                  |
| Owns entities                | PlatformConfig, AuditLog, ModerationEvent.                                                                                                                               |
| Key operations               | Read/write configuration (cached, audited); record audit entries; record moderation events; dashboard aggregates; staff queues (profiles, verifications, jobs, payouts). |
| Consumes (public interfaces) | Other modules through their public service interfaces.                                                                                                                   |
| Emits events                 | ConfigChanged.                                                                                                                                                           |
| Business rules               | BR-40, BR-41.                                                                                                                                                            |

Initial configuration keys. Values below are planning defaults (Architecture Decisions); the product owner confirms or changes them, and developers never hard-code them.

| **Key**                                         | **Purpose**                                        | **Value**                                     |
|-------------------------------------------------|----------------------------------------------------|-----------------------------------------------|
| CLIENT_FEE_PERCENT / \_FLAT_KOBO / \_CAP_KOBO   | Client-side service fee parameters.                | 0 percent (planning value)                    |
| WORKER_FEE_PERCENT / \_FLAT_KOBO                | Worker-side platform fee parameters (may be zero). | 10 percent; half-up rounding (planning value) |
| REVIEW_WINDOW_DAYS                              | Client review period before auto-release.          | 7                                             |
| DEFAULT_REVISION_LIMIT                          | Revisions included per contract.                   | 2                                             |
| MIN_PAYOUT_KOBO                                 | Smallest withdrawal.                               | 100000 (NGN 1,000; planning value)            |
| PAYMENT_ABANDON_AFTER_MINUTES                   | When a pending payment is abandoned.               | 30                                            |
| JOB_EXPIRY_DAYS                                 | Open-job lifetime.                                 | 30                                            |
| KYC_REQUIRED_FOR_WORKER / \_FOR_CLIENT          | Whether verification gates activation.             | true / false                                  |
| OTP_TTL_MINUTES / OTP_MAX_ATTEMPTS              | OTP policy.                                        | 10 / 5                                        |
| PAYOUT_AUTO_APPROVE_MAX_KOBO                    | Largest payout approved automatically.             | 50000000 (NGN 500,000)                        |
| MAX_SCREENING_QUESTIONS / MAX_APPLICATION_FILES | Application limits (BR-17, BR-18).                 | 5 / 5                                         |
| MAX_APPLICATION_FILE_MB / MAX_PORTFOLIO_SAMPLES | File size and portfolio sample limits.             | 10 / 5                                        |
| JOB_PREMODERATION_ENABLED                       | Hold new jobs for staff review before publication. | false                                         |

## 6.14 Notifications Module (P1)

Delivers in-app notifications and dispatches email and SMS through provider interfaces, using queued jobs with retry and a dead-letter strategy. It listens to domain events and owns the Notification entity (Laravel’s notifications table). Templates and channel preferences are configuration. Transactional messages (OTP, payment, payout) use the most reliable SMS route offered by the chosen provider; promotional routes MUST NOT be used for them.

## 6.15 Messaging Module (P1)

One-to-one conversations between a client and a worker, optionally linked to a job or contract. Owns Conversation, ConversationParticipant and Message. Messages are plain text with optional attachments (Media). Participants are authorised by policy; staff access is audited. Contact-detail leakage detection and abuse reporting are Later.

## 6.16 Reviews Module (P1)

After a contract reaches COMPLETED, each party may leave one rating (1–5) and comment about the other. Owns Review. A unique constraint on (contract_id, reviewer_profile_id) enforces one review per party per contract. Average rating and count are denormalised onto the reviewed profile by a queued listener. Staff may hide a review (ModerationEvent).

## 6.17 Disputes & Support Module (P1)

A dispute is opened against an ACTIVE or DELIVERED contract. Opening it freezes escrow (BR-26). Staff review evidence (Media), converse via DisputeEvent records and resolve by releasing, refunding or splitting the escrow. Owns Dispute, DisputeEvent and SupportTicket. General support tickets follow a simple open → in progress → resolved → closed lifecycle.

## 6.18 Subscriptions Module (P1)

Worker subscription plans and proposal “connects”. Owns SubscriptionPlan, Subscription and ConnectsLedger. Subscription billing reuses the Payments module and gateway abstraction. Connect balances are ledgered like money: every grant and spend is an append-only entry. Plan prices and connect allowances are TBD.

## 6.19 Planned Modules (Later)

| **Capability**                                                | **Design hook already in place**                                                                               |
|---------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Paid add-ons (featured job, extended review, extra revisions) | Payment supports multiple purposes; Contracts and Jobs carry revision/review parameters.                       |
| Milestone escrow and part-payment                             | Contract is a single-amount agreement today; contract_milestones can be added with escrow holds per milestone. |
| Additional payment providers                                  | PaymentGatewayInterface and the gateway manager.                                                               |
| Career hub, resume parsing                                    | Profiles attributes versioning; Media for resume files.                                                        |
| Public API for third parties                                  | URI-versioned REST API; token abilities.                                                                       |

## 6.20 Domain Event Catalogue

| **Event**                                           | **Emitted by** | **Typical listeners**                      |
|-----------------------------------------------------|----------------|--------------------------------------------|
| UserRegistered                                      | Identity       | Notifications (verification OTP)           |
| ProfileSubmitted / Activated / Rejected / Suspended | Profiles       | Notifications, Administration queues       |
| VerificationApproved / Rejected                     | Verification   | Profiles (activation check), Notifications |
| JobPublished                                        | Jobs           | Notifications (matching workers, P1)       |
| ProposalSubmitted / Accepted                        | Proposals      | Notifications, Contracts                   |
| ContractCreated / Funded / Completed / Cancelled    | Contracts      | Notifications, Reviews, Jobs               |
| PaymentSucceeded / Failed                           | Payments       | Contracts, Notifications                   |
| EscrowReleased                                      | Payments       | Wallet, Notifications                      |
| PayoutRequested / Paid / Failed                     | Wallet         | Notifications, Administration              |
| DisputeOpened / Resolved                            | Disputes       | Payments (freeze/settle), Notifications    |

# 7. Integrations and Provider Abstraction

## 7.1 Purpose

GigsHive depends on external services for payments, identity checks, SMS, email and file storage. This chapter defines how those dependencies are isolated so that providers can be replaced without touching business code.

## 7.2 The Provider Abstraction Pattern

1.  **Interface.** A provider-neutral PHP interface in Shared/Integrations/\<Area\> defines what the domain needs, using DTOs only (no vendor types).

2.  **Adapter.** One class per vendor implements the interface and translates to and from the vendor API.

3.  **Manager.** A Laravel Manager resolves the adapter from configuration (config/payments.php, config/kyc.php, config/sms.php) and binds it in the service container.

4.  **Fake.** A fake adapter implements the same interface for automated tests and local development.

5.  **Mapping.** Vendor statuses and errors are mapped to GigsHive enums and exceptions inside the adapter.

> **Rule:** Domain code MUST type-hint the interface, never an adapter. Switching Paystack for another gateway is a configuration change plus a new adapter, with no change to Contracts, Payments or Wallet services.

## 7.3 Payment Gateway Interface

> interface PaymentGatewayInterface
>
> {
>
> public function name(): string;
>
> public function initialize(PaymentInitRequest \$request): PaymentInitResult;
>
> public function verify(string \$reference): PaymentVerification;
>
> public function parseWebhook(Request \$request): ?GatewayWebhookEvent; // validates signature
>
> public function refund(RefundRequest \$request): RefundResult;
>
> }

- First adapter: **Paystack**. Adapter-specific details (endpoints, signature header, event names) live only in the adapter.

- All amounts cross the interface as integer kobo. The adapter converts to the vendor’s expected unit.

- Every request carries our unique reference; the adapter MUST be safe to call twice with the same reference.

## 7.4 Payout (Transfer) Gateway Interface

> interface PayoutGatewayInterface
>
> {
>
> public function listBanks(): array;
>
> public function resolveAccount(string \$bankCode, string \$accountNumber): ResolvedAccount;
>
> public function createRecipient(RecipientRequest \$request): RecipientResult;
>
> public function transfer(TransferRequest \$request): TransferResult;
>
> public function verifyTransfer(string \$reference): TransferVerification;
>
> public function parseWebhook(Request \$request): ?GatewayWebhookEvent;
>
> }

A single adapter class MAY implement both gateway interfaces, but the domain depends on them separately so payout and collection can use different vendors later.

## 7.5 KYC Provider Interface

> interface KycProviderInterface
>
> {
>
> public function supports(KycType \$type): bool;
>
> public function verify(KycRequest \$request): KycResult; // MATCHED \| MISMATCH \| UNAVAILABLE
>
> }

- The KYC vendor is **TBD**. Availability and terms of Nigerian identity APIs change; the interface plus the manual-review fallback guarantees the product can launch regardless.

- UNAVAILABLE is a first-class result: the verification moves to IN_REVIEW instead of failing.

- Raw identifiers are passed to the provider in memory only and are never logged or persisted (§10.6).

## 7.6 SMS Provider Interface

> interface SmsProviderInterface
>
> {
>
> public function send(SmsMessage \$message): SmsResult; // \$message-\>purpose: TRANSACTIONAL \| PROMOTIONAL
>
> public function parseDeliveryReport(Request \$request): ?DeliveryReport;
>
> }

The SMS provider is **TBD**. The interface distinguishes transactional from promotional traffic so adapters can select the appropriate vendor route. OTPs MUST use the transactional route.

## 7.7 Email

Email uses Laravel’s built-in mailer abstraction (Mail, mailers and transports), which already isolates the provider. The provider is **TBD**. Mailables are queued, and sender domain authentication (SPF, DKIM, DMARC) is a deployment prerequisite.

## 7.8 Object Storage

File storage uses Laravel’s filesystem disks (Flysystem). Private files use a private disk and short-lived signed URLs; public assets use a public disk or CDN. Local development uses the local disk; staging and production use an S3-compatible object store (**TBD**).

## 7.9 Webhook Handling Standard

1.  Endpoints are POST /api/v1/webhooks/{provider} and are **outside** the user authentication middleware.

2.  The adapter verifies the vendor signature on the **raw request body** before anything else. Invalid signatures return 401 and are logged without the body.

3.  The raw event is stored with a unique constraint on (provider, event_id) to make receipt idempotent.

4.  The endpoint returns 200 quickly; processing happens on the payments queue.

5.  Processing re-verifies critical facts with the provider API, then applies state changes in a transaction.

6.  Failed processing is retried with backoff and surfaces in an admin “failed webhooks” view.

7.  Out-of-order events are tolerated: a handler checks current state and ignores events that would move an entity backwards.

## 7.10 Adding or Replacing a Provider

1.  Implement the interface in a new adapter class.

2.  Add a driver entry to the relevant manager and configuration file.

3.  Run the shared **interface conformance test suite** against the new adapter using recorded vendor fixtures.

4.  Enable it in staging; reconcile test transactions; then switch the configuration in production.

# 8. Database Architecture

## 8.1 Purpose

This chapter states the database design principles and cross-cutting conventions. Entity and field definitions are in the Database Design Documentation v1.1, which is the source of truth for schema.

## 8.2 Source of Truth

Schema work MUST trace back to the Database Design Documentation, not to this Blueprint or to any UI artifact. If a module needs a schema change, the Database Design Documentation is amended first, then the migration is written.

## 8.3 Design Principles

- **Normalise by default**; denormalise deliberately and document why (for example profile rating averages).

- **Integer money** in kobo (BIGINT UNSIGNED) plus a currency code. Never FLOAT or DOUBLE; avoid DECIMAL for stored balances.

- **ULID primary keys** (CHAR(26)), generated in the application. They are non-enumerable and time-sortable, which keeps InnoDB inserts well-ordered.

- **Strings, not database ENUMs.** Statuses and types are VARCHAR columns cast to PHP backed enums. Adding a value needs no ALTER TABLE on a large table.

- **JSON columns** (attributes, metadata) only for genuinely flexible shapes, with a version column and application-layer validation. Never for data that is queried, joined or constrained.

- **Immutable records** for ledgers and audit logs (insert-only, no updates, no soft deletes) and immutable payloads for webhook events (only processing-status columns change).

- **Soft deletes** (deleted_at) only on user-facing entities where history matters. Financial records are never deleted.

- **Constraints in the database** wherever MySQL can enforce them: foreign keys, unique keys, NOT NULL, check constraints.

## 8.4 Database Technology

| **Item**                  | **Standard**                                                                                  |
|---------------------------|-----------------------------------------------------------------------------------------------|
| Engine / version          | MySQL 8.0 or later; InnoDB.                                                                   |
| Character set / collation | utf8mb4 / utf8mb4_0900_ai_ci (or the managed service default; confirm at provisioning).       |
| Time zone                 | Server and connection in UTC. Convert to Africa/Lagos only at presentation.                   |
| Isolation                 | Default REPEATABLE READ. Money-affecting code uses explicit row locks (§8.8).                 |
| Migrations                | Laravel migrations in database/migrations, one ordered history, reviewed by the schema owner. |

## 8.5 Entity Relationship Overview

<img src="media/image3.png" title="Figure 3. Entity relationship overview (blue: P0 core, amber: P1, green: administration)" style="width:6.25in;height:4.22917in" alt="Figure 3. Entity relationship overview (blue: P0 core, amber: P1, green: administration)" />

*Figure 3. Entity relationship overview (blue: P0 core, amber: P1, green: administration)*

## 8.6 Naming Conventions

| **Element**            | **Convention**            | **Example**                                               |
|------------------------|---------------------------|-----------------------------------------------------------|
| Table                  | snake_case, plural        | job_posts, ledger_entries                                 |
| Column                 | snake_case                | agreed_amount_kobo                                        |
| Primary key            | id (ULID)                 | id                                                        |
| Foreign key            | \<singular_table\>\_id    | contract_id; role-specific when needed: client_profile_id |
| Money column           | suffix \_kobo             | client_fee_kobo                                           |
| Timestamp              | suffix \_at               | delivered_at                                              |
| Boolean                | is\_ / has\_ prefix       | is_default                                                |
| Index                  | idx\_\<table\>\_\<cols\>  | idx_job_posts_status_category_id                          |
| Unique                 | uq\_\<table\>\_\<cols\>   | uq_proposals_job_post_id_worker_profile_id                |
| Foreign key constraint | fk\_\<table\>\_\<column\> | fk_contracts_proposal_id                                  |

> **Convention change:** Entity names in documents are PascalCase (JobPost); physical tables and columns are snake_case, matching Laravel and Eloquent defaults.

## 8.7 Money and Time

- All arithmetic goes through the Money value object. Percentages are applied with explicit rounding rules (rounding mode TBD with the fee decision) and the result is stored.

- Fees are computed once, at contract creation, and stored on the contract (BR-25).

- Timestamps are stored in UTC. API output uses ISO 8601 with offset.

- Deadlines (review window, expiry) are stored as absolute timestamps, not durations, so changing configuration never moves an existing deadline.

## 8.8 Transactions and Concurrency

Any operation that moves money or changes a contract’s financial state MUST run inside a database transaction and lock the rows it depends on.

> DB::transaction(function () use (\$contractId) {
>
> \$contract = Contract::whereKey(\$contractId)-\>lockForUpdate()-\>firstOrFail();
>
> \$escrow = EscrowHold::where('contract_id', \$contract-\>id)-\>lockForUpdate()-\>firstOrFail();
>
> // verify state, apply changes, write ledger entries, emit events after commit
>
> }, attempts: 3);

- Events and queue dispatches that depend on the transaction MUST be dispatched **after commit** (afterCommit).

- External API calls MUST NOT be made while holding row locks. Call first, then commit; or record intent, commit, call on a queue, and reconcile.

- Idempotency is enforced by unique references and idempotency keys, not by hoping a call is made once.

- Lock ordering: always contract → escrow → wallet to avoid deadlocks.

## 8.9 Auditing

audit_logs records privileged and financial actions: actor, action, subject type/id, before and after values, IP, user agent and request id. It is insert-only. Services call a shared auditing helper; controllers MUST NOT audit directly.

## 8.10 Migrations and Seeding

- Migrations MUST be reversible where practical and MUST be backward-compatible with the previously deployed application version (expand → migrate → contract).

- Seeders create reference data only (categories, roles, permissions, default configuration keys). Demo data is in separate, non-production seeders.

- No production data is ever copied to non-production environments without anonymisation.

# 9. API Design

## 9.1 Purpose

This chapter defines the REST API conventions that the frontend team builds against. The API is the product’s only external interface.

## 9.2 Design Principles

- Resource-oriented, predictable URLs.

- Stateless requests; authentication on every request.

- Consistent envelopes for success, pagination and errors.

- Backward compatibility within a major version.

- Never expose internal IDs or sensitive fields; ULIDs are the only identifiers.

## 9.3 Versioning

The version is in the URI: /api/v1/.... Within v1, only additive, backward-compatible changes are allowed (new optional fields, new endpoints). Breaking changes require /api/v2, with v1 supported for a documented deprecation period.

## 9.4 Endpoint Conventions

- Plural, kebab-case nouns: /job-posts is avoided in favour of the product term /jobs; multi-word resources use kebab-case (/bank-accounts).

- Standard verbs: GET read, POST create or action, PATCH partial update, DELETE remove. PUT is not used.

- State transitions are explicit sub-resources: POST /contracts/{id}/approve, not PATCH with a status field.

- Staff endpoints live under /admin and require staff authentication and permissions.

- Listing endpoints support filtering, sorting and pagination via query parameters.

## 9.5 Request and Response Standards

> // Success (single) // Success (collection) // Error
>
> { "data": { ... } } { "data": \[ ... \], { "error": {
>
> "meta": { "next_cursor": "01J...", "code": "CONTRACT_NOT_FUNDED",
>
> "per_page": 20 } } "message": "Human-readable text",
>
> "details": { "field": \["..."\] },
>
> "request_id": "01J..." } }

- Output is produced exclusively by Laravel API Resources.

- Money is returned as { "amount_kobo": 1250000, "currency": "NGN" }; clients format for display.

- Lists use cursor pagination by default; page-number pagination is allowed for admin tables.

- Request bodies are JSON; file uploads use multipart/form-data.

- Every response carries an X-Request-Id header, also present in logs.

## 9.6 Authentication and Authorization

- Clients authenticate with Authorization: Bearer \<token\> (Sanctum personal access tokens, Proposed).

- Tokens carry abilities (for example client, worker, staff); middleware checks ability, policies check record ownership, and permissions guard staff actions.

- Webhooks are unauthenticated by user and authenticated by signature (§7.9).

## 9.7 Error Handling

| **HTTP** | **When**                                                                   | **Example code**                                                                                |
|----------|----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| 400      | Malformed request.                                                         | BAD_REQUEST                                                                                     |
| 401      | Missing, invalid or expired credentials; invalid webhook signature.        | UNAUTHENTICATED                                                                                 |
| 403      | Authenticated but not permitted; profile not active.                       | FORBIDDEN, PROFILE_NOT_ACTIVE                                                                   |
| 404      | Resource not found or not visible to the caller.                           | NOT_FOUND                                                                                       |
| 409      | State conflict or duplicate.                                               | INVALID_STATE_TRANSITION, DUPLICATE_PROPOSAL, QUESTIONS_LOCKED                                  |
| 422      | Validation failure.                                                        | VALIDATION_FAILED, SCREENING_ANSWER_REQUIRED, AGREED_AMOUNT_REQUIRED, ATTACHMENT_LIMIT_EXCEEDED |
| 429      | Rate limit exceeded.                                                       | TOO_MANY_REQUESTS                                                                               |
| 5xx      | Unexpected server or provider failure. Details are logged, never returned. | SERVER_ERROR, PROVIDER_UNAVAILABLE                                                              |

Domain exceptions extend a base DomainException carrying a stable error code. A single exception handler maps them to the envelope above. Error code values are part of the API contract and MUST NOT change within a version.

## 9.8 Idempotency

Unsafe endpoints that create financial effects (POST /contracts/{id}/fund, POST /payouts, POST /refunds by staff) REQUIRE an Idempotency-Key header. The first result is stored for a retention period; a repeat with the same key and body returns the stored result; the same key with a different body returns 409.

## 9.9 P0 Endpoint Catalogue

Indicative catalogue for the MVP. Exact shapes are finalised in the generated OpenAPI document. Paths are relative to /api/v1.

### Authentication and account

| **Method and path**                              | **Purpose**                           | **Auth**      |
|--------------------------------------------------|---------------------------------------|---------------|
| POST /auth/register                              | Create user account.                  | Public        |
| POST /auth/verify-email                          | Confirm email OTP.                    | Public / user |
| POST /auth/login                                 | Issue token.                          | Public        |
| POST /auth/logout                                | Revoke current token.                 | User          |
| POST /auth/forgot-password, /auth/reset-password | Password recovery.                    | Public        |
| POST /admin/auth/login, /admin/auth/verify-otp   | Staff two-step login.                 | Public        |
| GET /me                                          | Current user and profiles.            | User          |
| POST /auth/verify-phone; /auth/resend-otp        | Verify a phone number; resend an OTP. | User          |

### Profiles, verification, media, catalog

| **Method and path**                  | **Purpose**                                                                                 | **Auth**       |
|--------------------------------------|---------------------------------------------------------------------------------------------|----------------|
| POST /profiles; PATCH /profiles/{id} | Create and edit own profile.                                                                | User           |
| POST /profiles/{id}/submit           | Submit for review.                                                                          | Owner          |
| GET /workers; GET /workers/{id}      | Browse and view active worker profiles.                                                     | Public / user  |
| POST /profiles/{id}/verifications    | Submit KYC evidence.                                                                        | Owner          |
| POST /media                          | Upload a file.                                                                              | User           |
| GET /categories                      | Category tree.                                                                              | Public         |
| GET /profiles/{id}                   | Owner projection (address, status_reason, suspended_until) or public projection for others. | Owner / public |
| GET /profiles/{id}/verifications     | Own verification list: status and last four characters only.                                | Owner          |
| GET /media/{id}/signed-url           | Short-lived URL for a private file the caller may see.                                      | Party / staff  |
| GET /config/public                   | Public limits: uploads, screening questions, attachments, review window, revision limit.    | Public         |

### Jobs, proposals, contracts

| **Method and path**                                      | **Purpose**                                                                                            | **Auth**        |
|----------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-----------------|
| POST /jobs; PATCH /jobs/{id}                             | Create and edit job drafts.                                                                            | Client          |
| POST /jobs/{id}/publish; /close; /cancel                 | Job lifecycle.                                                                                         | Client          |
| GET /jobs; GET /jobs/{id}                                | Discover and view open jobs. GET /jobs?mine=true lists the client’s own jobs in every status.          | Public / user   |
| POST /jobs/{id}/proposals                                | Submit a proposal or job application.                                                                  | Worker          |
| PATCH /proposals/{id}                                    | Edit while SUBMITTED.                                                                                  | Worker          |
| POST /proposals/{id}/attachments                         | Upload application files (Media, APPLICATION_ATTACHMENT).                                              | Worker          |
| GET /jobs/{id}/proposals                                 | List proposals for own job.                                                                            | Client          |
| POST /proposals/{id}/accept; /reject; /withdraw          | Decide or withdraw. Accept takes agreed_amount_kobo, required when the proposal has no amount (BR-19). | Client / worker |
| GET /contracts; GET /contracts/{id}                      | View own contracts.                                                                                    | Party           |
| POST /contracts/{id}/fund                                | Start payment (idempotent).                                                                            | Client          |
| POST /contracts/{id}/deliverables                        | Submit work.                                                                                           | Worker          |
| POST /contracts/{id}/approve; /request-revision; /cancel | Review decisions.                                                                                      | Client / party  |
| GET /proposals                                           | List the worker’s own proposals and applications (mine=true).                                          | Worker          |

### Wallet, payouts, webhooks

| **Method and path**                                 | **Purpose**                                        | **Auth**  |
|-----------------------------------------------------|----------------------------------------------------|-----------|
| GET /wallet; GET /wallet/transactions               | Balance and statement.                             | Worker    |
| GET/POST /bank-accounts; DELETE /bank-accounts/{id} | Manage payout accounts (resolved before save).     | Worker    |
| POST /payouts; GET /payouts                         | Request and list withdrawals (idempotent).         | Worker    |
| POST /webhooks/{provider}                           | Gateway events.                                    | Signature |
| GET /banks; POST /bank-accounts/resolve             | Bank list and account-name resolution before save. | Worker    |

### Administration (staff)

| **Method and path**                                                                | **Purpose**                                    | **Permission**       |
|------------------------------------------------------------------------------------|------------------------------------------------|----------------------|
| GET /admin/profiles; POST /admin/profiles/{id}/approve\|reject\|suspend\|reinstate | Profile review and moderation.                 | profiles.review      |
| GET /admin/verifications; POST /admin/verifications/{id}/approve\|reject           | KYC review queue.                              | verifications.review |
| GET /admin/jobs; POST /admin/jobs/{id}/remove                                      | Job moderation.                                | jobs.moderate        |
| GET /admin/contracts; GET /admin/payments; GET /admin/payouts                      | Operational read models.                       | finance.view         |
| POST /admin/payouts/{id}/approve\|cancel                                           | Payout control (if manual approval adopted).   | finance.manage       |
| GET/PATCH /admin/config                                                            | Platform configuration.                        | config.manage        |
| GET /admin/audit-logs                                                              | Audit trail.                                   | audit.view           |
| GET/POST/PATCH /admin/categories                                                   | Catalog management.                            | catalog.manage       |
| GET /admin/dashboard                                                               | Counts for the console home.                   | dashboard.view       |
| GET /admin/webhooks/failed; GET /admin/reconciliation                              | Failed webhooks and the reconciliation report. | payments.view        |
| GET/POST/PATCH /admin/staff                                                        | Staff accounts and roles.                      | staff.manage         |

## 9.10 API Documentation

An OpenAPI 3 document is generated from routes, FormRequests and Resources on every build (tool TBD) and published to the frontend team. A pull request that changes an endpoint MUST update the generated specification; CI fails if the committed spec is stale.

# 10. Security

## 10.1 Purpose

This chapter defines the security controls the backend MUST implement. Security is designed in; it is not a later hardening pass.

## 10.2 Authentication

- Passwords are hashed with Laravel’s hasher (bcrypt or Argon2id) and never logged or returned. Minimum strength and breached-password checks SHOULD be applied.

- Email verification is mandatory before marketplace actions (BR-02). OTPs are single-use, short-lived, stored hashed, attempt-limited and throttled per user and per IP.

- Login is throttled and returns the same error for unknown user and wrong password.

## 10.3 Tokens and Sessions

- Sanctum personal access tokens are issued per device with named abilities and an expiry; tokens are stored hashed server-side.

- Logout revokes the token. Password change and account suspension revoke all tokens.

- The token refresh strategy and whether the web frontend uses cookie-based SPA authentication (requires a shared parent domain) are open decisions (§16.3). Bearer tokens are the default.

- If cookie mode is adopted, CSRF protection and SameSite settings MUST be enabled.

## 10.4 Staff Authentication

Staff log in with email and password followed by a mandatory OTP (Proposed). Staff accounts are created only by a SUPER_ADMIN, are not publicly registrable (BR-05), and every login is audited. Optional TOTP authenticator support is a Later enhancement.

## 10.5 Authorization (RBAC and Policies)

- **Roles** group **permissions**. Code checks permissions (for example profiles.review), never role names.

- **Policies** enforce record-level ownership (a client can only read their own contracts).

- Authorization is enforced in the HTTP layer and re-checked in services for privileged operations.

- Default deny: a new route without an explicit policy or permission MUST fail review.

## 10.6 Data Protection and Sensitive Data

| **Data**                        | **Treatment**                                                                                         |
|---------------------------------|-------------------------------------------------------------------------------------------------------|
| Passwords, OTPs                 | Hashed. Never logged.                                                                                 |
| Identity numbers (NIN/BVN etc.) | HMAC-SHA256 hash for duplicate detection + last four characters. Raw value is never stored or logged. |
| KYC documents                   | Private disk; signed, short-lived URLs; staff access audited.                                         |
| Bank account numbers            | Encrypted at rest (Laravel encrypted cast); last four displayed.                                      |
| Payment card data               | Never touches GigsHive servers; handled entirely by the gateway.                                      |
| Webhook payloads                | Stored; secrets and personal data minimised; access restricted to finance staff.                      |
| API tokens and keys             | Environment configuration only. Never committed. Rotated on suspicion of exposure.                    |

- Ordinary API Resources MUST NOT include restricted fields (BR-42). A test asserts this for every Resource.

- Logs are scrubbed of tokens, OTPs, identity numbers and full bank numbers.

- The platform processes personal data of Nigerian residents. Compliance with Nigerian data-protection law (including lawful basis, retention, data-subject rights and breach notification) requires legal review before launch (§16.3).

## 10.7 Transport and Storage Security

- HTTPS everywhere; HSTS enabled; TLS terminated at the load balancer or proxy.

- Database and Redis are reachable only from the private network; Redis requires authentication.

- Backups are encrypted.

- Secrets live in the platform secret store or environment, never in the repository.

## 10.8 Input Validation

- Every endpoint validates input in a FormRequest with explicit rules; unknown fields are ignored, not trusted.

- File uploads are validated for MIME type (by content), extension and size, stored under generated names, and never executed.

- JSON attributes are validated per profile type and version before persistence.

- Output encoding is the frontend’s responsibility; the API never returns user content as HTML.

## 10.9 Logging and Monitoring

- Structured JSON logs with request_id, user_id (ULID) and module.

- Security-relevant events (failed logins, OTP lockouts, permission denials, webhook signature failures) are logged at warning level and alerted on thresholds.

- Errors are reported to an error tracker (**TBD**) with PII scrubbing.

## 10.10 Rate Limiting and Abuse Prevention

| **Surface**                         | **Limit approach**                                                                |
|-------------------------------------|-----------------------------------------------------------------------------------|
| Login, OTP, password reset          | Strict per account and per IP.                                                    |
| Registration                        | Per IP; CAPTCHA considered if abused.                                             |
| Proposal submission, messaging (P1) | Per profile.                                                                      |
| Webhooks                            | Signature required; per-IP throttle generous to avoid dropping legitimate bursts. |
| General API                         | Default per-user and per-IP limits stored in Redis.                               |

Numeric limits are configuration; planning values are in §6.13.

## 10.11 OWASP Top 10 Considerations

| **Risk**                                   | **Mitigation**                                                                        |
|--------------------------------------------|---------------------------------------------------------------------------------------|
| Broken access control                      | Default-deny policies and permissions; ownership tests for every resource.            |
| Cryptographic failures                     | Hashing/encryption standards in §10.6; TLS everywhere.                                |
| Injection                                  | Eloquent/query builder bindings only; no string-built SQL; validated input.           |
| Insecure design                            | Threat review of money flows; idempotency; ledger invariants.                         |
| Security misconfiguration                  | Debug off outside local; configuration reviewed per environment; headers hardened.    |
| Vulnerable components                      | composer audit in CI; dependency updates reviewed.                                    |
| Identification and authentication failures | Throttling, OTP, token revocation.                                                    |
| Software and data integrity failures       | Signed webhooks; pinned dependencies; CI-only deployments.                            |
| Logging and monitoring failures            | Audit log and structured logs (§10.9).                                                |
| SSRF                                       | No user-supplied URLs fetched server-side; provider hosts are fixed in configuration. |

## 10.12 Financial Security Controls

- Never trust client-reported payment status; verify with the gateway (BR-30).

- Amounts are always computed server-side from stored contract values.

- Webhook handlers are idempotent and re-verify with the provider.

- Staff financial actions (refund, payout approval, adjustment) require specific permissions, are audited, and SHOULD require a second approver above a configured threshold (threshold TBD).

- Daily reconciliation compares our records with the gateway’s settlement data; discrepancies raise alerts.

# 11. Testing Strategy

## 11.1 Purpose

Tests protect correctness, especially for money. This chapter defines the levels of testing, what must be covered, and how provider integrations are tested without real network calls.

## 11.2 Testing Levels

| **Level**                      | **Scope**                                                                                                      | **Notes**                                         |
|--------------------------------|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| Unit                           | Value objects (Money), fee calculations, state-machine guards, DTO mapping.                                    | No database; fast.                                |
| Feature (HTTP)                 | Endpoint behaviour: validation, authorization, responses, error codes.                                         | Real MySQL test database; fake providers.         |
| Integration                    | Services with database and queues: funding flow, release flow, payout flow, webhook idempotency.               | Real MySQL and Redis in CI.                       |
| Adapter conformance            | Every provider adapter passes the same interface suite using recorded fixtures.                                | Run when an adapter changes.                      |
| Module boundary (architecture) | Fails the build if a module imports another module’s models or services, or domain code references an adapter. | Pest architecture tests or equivalent (tool TBD). |
| End-to-end                     | Critical journeys across the API in staging with provider sandbox accounts.                                    | Pre-release.                                      |

## 11.3 Coverage Expectations

- Every business rule (BR-nn) has at least one test that cites its ID in the test name.

- Every state-machine transition, valid and invalid, is tested.

- Payments, Escrow, Wallet and Contracts modules have the strictest coverage; a numeric threshold will be set in CI (Proposed: line coverage ≥ 90% for these modules, ≥ 75% overall).

- Every API Resource has a test proving restricted fields are absent.

## 11.4 Priority Scenarios

| **Area**             | **Must-test scenarios**                                                                                                            |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Payment funding      | Success; duplicate webhook; webhook before client redirect; failed payment; abandoned payment; amount mismatch; invalid signature. |
| Escrow release       | Approval; auto-release at deadline; concurrent approval and auto-release (exactly one wins); release during dispute is blocked.    |
| Refunds and disputes | Full refund; partial split; refund exceeding paid amount rejected.                                                                 |
| Payout               | Success; gateway failure with compensating credit; insufficient balance; double-click idempotency; reversal after paid.            |
| Ledger               | Balance equals ledger sum after every scenario; no negative balance under concurrency.                                             |
| Authorization        | Cross-tenant access attempts on every resource; suspended profile actions; staff without permission.                               |

## 11.5 Test Data

- Model factories for every entity; named states for lifecycle stages.

- Provider fakes (FakePaymentGateway, FakeKycProvider, FakeSmsProvider) are the default in all tests.

- Time-dependent logic uses a controllable clock.

- No test depends on production data or live provider credentials.

# 12. CI/CD

## 12.1 Purpose

Every change reaches production through an automated, repeatable pipeline. The CI provider is **TBD**; the pipeline stages below are provider-neutral.

## 12.2 Branching Strategy

- Trunk-based with short-lived feature branches off main.

- main is always releasable and protected: pull request, passing pipeline and at least one approving review are required (with two backend engineers, the other engineer reviews).

- Branch names: feature/\<module\>-\<short-name\>, fix/\<short-name\>, chore/\<short-name\>.

- Commits follow Conventional Commits.

- Releases are tagged vMAJOR.MINOR.PATCH.

## 12.3 Pipeline Stages

1.  **Install** dependencies from lockfile; cache.

2.  **Static checks:** code style (Pint), static analysis (Larastan), composer audit, secret scanning.

3.  **Tests:** unit, feature, integration and architecture tests against MySQL and Redis service containers.

4.  **Migration check:** run all migrations on an empty database; verify rollback of the latest migration where applicable.

5.  **API spec check:** regenerate OpenAPI and fail if it differs from the committed file.

6.  **Build:** produce the container image.

7.  **Deploy to staging** automatically from main; smoke tests.

8.  **Deploy to production** on tagged release with manual approval.

## 12.4 Environments

| **Environment** | **Purpose**                | **Data**         | **Providers**                    |
|-----------------|----------------------------|------------------|----------------------------------|
| Local           | Development                | Seeded demo data | Fakes or sandbox                 |
| CI              | Automated tests            | Ephemeral        | Fakes                            |
| Staging         | Integration and acceptance | Synthetic        | Provider sandbox/test mode       |
| Production      | Live                       | Real             | Live credentials in secret store |

## 12.5 Quality Gates

☐ Pipeline green (style, static analysis, tests, audit, migration and spec checks).

☐ At least one approving review.

☐ Migration impact and API changes described in the pull request.

☐ Tests for new business rules, citing rule IDs.

☐ No secrets, no debug code, no unrelated refactors.

# 13. Deployment Strategy

## 13.1 Purpose

This chapter defines how the application is packaged, released and operated. Hosting provider and region are **TBD**; the design is container-based and portable.

## 13.2 Containerisation

- One application image is used for web, queue worker and scheduler processes; the process type is selected by command.

- Images are built once in CI and promoted unchanged across environments.

- Configuration is injected through environment variables; no environment-specific image builds.

- Local development uses Docker Compose with MySQL, Redis and a mail catcher.

## 13.3 Database Migrations

- Run as a separate release step before new application instances take traffic.

- Backward-compatible changes only (expand → migrate → contract), so the previous version keeps working during rollout.

- Large-table changes use online schema-change techniques and are scheduled.

- Every release has a documented rollback plan; data-destructive migrations require explicit approval.

## 13.4 Scheduled Jobs

The scheduler runs on exactly one instance with onOneServer() and withoutOverlapping(). Every scheduled command is idempotent. Intervals are Proposed.

| **Command**                       | **Frequency**    | **Purpose**                                                              |
|-----------------------------------|------------------|--------------------------------------------------------------------------|
| contracts:auto-release            | Every 5 minutes  | Release escrow for DELIVERED contracts whose review deadline has passed. |
| payments:expire-abandoned         | Every 10 minutes | Mark stale pending payments ABANDONED.                                   |
| payments:reconcile-pending        | Every 15 minutes | Verify pending payments with the gateway; recover missed webhooks.       |
| payouts:reconcile-processing      | Every 15 minutes | Verify processing payouts with the gateway.                              |
| jobs:expire-open                  | Hourly           | Expire jobs past JOB_EXPIRY_DAYS.                                        |
| profiles:lift-expired-suspensions | Hourly           | Reinstate temporarily suspended profiles.                                |
| wallet:verify-ledger              | Nightly          | Check invariants I1 and I2; alert on drift.                              |
| verification:expire               | Daily            | Expire time-limited verifications.                                       |
| auth:prune                        | Daily            | Delete expired OTPs and tokens.                                          |
| subscriptions:renew (P1)          | Hourly           | Renew and expire subscriptions.                                          |
| horizon:snapshot                  | Every 5 minutes  | Queue metrics (if Horizon adopted).                                      |

## 13.5 Release Process

1.  Merge to main; pipeline deploys to staging.

2.  Run smoke and acceptance checks on staging.

3.  Tag a release; production deployment is approved manually.

4.  Run migrations; roll out new web and worker instances gradually; restart queue workers gracefully.

5.  Verify health checks and key dashboards; keep the previous image ready for rollback.

## 13.6 Health Checks and Observability

- Liveness endpoint (/up) and a deeper readiness endpoint checking MySQL and Redis.

- Metrics: request rate, latency, error rate, queue depth and age, failed jobs, webhook failures, payment success rate, payout failure rate.

- Alerts on: failed webhook processing, queue backlog, ledger invariant failures, reconciliation discrepancies, elevated 5xx.

- Debug tools (for example Telescope) MUST NOT be enabled in production.

## 13.7 Configuration Management

- Environment variables for infrastructure and secrets; PlatformConfig for business parameters that staff may change.

- Configuration is cached in production (config:cache); code never calls env() outside configuration files.

- A documented .env.example lists every variable without values.

## 13.8 Backups and Recovery

- Automated, encrypted, regularly tested MySQL backups with point-in-time recovery where the host supports it.

- Recovery point and recovery time objectives: **TBD**.

- Object storage versioning for KYC and delivery files.

# 14. Scalability

## 14.1 Purpose

The MVP targets simplicity. This chapter records how the architecture scales when load justifies it, so that scaling work is incremental rather than a rewrite.

## 14.2 Horizontal Scaling

The web tier is stateless: sessions are not used for API authentication; cache, locks and throttles are in Redis; uploads go to object storage. Add instances behind the load balancer as needed.

## 14.3 Caching

- Cache read-mostly data: category tree, platform configuration, public worker profiles, job list pages (short TTL).

- Invalidate through domain events, not time alone.

- Never cache financial balances or authorization decisions beyond a request.

## 14.4 Background Job Scaling

Queues are separated by purpose so that slow or failing work cannot starve critical work: payments (highest priority), notifications, kyc, default. Worker counts are scaled per queue. Jobs are idempotent, retried with backoff, and failures are visible in the admin console.

## 14.5 Database Scaling Considerations

- Indexes are designed with the Database Design Documentation and reviewed against real query plans before launch.

- First steps: query optimisation, connection pooling, larger instance.

- Next: read replicas for read-heavy endpoints (job discovery, public profiles); writes and money paths stay on the primary.

- Later: archive old ledger/notification rows; consider table partitioning for ledger_entries and audit_logs; consider a dedicated search engine if discovery outgrows MySQL.

## 14.6 Path to Service Extraction

Because modules communicate only through public service interfaces and events, a module can be extracted by replacing its in-process interface implementation with an HTTP or message client. Suggested extraction order, from lowest to highest risk:

1.  Notifications (already asynchronous, stateless).

2.  Messaging (high write volume, self-contained).

3.  Verification (heavy third-party interaction).

4.  Media processing.

5.  Payments, Escrow and Wallet last, and only with a clear need, because they rely on single-database transactions.

# 15. Engineering Standards

## 15.1 Purpose

These standards keep the codebase uniform across modules and contributors.

## 15.2 Coding Standards

- PSR-12 style enforced by Laravel Pint; declare(strict_types=1); in all new files.

- Typed properties, parameters and return types everywhere; static analysis at a level agreed in CI (Proposed: Larastan level 6 or higher, raised over time).

- DTOs are readonly classes; statuses and types are backed enums.

- Controllers: one public method per action, no business logic; services: one responsibility, named by use case.

- Prefer constructor injection of interfaces; no service location or facades inside domain services except for framework primitives (DB, Log, Cache).

- No static state; no logic in migrations beyond schema.

## 15.3 Naming Conventions

| **Element**              | **Convention**                                       | **Example**                                   |
|--------------------------|------------------------------------------------------|-----------------------------------------------|
| Module directory         | PascalCase, plural noun or domain                    | Payments                                      |
| Class                    | PascalCase, role-revealing                           | ReleaseEscrowService, FundContractRequest     |
| Public service interface | \<Name\>ServiceInterface                             | EscrowServiceInterface                        |
| Enum                     | PascalCase name; UPPER_SNAKE cases stored as strings | ContractStatus::PENDING_FUNDING               |
| Event                    | Past tense                                           | ContractFunded                                |
| Job / command            | Imperative                                           | ProcessPaymentWebhook, contracts:auto-release |
| Route name               | module.resource.action                               | contracts.fund                                |
| Config key (business)    | UPPER_SNAKE                                          | REVIEW_WINDOW_DAYS                            |

## 15.4 Error Handling Standards

- Throw domain exceptions with stable error codes; never return false/null to signal business failure.

- Catch exceptions only where recovery or translation is meaningful; never swallow silently.

- Provider adapters convert vendor errors into ProviderUnavailable, ProviderRejected or ProviderInvalidResponse; domain code reacts to those.

- User-facing messages never contain stack traces, SQL or provider payloads.

## 15.5 Validation Standards

Input validation lives in FormRequest classes. Business-state validation (for example “contract must be funded”) lives in services and throws domain exceptions. Database constraints are the last line of defence and MUST agree with both.

## 15.6 Logging Standards

- Use the PSR logger with structured context; never string-concatenate data into messages.

- Levels: error for failures needing action; warning for anomalies; info for business milestones (payment succeeded); debug only in non-production.

- Never log secrets or restricted data (§10.6).

## 15.7 Git Workflow and Code Review

- Small, single-purpose pull requests following the template (summary, migration impact, API changes, tests, module dependencies).

- Reviewers check boundaries, authorization, transactions around money, idempotency and test quality, not just style.

- No force-push to main; no direct commits to main.

## 15.8 Documentation Standards

- This Blueprint, the Database Design Documentation and the MVP Plan are updated in the same pull request as the change that affects them, or in a follow-up recorded in the PR.

- Public service interfaces carry docblocks describing contract, exceptions and idempotency.

- Architecture decisions that change a rule here are recorded in the Decisions section (§16.2).

# 16. Changelog and Open Items

## 16.1 Document History

| **Version**   | **Date**      | **Summary**                                                                                                                                                                                                                                                                                  |
|---------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1.0           | October 2026  | Initial release. Establishes the GigsHive backend architecture on Laravel (modular monolith), MySQL, Redis and a REST API; provider abstraction for payments, KYC and SMS; escrow, wallet and payout design; engineering standards.                                                          |
| 1.1           | November 2026 | Added job application submission: BR-16 to BR-18, proposal edit and attachment endpoints, glossary term, Proposals module update.                                                                                                                                                            |
| 1.1 (aligned) | November 2026 | Aligned with Frontend v1.1 and the Architecture Decisions: endpoints added to §9.9 (own lists, profile and verification reads, signed URL, public config, phone verification, banks, console endpoints), BR-19, error codes, configuration values (§6.13), open items closed with decisions. |

## 16.2 Proposed Decisions Awaiting Confirmation

These choices are recommended in this document but have not been formally confirmed by the team. They are consistent with confirmed decisions and can be changed without redesigning the architecture.

| **\#** | **Proposal**                                                                                                     | **Where**    |
|--------|------------------------------------------------------------------------------------------------------------------|--------------|
| PD-01  | Laravel Sanctum bearer tokens for API authentication.                                                            | §10.3        |
| PD-02  | spatie/laravel-permission for RBAC; staff role set.                                                              | §6.3, §10.5  |
| PD-03  | Laravel Horizon for queue supervision.                                                                           | §4.4         |
| PD-04  | ULID primary keys; string statuses instead of database ENUMs.                                                    | §8.3         |
| PD-05  | Central migration history owned by the schema owner.                                                             | §5.2         |
| PD-06  | Staff login = password + mandatory email OTP.                                                                    | §10.4        |
| PD-07  | Job returns to OPEN when its contract is cancelled before funding.                                               | §6.8         |
| PD-08  | Append-only ledger with wallet and platform-revenue wallets; escrow as a distinct record with SETTLED semantics. | §6.11, §6.12 |
| PD-09  | Pest + architecture tests; Larastan level 6+; coverage thresholds.                                               | §11          |
| PD-10  | Architecture decisions D1 to D25 accepted by the engineering lead (docs/ARCHITECTURE_DECISIONS.md).              | All          |

## 16.3 Open Items

| **\#** | **Open item**                                                                                                                                                                                                                                            | **Impact**                          | **Decision owner**        |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|---------------------------|
| OI-01  | Fee model values and formulas (client fee, worker fee, subscriptions); rounding mode. Planning values set (Architecture Decisions D14): worker fee 10 percent, client fee 0 percent, half-up rounding; all configuration.                                | BR-25, §6.10, §6.13                 | Product owner             |
| OI-02  | Review window length; revision limit; auto-release policy. Decided: 7-day review window, 2 revisions, auto-release at window end.                                                                                                                        | BR-23, BR-24                        | Product owner             |
| OI-03  | Refund policy, including whether the client fee is refundable. Decided: full escrow refund before any deliverable; client fee non-refundable once ACTIVE.                                                                                                | BR-36, §6.11                        | Product owner + legal     |
| OI-04  | KYC provider; which identifiers are required for workers and for clients; whether client profiles need review. Decided: workers BVN or NIN plus ID document; clients no KYC and no review (ACTIVE after email verification); fake provider until chosen. | §6.4, §6.5, §7.5                    | Product owner + tech lead |
| OI-05  | Whether one user may hold both client and worker profiles. Decided: allowed; one user may hold a client and a worker profile.                                                                                                                            | §3.3                                | Product owner             |
| OI-06  | Payout processing: automatic or staff-approved; thresholds for dual approval. Decided: automatic payouts up to NGN 500,000; staff approval above that and for a new bank account's first payout.                                                         | §6.12, §10.12                       | Product owner + finance   |
| OI-07  | SMS provider, email provider, object storage provider.                                                                                                                                                                                                   | §7.6–7.8                            | Tech lead                 |
| OI-08  | Hosting provider, region, CI provider, error tracker, backup RPO/RTO.                                                                                                                                                                                    | §12, §13                            | Tech lead                 |
| OI-09  | Cookie-based SPA auth vs bearer tokens; token refresh strategy; frontend domains. Decided: bearer tokens on the API; the web apps hold them server-side behind a session cookie.                                                                         | §10.3                               | Tech lead + frontend      |
| OI-10  | Pre-publication moderation of jobs. Decided: pre-publication moderation off at launch (configuration switch).                                                                                                                                            | §6.8                                | Product owner             |
| OI-11  | Legal review: terms of service, privacy policy, data-protection obligations, and the escrow-holding model through a payment provider. Counsel review before public launch.                                                                               | §6.11, §10.6                        | Owner + Nigerian counsel  |
| OI-12  | PHP and Laravel versions to pin at project kickoff.                                                                                                                                                                                                      | §4.4                                | Tech lead                 |
| OI-13  | Numeric non-functional targets (availability, latency) and rate limits.                                                                                                                                                                                  | §2.9, §10.10                        | Tech lead                 |
| OI-14  | Confirmation of the P0/P1/Later feature split. Confirmed as documented.                                                                                                                                                                                  | §2.8; MVP Plan §3                   | Product owner             |
| OI-15  | Pricing flow for job applications with no price (where the price is set before the contract is funded). Decided: the client supplies agreed_amount_kobo when accepting an unpriced application (BR-19); it becomes the contract amount.                  | §6.9; DB Design OI-15               | Product owner             |
| OI-16  | Screening-question and attachment limits; whether SHORTLISTED is needed. Decided: 5 screening questions, 2,000 characters per answer, 5 files of 10 MB, 5 portfolio samples; no SHORTLISTED in the MVP.                                                  | §6.9, BR-17, BR-18; DB Design OI-16 | Product owner             |

# Appendix A: Referenced Documents

| **Document**                                      | **Version**               | **Use**                                                                               |
|---------------------------------------------------|---------------------------|---------------------------------------------------------------------------------------|
| GigsHive Database Design Documentation            | 1.1                       | Authoritative schema reference.                                                       |
| GigsHive MVP Scope & Implementation Plan          | 1.1                       | Scope, slices, ownership, acceptance.                                                 |
| Laravel documentation (release in use)            | Pinned at kickoff         | Framework reference.                                                                  |
| Payment provider API documentation (Paystack)     | Current at implementation | Adapter implementation.                                                               |
| GigsHive Frontend Engineering Blueprint           | 1.1                       | Consumer of this API; Data and State Design Appendix C lists requests to the backend. |
| GigsHive Frontend Data and State Design           | 1.1                       | Consumer of this API; Data and State Design Appendix C lists requests to the backend. |
| GigsHive Frontend MVP Scope & Implementation Plan | 1.1                       | Consumer of this API; Data and State Design Appendix C lists requests to the backend. |

## Appendix B: Glossary

| **Term**                 | **Definition**                                                                                                      |
|--------------------------|---------------------------------------------------------------------------------------------------------------------|
| Client                   | A user profile that posts jobs and pays for work.                                                                   |
| Worker                   | A user profile that submits proposals and performs work; either a Creator or an Artisan.                            |
| Creator                  | A worker who delivers digital services (development, design, writing, marketing, etc.).                             |
| Artisan                  | A worker who delivers skilled physical services (tailoring, carpentry, plumbing, electrical, event planning, etc.). |
| Staff                    | Internal user with administrative permissions.                                                                      |
| Job                      | A client’s posted request for work.                                                                                 |
| RFQ                      | Request for quote; a job variant where workers respond with priced quotes (P1).                                     |
| Proposal                 | A worker’s offer on a job: a priced proposal, or a job application where price is optional.                         |
| Job application          | A proposal on an APPLICATION job: cover letter, screening answers, availability, portfolio samples and files.       |
| Contract                 | The agreement created when a proposal is accepted; carries the price snapshot and lifecycle.                        |
| Escrow                   | Funds paid by the client and held, as a recorded obligation, until release or refund.                               |
| Wallet                   | A worker’s balance of released earnings, backed by the ledger.                                                      |
| Ledger                   | Append-only record of every balance movement.                                                                       |
| Payout                   | A withdrawal from a wallet to a bank account.                                                                       |
| KYC                      | Know Your Customer: identity verification.                                                                          |
| Connect                  | A unit spent to submit a proposal under a subscription plan (P1).                                                   |
| Kobo                     | One hundredth of a Naira; the unit in which all money is stored.                                                    |
| ULID                     | Universally unique lexicographically sortable identifier.                                                           |
| Idempotency              | Property that repeating an operation yields the same result as performing it once.                                  |
| Public service interface | The PHP interface through which one module uses another.                                                            |
| Modular monolith         | One deployable application organised into strictly separated business modules.                                      |

**END OF GIGSHIVE BACKEND ENGINEERING BLUEPRINT v1.1**

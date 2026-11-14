# Data and State Design Documentation

*Client-side data model, cache, state machines and routes for the GigsHive frontend*

**Version 1.1 (Draft) · Frontend Engineering Team**

Initial draft. Defines how the GigsHive frontend models the data the API returns: domain types per module, what each role may see, query keys and invalidation, UI state machines for every lifecycle, the route map for both applications, form schemas and implementation notes. Derived from the Database Design Documentation v1.1 and the Backend Engineering Blueprint v1.1. Exact response shapes are confirmed by the generated OpenAPI document; where this document and the spec differ, the spec wins on shape. Version 1.1 aligns the document with Backend v1.1 (job applications as proposals), resolves the open items with planning defaults and adds an API coverage appendix.

## Document control

| Item | Value |
|---|---|
| Document | GigsHive Frontend Data and State Design Documentation |
| Version | 1.1 (Draft) |
| Status | Draft: model proposed, pending review with the backend team |
| Date | November 2026 |
| Owner | Frontend Engineering Team (client-model owner role) |
| Source of truth for | Client data modelling, cache keys, UI state machines, route map |
| Related documents | Frontend Engineering Blueprint v1.1; Frontend MVP Scope and Implementation Plan v1.1; Backend Engineering Blueprint v1.1; Database Design Documentation v1.1 (Draft); MVP Scope and Implementation Plan v1.1 (Draft) |
| Implementation status | Design only. No frontend code exists yet. |

## Contents

- [1. Purpose](#1-purpose)
- [2. Key Design Decisions](#2-key-design-decisions)
- [3. Domain Types](#3-domain-types)
- [4. Query Keys and Cache](#4-query-keys-and-cache)
- [5. UI State Machines](#5-ui-state-machines)
- [6. Routes](#6-routes)
- [7. Forms and Validation](#7-forms-and-validation)
- [8. Implementation Notes](#8-implementation-notes)
- [9. Changelog](#9-changelog)
- [10. Open Items Affecting the Frontend Model](#10-open-items-affecting-the-frontend-model)
- [Appendix A: Enumerated Values](#appendix-a-enumerated-values)
- [Appendix B: Data Sensitivity and Browser Handling](#appendix-b-data-sensitivity-and-browser-handling)
- [Appendix C: API Coverage and Requests to Backend](#appendix-c-api-coverage-and-requests-to-backend)


---

## 1. Purpose

This document defines the data and state the GigsHive frontend works with: the types it expects from the API, how those types are cached and refreshed, how each lifecycle appears as a set of UI states and actions, and which URL shows what. It is the primary source of truth for client-side modelling. Types, hooks and screens MUST trace back to this document, not to the Backend Blueprint or a design file directly.

> **Status: **No frontend code exists yet. The backend is also design-only. Field lists below are the client’s view of the entities in the Database Design Documentation, filtered by what the API is expected to expose (§3.1). The OpenAPI document is authoritative for exact shapes; any difference is resolved by amending the spec or this document, never by hand-editing generated types. Undecided items are marked TBD and collected in §10.


### 1.1 How to Read This Document

- §2 explains why the client model looks the way it does.
- §3 lists domain types by module, with exposure and priority.
- §4 defines query keys, lifetimes and invalidation.
- §5 defines status badges and permitted actions for every lifecycle.
- §6 lists routes for both applications; §7 lists form schemas.
- §8 covers implementation notes; §9 and §10 track change and undecided points.
- Appendix A lists every enumerated value (it MUST match the backend); Appendix B classifies data sensitivity and states browser handling.


### 1.2 Type Legend

| Doc type | TypeScript | Notes |
|---|---|---|
| ULID | string (branded Id type per entity) | Opaque identifier; never parsed. |
| String(n) | string | n is the backend maximum, used for form limits. |
| Enum | string-literal union generated from the spec | Backend enums are strings cast to PHP enums, so new values can appear; see §8.4. |
| Kobo | number (integer) | Always inside a Money object on the wire. |
| Money | { amount_kobo: number; currency: string } | Format with the single money utility. |
| DateTime | string (ISO 8601, UTC) parsed to Date at the edge | Displayed in Africa/Lagos. |
| JSON | typed object per variant (for example profile attributes) | Validated by Zod on write; read defensively. |
| Nullable | T \| null | Absent and null are treated alike on read. |

Unless stated otherwise, every entity includes id, created_at and updated_at. The client rarely needs updated_at and does not display it by default.


---

## 2. Key Design Decisions


### 2.1 Types Are Generated, Then Wrapped

Raw types come from the OpenAPI document into packages/api-client and are never edited. Features use thin domain wrappers (for example a Contract with helper getters) defined in each feature’s schemas folder. This keeps the generated layer disposable while giving screens ergonomic types.


### 2.2 Exposure Is a Property of the Type

Each entity has a public, an owner or party, and a staff projection. They are separate types, not one type with optional fields. The web app is compiled without the staff projections, and staff-only restricted projections are only imported in the console. This makes accidental leakage of restricted data a compile error rather than a review finding, mirroring the backend’s “isolated by construction” principle (Database Design §2.5).


### 2.3 Money Is { amount_kobo, currency }

Money is a value object end to end. Arithmetic on money is avoided on the client; where the user types an amount it is parsed once into kobo by the money utility. No floating-point values are stored or submitted. Percentages and fees are never computed on the client for charged amounts.


### 2.4 Identifiers Are Opaque ULIDs

Identifiers are strings that appear in URLs and never carry meaning for the client. Each entity has a branded id type so a contract id cannot be passed where a job id is expected.


### 2.5 Status Is Data; Actions Are Derived

The backend sends a status string. The client derives badge text, tone and the set of permitted actions from three inputs: status, the viewer’s role relative to the record, and permissions. One pure function per entity does this (§5), and it is unit-tested for every combination. Screens never hand-write status checks.


### 2.6 The Server Decides; the Client Mirrors

Derived actions are advisory. A hidden button is a convenience; an API refusal (403, 409, 422) is the real answer and is always handled (Blueprint §7.5). After any mutation the client refetches rather than computing the new state itself.


### 2.7 Profile Attributes Are Versioned JSON

Profiles carry type-specific JSON with an attributes_version. The client keeps one Zod schema per type and version, reads older versions defensively, and writes only the current version. Fields that must be filtered, joined or constrained (category, location, status) are real fields, not attributes (Database Design §2.3).


### 2.8 Restricted Values Are Write-Only on the Client

Identity numbers, account numbers and OTPs are collected, sent, and discarded. The client never reads them back; it displays only the masked values the API returns (last four). They are never put in cache, URL, storage, logs or error reports.


### 2.9 Unknown Enum Values Degrade Gracefully

Because new statuses need only a backend code change, the client treats unrecognised values as a neutral badge with the raw text, disables unknown actions, and reports the unknown value to the error tracker once per session.


### 2.10 Polling Is Bounded and Explicit

The only polling in the MVP is the funding return (§5.7). It has a start, an interval with backoff, and a hard stop. Everything else refreshes on mount, focus or after a mutation.


### 2.11 URL Carries View State

Filters, search, sort and tabs are in the query string so links are shareable and the back button works. Cursors are held in the query cache, not in the URL.


### 2.12 Job Applications Are Proposals

Backend v1.1 models a job application as a proposal. The job’s application_mode (PRICED_BID or APPLICATION) decides whether amount and estimated_days are required (BR-16). The client model therefore extends JobPost and Proposal (§3.8, §3.9) instead of adding an Application type, and the amount of a proposal is nullable. Screening questions live on the job, answers on the proposal, and files are private media with the collection APPLICATION_ATTACHMENT.


### 2.13 Several Profiles, One Login

A user may hold a client and a worker profile (decided default for OI-05). SessionUser.profiles is a list of any length and the active profile is chosen with the profile switcher. Keys and screens that depend on the active profile include its id (§4.1). Suspension is per profile (BR-04).


---

## 3. Domain Types


### 3.1 Exposure Classes

Each type is annotated with who receives it. The classes align with Database Design Appendix B.

| Exposure | Meaning | Where compiled |
|---|---|---|
| Public | May be returned to unauthenticated visitors. | web and admin |
| Party | Owner or counterparty only (for example a contract’s client and worker). | web |
| Staff | Staff with the relevant permission. | admin only |
| Write-only | Collected from the user and sent; never read back. | web (form types) |

Field notes: “P1” marks fields or entities delivered after P0. Limits in String(n) are backend maximums and drive form validation. Fields the backend keeps private (for example profile address) appear only in the owner projection.


### Identity and Session


### 3.2 SessionUser (GET /me)

Priority P0 · Party · The signed-in user and their profiles.

| Field | Type | Notes |
|---|---|---|
| id | UserId |  |
| email | String | Lower-cased. Restricted: displayed only to the owner. |
| phone | String \| null | E.164. |
| email_verified_at, phone_verified_at | DateTime \| null | Drive the verify prompts (BR-02). |
| account_type | Enum | USER or STAFF. Decides the surface. |
| status | Enum | ACTIVE, SUSPENDED, DELETED. |
| profiles | ProfileSummary[] | id, profile_type, worker_type, display_name, status, status_reason, suspended_until. |
| abilities | string[] | Token abilities such as client, worker, staff. Exact delivery per the OpenAPI document (FOI-03). |
| permissions (staff) | string[] | For example profiles.review. Drive console navigation. Exact delivery per the OpenAPI document (FOI-03). |

Staff are users with a staff profile (first name, last name, employment status). Staff identity is shown only in the console. Authentication artefacts (password, OTP codes, tokens) are never typed as readable data.


### Profiles, Verification and Media


### 3.3 Profile

Priority P0 · Public projection, owner projection, staff projection.

| Field | Type | Notes |
|---|---|---|
| id | ProfileId |  |
| profile_type | Enum | CLIENT or WORKER. |
| worker_type | Enum \| null | CREATOR or ARTISAN. Required when WORKER, null otherwise. |
| display_name | String(120) | Public. |
| headline | String(160) \| null | Public. |
| bio | Text \| null | Public. |
| country, state, city | String(2), String(80), String(80) | Public location. Country default NG. |
| address | String(255) \| null | Owner projection only. Never in public types. |
| attributes | Attributes variant | See §3.4. attributes_version selects the schema. |
| categories | CategorySummary[] | With is_primary flag; exactly one primary is expected. |
| status, status_reason, suspended_until | Enum, String(500) \| null, DateTime \| null | Owner and staff projections. Public lists show only ACTIVE profiles. |
| submitted_at, activated_at | DateTime \| null | Owner and staff. |
| rating_average, rating_count | number \| null, number | P1. Public. Denormalised on the server. |
| avatar, cover, portfolio | MediaRef (public) | Public media only. |


### 3.4 Profile Attribute Variants

Shapes are Proposed in Database Design §3.6.1 and finalised with the product owner. Each variant has a Zod schema for writes and a tolerant reader.

| Variant | Fields |
|---|---|
| CLIENT | client_kind (INDIVIDUAL or COMPANY), company_name?, industry?, website? |
| WORKER / CREATOR | years_of_experience (integer), languages (string[]), portfolio_links (URL[]), availability (AVAILABLE, LIMITED, UNAVAILABLE) |
| WORKER / ARTISAN | years_of_experience (integer), service_areas (state and city pairs), certifications (string[]), availability |

> **Rule: **Identity numbers, ID documents and bank details are never part of attributes, in forms or in types (Database Design §2.5, §3.6.1).


### 3.5 KycVerification (client view)

Priority P0 · Party (owner) and Staff projections.

| Field | Type | Notes |
|---|---|---|
| id | VerificationId |  |
| verification_type | Enum | NIN, BVN, CAC, ID_DOCUMENT. Required types are configuration (OI-04); the client reads the required list from the API. |
| method | Enum | PROVIDER or MANUAL. Shown to staff; owners see only progress. |
| status | Enum | PENDING, IN_REVIEW, VERIFIED, REJECTED, EXPIRED. |
| identifier_last4 | String(4) \| null | Display only. |
| rejection_reason | String(500) \| null | Owner and staff. |
| submitted_at, verified_at, expires_at | DateTime \| null |  |
| (write) identifier | string | Write-only. Sent once; never held after submit (§2.8). |
| (write) documents | MediaId[] | Private uploads referenced on submit. |

Staff-only fields (provider, provider_reference, provider_result, identifier_hash, submitted_data, reviewed_by) exist only in the console projection and are masked by default. The hash is never rendered.


### 3.6 Media

Priority P0 · Party or Public by visibility.

| Field | Type | Notes |
|---|---|---|
| id | MediaId |  |
| collection | Enum | AVATAR, COVER, PORTFOLIO, KYC_DOCUMENT, JOB_ATTACHMENT, APPLICATION_ATTACHMENT, DELIVERABLE, DISPUTE_EVIDENCE, MESSAGE_ATTACHMENT. |
| visibility | Enum | PUBLIC or PRIVATE. Private files open through signed URLs. |
| original_name | String(255) | Display only. |
| mime_type, size_bytes | String(100), number | Display and client pre-checks. |
| url | string \| null | Public files only. Private files have no stable URL. |


### Catalog, Jobs and Proposals


### 3.7 Category

Priority P0 · Public.

| Field | Type | Notes |
|---|---|---|
| id, slug | CategoryId, String(120) | Slug unique. |
| name | String(100) |  |
| parent_id | CategoryId \| null | Tree of at most two levels (Proposed). |
| category_type | Enum | DIGITAL or PHYSICAL. |
| description, sort_order, is_active | String(500) \| null, number, boolean | Inactive categories are not offered in pickers. |


### 3.8 JobPost

Priority P0 · Public for OPEN jobs; owner and staff projections add status data.

| Field | Type | Notes |
|---|---|---|
| id | JobId |  |
| client | ProfileSummary (public) | Display name and rating only. |
| category | CategorySummary |  |
| post_type | Enum | JOB only in P0. RFQ is P1. |
| title, description | String(160), Text |  |
| work_mode | Enum | REMOTE, ONSITE, HYBRID. State and city required for ONSITE and HYBRID. |
| location_state, location_city | String(80) \| null |  |
| budget_type | Enum | FIXED or RANGE. |
| budget_min, budget_max | Money, Money \| null | For FIXED, only the minimum (the budget) is set. Maximum is required for RANGE. |
| desired_completion_date | Date \| null |  |
| application_mode | Enum | PRICED_BID (default) or APPLICATION. Chosen before publishing; read-only afterwards (BR-16). |
| screening_questions | ScreeningQuestion[] \| null | Up to 5 of { id, text, required }. Locked once the job has a proposal (BR-17). |
| status | Enum | DRAFT, OPEN, IN_PROGRESS, CLOSED, CANCELLED, EXPIRED, REMOVED. |
| removal_reason | String(500) \| null | Owner projection. |
| proposals_count | number | Denormalised counter; may lag briefly. |
| published_at, expires_at, closed_at | DateTime \| null |  |


### 3.9 Proposal

Priority P0 · Party (worker; job owner).

| Field | Type | Notes |
|---|---|---|
| id | ProposalId |  |
| job_post_id, worker (summary) | JobId, ProfileSummary |  |
| cover_letter | Text |  |
| amount | Money \| null | Required on PRICED_BID jobs; null for an application without a price. Positive and within the job’s limits when set (BR-15, BR-16). |
| estimated_days | number \| null | Required on PRICED_BID jobs; optional on APPLICATION jobs. |
| available_from | Date \| null | The date the worker can start. |
| screening_answers | Answer[] \| null | { question_id, answer }. Every required question must be answered (BR-17). Visible to the worker, the job’s client and authorised staff. |
| portfolio_media_ids | MediaId[] | Up to 5 of the worker’s own PORTFOLIO media (BR-18). The API validates ownership. |
| attachments | MediaRef[] | Collection APPLICATION_ATTACHMENT, private, up to 5 (BR-18). Opened by signed URL on demand. |
| status | Enum | SUBMITTED, ACCEPTED, REJECTED, WITHDRAWN, EXPIRED. |
| connects_spent | number | P1. |
| submitted_at, decided_at, withdrawn_at | DateTime \| null |  |


### Contracts and Deliverables


### 3.10 Contract

Priority P0 · Party only. Staff projection adds operational fields.

| Field | Type | Notes |
|---|---|---|
| id | ContractId |  |
| job_post_id, proposal_id | JobId, ProposalId |  |
| client, worker | ProfileSummary |  |
| title, scope_summary | String(160), Text \| null | Snapshots taken at creation. |
| agreed_amount | Money | Price agreed with the worker. |
| client_fee, worker_fee | Money, Money | Snapshotted (BR-25). May be zero. Worker fee is shown to the worker only. |
| total_charge | Money | What the client pays: agreed amount plus client fee. |
| status | Enum | PENDING_FUNDING, ACTIVE, DELIVERED, COMPLETED, CANCELLED, DISPUTED. |
| revision_limit, revisions_used | number, number | Remaining revisions are derived for display. |
| due_at | DateTime \| null | Agreed delivery date. |
| funded_at, delivered_at, completed_at, cancelled_at | DateTime \| null |  |
| review_deadline_at | DateTime \| null | Set on delivery; drives auto-release (BR-23). |
| cancelled_by, cancellation_reason | ProfileSummary \| null, String(500) \| null |  |
| fee_config_snapshot | not exposed | Audit data; shown to staff only if exposed. |


### 3.11 Deliverable

Priority P0 · Party.

| Field | Type | Notes |
|---|---|---|
| id | DeliverableId |  |
| contract_id | ContractId |  |
| sequence | number | 1 for the first submission; increments with each revision. |
| message | Text | Worker’s delivery note. |
| status | Enum | SUBMITTED, ACCEPTED, REVISION_REQUESTED. |
| revision_note | Text \| null | Client feedback when a revision is requested. |
| files | MediaRef[] (private) | Collection DELIVERABLE; opened via signed URLs. |
| submitted_at, responded_at | DateTime \| null |  |


### Payments, Wallet and Payouts


### 3.12 Payment (client view)

Priority P0 · Party (payer). Staff projection adds gateway fields.

| Field | Type | Notes |
|---|---|---|
| id | PaymentId |  |
| purpose | Enum | CONTRACT_FUNDING (P0), SUBSCRIPTION (P1), ADD_ON (Later). |
| contract_id | ContractId \| null | Required for CONTRACT_FUNDING. |
| amount | Money | Equals the contract total charge for funding. |
| status | Enum | INITIATED, PENDING, SUCCEEDED, FAILED, ABANDONED. |
| failure_reason | String(255) \| null | Shown plainly to the payer. |
| authorization_url | string \| null | Hosted payment page. Returned by the funding call; allow-listed host only (Blueprint §10.7). Never persisted. |
| initiated_at, paid_at, expires_at | DateTime \| null |  |

Escrow is not shown as a standalone object to users. The contract workspace presents escrow as funding state (for example “Funds held securely”) derived from contract status and, where the API exposes it, hold status (PENDING, HELD, FROZEN, SETTLED). Gateway fields (channel, gateway fee, references) are staff-only.


### 3.13 Wallet and Transactions

Priority P0 · Party (worker). Restricted data.

| Field | Type | Notes |
|---|---|---|
| wallet.balance | Money | Available balance; never negative (BR-32). |
| wallet.status | Enum | ACTIVE or FROZEN. A frozen wallet shows an explanatory banner. |
| transaction.id | string |  |
| transaction.entry_type | Enum | ESCROW_RELEASE, PLATFORM_FEE, PAYOUT, PAYOUT_REVERSAL, ADJUSTMENT, SUBSCRIPTION_REVENUE (P1). |
| transaction.direction | Enum | CREDIT or DEBIT. Amount is always positive; direction gives the sign. |
| transaction.amount, balance_after | Money, Money | balance_after is displayed as returned. |
| transaction.description, created_at | String(255), DateTime |  |
| transaction.contract_id | ContractId \| null | Links to the contract. |

The statement shows the ledger as returned. The client never reconstructs a balance by summing entries.


### 3.14 BankAccount

Priority P0 · Party (worker). Restricted.

| Field | Type | Notes |
|---|---|---|
| id | BankAccountId |  |
| bank_code, bank_name | String(20), String(100) | From the API’s bank list. |
| account_name | String(150) | As resolved by the gateway; the user confirms it before saving. |
| account_number_last4 | String(4) | Only masked digits are ever shown. |
| is_default | boolean | One default per profile. |
| (write) account_number | string | Write-only. Entered once to resolve and save. |


### 3.15 Payout

Priority P0 · Party (worker). Staff projection adds approver and gateway fields.

| Field | Type | Notes |
|---|---|---|
| id | PayoutId |  |
| amount | Money | Debited from the wallet at request time. |
| fee, net_amount | Money, Money | Displayed as returned; fee values are configuration (OI-01). |
| status | Enum | REQUESTED, PROCESSING, PAID, FAILED, REVERSED, CANCELLED. |
| bank_name, account_last4, account_name | String | Snapshot, so history survives account deletion. |
| failure_reason | String(255) \| null |  |
| requested_at, processed_at | DateTime, DateTime \| null |  |
| approved_at | DateTime \| null | Only if manual approval is adopted (OI-06). |


### Administration (console only)

| Type | Fields the console uses | Permission |
|---|---|---|
| ProfileReviewItem | Profile staff projection, submitted_at, status, KYC summary | profiles.review |
| VerificationReviewItem | KycVerification staff projection, linked profile, documents (signed URLs) | verifications.review |
| JobModerationItem | Job staff projection, owner, removal reason | jobs.moderate |
| ContractAdminView, PaymentAdminView, PayoutAdminView | Operational read models with gateway references, fees and statuses | finance.view |
| FailedWebhookItem | event type, reference, attempts, error message, received_at (payload not shown by default) | finance.view |
| PlatformConfigItem | group, key, value, value_type, description | config.manage |
| AuditLogEntry | actor, actor_type, action, subject, before and after values (redacted), ip_address, request_id, created_at | audit.view |
| StaffAccount | name, email, role, employment status | SUPER_ADMIN |


### 3.16 P1 Types (reserved)

| Entity | Client shape | Priority |
|---|---|---|
| Notification | id, type, data, read_at, created_at | P1 |
| Conversation, Message | participants, last_message_at; sender, body, created_at, attachments | P1 |
| Review | rating (1 to 5), comment, status, reviewer, reviewee, contract | P1 |
| Dispute, DisputeEvent | status, resolution, amounts, timeline events, evidence | P1 |
| SupportTicket | subject, category, priority, status, description | P1 |
| SubscriptionPlan, Subscription, connects | plan, price, interval; status and period; connects balance | P1 |
| Skill | id, name, slug, category | P1 |


---

## 4. Query Keys and Cache


### 4.1 Key Convention

Keys are arrays of the form [resource, scope, params]. A feature owns its keys and exports invalidation helpers; other features call the helpers and never build another feature’s keys.


### 4.2 Key Catalogue

| Key | Endpoint | Staleness | Notes |
|---|---|---|---|
| [“session”] | GET /me | Short | Seeded on server render; refetch on login and profile changes. |
| [“categories”, “tree”] | GET /categories | Hours | Prefetched. |
| [“workers”, “list”, filters] | GET /workers | ~1 min | Infinite query by cursor. |
| [“workers”, “detail”, id] | GET /workers/{id} | ~1 min |  |
| [“profiles”, “own”, id] | GET /me (profile) / profile endpoint | Short | Owner projection; a dedicated read is requested (Appendix C, R3). |
| [“verifications”, profileId] | verification status | Zero | Progress display. |
| [“jobs”, “list”, filters] | GET /jobs | ~1 min | Infinite query; filters from URL. |
| [“jobs”, “detail”, id] | GET /jobs/{id} | Short |  |
| [“jobs”, “mine”, filters] | GET /jobs (own) | Zero | Owner view; requested as GET /jobs with an own-jobs filter (Appendix C, R1). |
| [“proposals”, “forJob”, jobId] | GET /jobs/{id}/proposals | Zero | Owner only. |
| [“proposals”, “mine”] | own proposals list | Zero | Requested as an own-proposals list (Appendix C, R2). |
| [“contracts”, “list”, filters] | GET /contracts | Zero |  |
| [“contracts”, “detail”, id] | GET /contracts/{id} | Zero | Polled during funding (§5.7). |
| [“wallet”] | GET /wallet | Zero |  |
| [“wallet”, “transactions”, filters] | GET /wallet/transactions | Zero | Infinite query. |
| [“bank-accounts”] | GET /bank-accounts | Short |  |
| [“payouts”, “list”] | GET /payouts | Zero |  |
| [“admin”, queue, filters] | GET /admin/... | Zero | Page-number pagination allowed. |


### 4.3 Invalidation Matrix

After a successful mutation the listed keys are invalidated and refetched. Cache is not patched for financial or lifecycle changes.

| Mutation | Invalidates |
|---|---|
| Login, logout, verify email or phone, password change | session; all private keys cleared on logout |
| Create, edit or submit profile | session, profiles own, workers detail |
| Submit KYC | verifications, session |
| Create, publish, close, cancel job | jobs mine, jobs detail, jobs list |
| Submit, edit or withdraw proposal | proposals mine, proposals forJob, jobs detail |
| Accept proposal | proposals forJob, jobs detail, jobs mine, contracts list |
| Reject proposal | proposals forJob |
| Fund contract (start) | contracts detail (then polling) |
| Submit deliverable, approve, request revision, cancel | contracts detail, contracts list, wallet (on approve) |
| Add or delete bank account | bank-accounts |
| Request payout | payouts list, wallet, wallet transactions |
| Staff approve, reject, suspend, remove, configure | the relevant admin queue and detail keys |


### 4.4 Pagination in the Cache

- Cursor lists use infinite queries: pages are stored by key and the next cursor is read from meta.next_cursor; a null cursor ends the list.
- A filter change creates a different key and starts again from the first page.
- Scroll position is restored from the cache on back navigation.
- Items already seen are not reloaded when a user returns within the staleness window.


### 4.5 What Is Never Cached Beyond Memory

- Signed URLs for private files.
- Gateway authorization URLs.
- Any write-only values (identifiers, account numbers, OTP codes).
- Restricted data is excluded from persisted query caches; if offline persistence is ever added it is limited to public data.


---

## 5. UI State Machines


### 5.1 Purpose and Method

Each lifecycle defined by the backend becomes a UI state set. For every status the table gives the badge label, the tone and the actions the interface offers. Actions are derived by one pure function per entity: availableActions(entity, viewer, permissions). The function is exhaustively unit-tested. Tones are neutral, info, success, warning and danger; colour is never the only signal. Transitions themselves are owned by the backend (Blueprint §6) and are not reimplemented.

> **Reminder: **Offering an action does not guarantee it will succeed. The API may refuse with 403 or 409 and the interface handles both (Frontend Blueprint §7.5, §8.7).


### 5.2 Profile

Source: Blueprint §6.4. Applies to the owner’s view; staff see the same statuses with review actions in the console.

| Status | Badge label | Tone | Who sees what / permitted actions |
|---|---|---|---|
| INCOMPLETE | Incomplete | neutral | Owner: edit, submit (when complete and email verified). Shows a checklist of missing items. |
| PENDING_REVIEW | Pending review | info | Owner: read-only, explanation of what happens next. Staff: approve or reject. |
| ACTIVE | Active | success | Owner: edit, use marketplace. Public: visible. Staff: suspend. |
| REJECTED | Needs changes | warning | Owner: sees status_reason, edit, resubmit. Staff: view. |
| SUSPENDED | Suspended | danger | Owner: sees reason and end date if set; marketplace actions blocked; account area still available. Staff: reinstate. |
| DELETED | Deleted | neutral | Terminal. Not shown publicly; owner cannot access. |

Transitions shown to the user: INCOMPLETE to PENDING_REVIEW on submit; PENDING_REVIEW to ACTIVE or REJECTED by staff; REJECTED to PENDING_REVIEW on resubmit; ACTIVE and SUSPENDED by staff or an automated rule.


### 5.3 Job

Source: Blueprint §6.8; statuses from Database Design §3.11.

| Status | Badge label | Tone | Who sees what / permitted actions |
|---|---|---|---|
| DRAFT | Draft | neutral | Owner: edit, publish (profile ACTIVE, BR-10), delete. Not public. |
| OPEN | Open | success | Public: view, workers propose. Owner: edit (application mode is fixed once published; screening questions are locked once a proposal exists), close, cancel, review proposals. |
| IN_PROGRESS | In progress | info | Owner: open the contract. Public: no longer listed. |
| CLOSED | Closed | neutral | Owner: view. No new proposals. |
| CANCELLED | Cancelled | neutral | Owner: view. |
| EXPIRED | Expired | warning | Owner: view, repost as a new draft. |
| REMOVED | Removed | danger | Owner: sees removal_reason. Not public. Staff: view. |


### 5.4 Proposal

Source: Blueprint §6.9.

| Status | Badge label | Tone | Who sees what / permitted actions |
|---|---|---|---|
| SUBMITTED | Submitted | info | Worker: edit, withdraw. Client: accept, reject. |
| ACCEPTED | Accepted | success | Both: open the resulting contract. |
| REJECTED | Not selected | neutral | Worker: view. No resubmission unless the API allows. |
| WITHDRAWN | Withdrawn | neutral | Worker: edit and resubmit (BR-12). Client: not shown. |
| EXPIRED | Expired | neutral | View only. Job closed or expired. |

Applications use the same statuses. SHORTLISTED is not part of the MVP (OI-16 default); status maps have a default entry, so adding it later needs no screen change. Accepting an application that has no amount opens a dialog where the client enters the agreed price; it is sent with the accept request and becomes the contract amount (OI-15 default, Appendix C request R7).


### 5.5 Contract

Source: Blueprint §6.10. The central workspace. “Client” and “Worker” mean the viewer’s party role.

| Status | Badge label | Tone | Who sees what / permitted actions |
|---|---|---|---|
| PENDING_FUNDING | Awaiting payment | warning | Client: Fund, Cancel. Worker: view, Cancel; waiting message. No deliverables yet (BR-21). |
| ACTIVE | In progress | info | Worker: submit deliverable. Client: view, message (P1). Both: cancel through the contract cancel action (consequence shown first), open dispute (P1). Shows due date and revisions remaining. |
| DELIVERED | Delivered, in review | info | Client: Approve, Request revision (only if revisions remain, BR-24), open dispute (P1). Worker: view; sees review deadline and auto-release notice. Shows review_deadline_at. |
| COMPLETED | Completed | success | Both: view. Review prompt (P1). Worker: link to wallet. |
| CANCELLED | Cancelled | neutral | Both: view, with cancellation reason and who cancelled. |
| DISPUTED | In dispute | danger | Both: view; funds frozen notice (BR-26); evidence (P1). Staff: resolve (P1). Until disputes ship: contact support. |

Derived display values: revisions remaining = revision_limit minus revisions_used (never below zero); time to deadline from review_deadline_at; a funding-deadline countdown only if the API supplies a deadline (Appendix C, R8).


### 5.6 Deliverable

Source: Database Design §3.14.

| Status | Badge label | Tone | Who sees what / permitted actions |
|---|---|---|---|
| SUBMITTED | Awaiting review | info | Client: Approve (approves contract), Request revision. Worker: view. |
| ACCEPTED | Accepted | success | View only. |
| REVISION_REQUESTED | Revision requested | warning | Worker: sees revision_note, submits the next deliverable (sequence + 1). Client: view. |


### 5.7 Funding Return (client-side flow state)

This is one of two client-originated state machines (the other is application submission, §5.12). It exists on the funding dialog and the payment return page and reads backend status; it never invents it.

| State | Entered when | Shown | Exits to |
|---|---|---|---|
| IDLE | Funding dialog opened | Amount, fee, total charge from the contract. Idempotency key created. | INITIATING on confirm |
| INITIATING | POST /contracts/{id}/fund in flight | Spinner; submit disabled. | REDIRECTING on success; ERROR on failure |
| REDIRECTING | API returned an authorization URL on an allow-listed host | Short message; browser navigates. | (leaves the app) |
| RETURNED_PENDING | Return route loaded; contract still PENDING_FUNDING | Waiting message; polling. | SUCCESS, FAILED, or TIMED_OUT |
| SUCCESS | Contract status is ACTIVE | Confirmation; link to workspace. | Workspace |
| FAILED | API reports failed or abandoned payment | Reason; Retry (new payment and new key). | IDLE |
| TIMED_OUT | Polling window elapsed with no result | Do not pay again; the payment may still complete; refresh; contact support with reference. | RETURNED_PENDING on refresh |
| ERROR | Initiation failed (network, 409, 5xx) | Message by error code; retry with the same key if the cause was transient. | INITIATING |

- Polling parameters (Proposed): start at 3 seconds, back off to 10 seconds, stop after about 2 minutes (FOI-03). Polling pauses while the tab is hidden and resumes on focus.
- Query-string values on the return route (reference, status, trxref) are ignored for decisions; at most the reference is shown to the user for support.
- Opening the contract page at any later time shows the correct state without this flow.


### 5.8 Payout

Source: Blueprint §6.12. Funds are reserved at request time.

| Status | Badge label | Tone | Who sees what / permitted actions |
|---|---|---|---|
| REQUESTED | Requested | info | Worker: view; cancel while the contract is PENDING_FUNDING. Staff: approve or cancel if manual approval exists (OI-06). |
| PROCESSING | Processing | info | Worker: view. Refreshes on focus. |
| PAID | Paid | success | Worker: view with bank name and last four digits. |
| FAILED | Failed | danger | Worker: sees reason; funds returned to wallet (BR-35). Can request again. |
| REVERSED | Reversed | warning | Worker: funds returned to wallet; explanation. |
| CANCELLED | Cancelled | neutral | View only; funds returned. |


### 5.9 KYC Verification

Source: Blueprint §6.5.

| Status | Badge label | Tone | Who sees what / permitted actions |
|---|---|---|---|
| PENDING | Submitted | info | Owner: view, wait. Provider check may be running. |
| IN_REVIEW | In review | info | Owner: view. Provider outage also appears here, never as an error to the user. |
| VERIFIED | Verified | success | Owner: view, last four shown. Staff: view. |
| REJECTED | Needs attention | warning | Owner: sees reason, resubmit. Staff: view. |
| EXPIRED | Expired | warning | Owner: resubmit. |


### 5.10 Upload

| State | Behaviour |
|---|---|
| IDLE | Drop zone with accepted types and size. |
| VALIDATING | Client pre-check of type and size; failure shows a plain message and does not send. |
| UPLOADING | Progress; cancel allowed; the owning form cannot submit until uploads finish. |
| DONE | Preview and remove; id kept for the owning form. |
| FAILED | Reason from the API code or a connectivity message; retry keeps the file in memory. |


### 5.11 Session

| State | Meaning | Behaviour |
|---|---|---|
| ANONYMOUS | No session | Public pages only; private routes redirect to login with the destination remembered. |
| AUTHENTICATED | Session valid; /me loaded | Normal operation. |
| UNVERIFIED | Email (or phone) not yet verified | Persistent prompt; marketplace actions gated (BR-02). |
| STAFF_OTP_PENDING | Staff password accepted, OTP not yet verified | Only the OTP screen is reachable. |
| EXPIRED | A 401 was received | Clear session, redirect to login once, restore destination afterwards. |
| SUSPENDED | Account or profile suspended | Explanation banner; limited access as the API dictates. |


### 5.12 Application Submission (client-side flow state)

The second client-originated state machine. It lives on the proposal or application form because the proposal is saved first and files upload afterwards. It reads backend results and never invents them.

| State | Entered when | Shown | Exits to |
|---|---|---|---|
| EDITING | Form opened or edited | Fields per job mode; required answers marked; files queued locally (no bytes stored). | SAVING on submit when valid |
| SAVING | POST /jobs/{id}/proposals (or PATCH) in flight | Spinner; submit disabled. | UPLOADING on success with files; DONE without files; ERROR on failure |
| UPLOADING | Proposal saved; files uploading to /proposals/{id}/attachments | Per-file progress and cancel. | DONE when all files succeed; PARTIAL if some fail |
| PARTIAL | Proposal saved but at least one file failed | Submitted notice with an attachments warning; Retry per file; the client can already see the application. | UPLOADING on retry; DONE when resolved |
| DONE | Proposal and files saved | Confirmation; link to my proposals. | My proposals |
| ERROR | Save failed (network, 409 duplicate or state, 422, 429, 5xx) | Message by error code; duplicate opens the existing proposal; 422 maps to fields. | SAVING on retry; EDITING |


---

## 6. Routes


### 6.1 Conventions

- Route paths are Proposed and use the API’s product terms in kebab-case.
- Rendering: SSR with revalidation for public pages; client-driven for authenticated pages.
- Guards redirect for UX; the API enforces access. Every private route has a not-found, forbidden and error state.
- Public routes include canonical URLs and metadata. Private routes are marked noindex.
- /vacancies and /careers are reserved so nothing is renamed if employer vacancies are ever added; gig routes (/jobs) are unchanged.


### 6.2 Marketplace Web App (apps/web)

| Path | Purpose | Access | Priority |
|---|---|---|---|
| / | Landing and entry points | Public | P0 |
| /jobs, /jobs/[id] | Discover and view open jobs | Public | P0 |
| /workers, /workers/[id] | Browse and view active workers | Public | P0 |
| /register, /login, /verify-email, /forgot-password, /reset-password | Account entry | Public | P0 |
| /dashboard | Role-aware home with next actions and status banners | User | P0 |
| /onboarding | Profile creation wizard | User | P0 |
| /profile, /profile/verification | Edit profile; submit and track KYC | Owner | P0 |
| /settings/account | Email, phone, password | User | P0 |
| /my/jobs, /my/jobs/new, /my/jobs/[id] | Client job management and proposal list | Client | P0 |
| /jobs/[id]/propose | Proposal or application form (create or edit) | Worker | P0 |
| /my/proposals | Worker proposals | Worker | P0 |
| /contracts, /contracts/[id] | Contract list and workspace | Party | P0 |
| /contracts/[id]/payment-return | Return from gateway with status polling | Client | P0 |
| /wallet, /wallet/bank-accounts, /wallet/payouts | Balance, statement, accounts, withdrawals | Worker | P0 |
| /notifications, /messages, /disputes, /support, /subscription, /reviews | P1 areas | User | P1 |


### 6.3 Staff Console (apps/admin)

| Path | Purpose | Permission | Priority |
|---|---|---|---|
| /login, /login/otp | Staff two-step login | Public | P0 |
| / | Dashboard aggregates | Any staff | P0 |
| /profiles, /profiles/[id] | Profile review and moderation | profiles.review / profiles.suspend | P0 |
| /verifications, /verifications/[id] | KYC review queue | verifications.review | P0 |
| /jobs | Job moderation | jobs.moderate | P0 |
| /contracts, /payments, /payouts | Operational read models | finance.view | P0 |
| /webhooks/failed, /reconciliation | Failed events and reconciliation report | finance.view | P0 |
| /payouts/[id] (approve or cancel) | Payout control if manual approval is adopted | finance.manage | P0 (condi tional) |
| /config | Platform configuration | config.manage | P0 |
| /audit-logs | Audit trail | audit.view | P0 |
| /categories | Catalog management | catalog.manage | P0 |
| /staff | Staff accounts and roles | SUPER_ADMIN | P0 |
| /disputes, /tickets | Dispute handling and support | disputes.handle, tickets.manage | P1 |


### 6.4 Deep Links and Return Paths

- Login and registration accept a return path restricted to same-origin relative paths.
- Email verification and password-reset links open the corresponding route with a token or code field; the route removes sensitive values from the URL after reading them.
- Gateway return URLs are built from the public site URL setting and the contract id only.


---

## 7. Forms and Validation

Each form has a Zod schema mirroring backend validation. Limits come from Database Design Documentation field sizes; numeric business limits are configuration and read from the API where available (planning defaults in Blueprint §16.4). Server 422 errors map onto the same fields.

| Form | Fields and rules | Notes |
|---|---|---|
| Register | email (valid, lower-cased), password (strength rules from the backend), phone (optional; E.164) | Email OTP follows. |
| OTP | code (digits; length per backend) | Paste and autofill; attempts and lockout messages; resend with cooldown. |
| Login / staff login | email, password; staff then OTP | Single generic error for bad credentials. |
| Reset password | email; then code or token plus new password | Revokes other sessions. |
| Profile basics | display_name (required, max 120), headline (max 160), bio, state, city, address (max 255, private) | Country defaults to NG. |
| Profile attributes | Per variant (§3.4); years_of_experience integer; links valid URLs | Versioned schema. |
| Profile categories | One or more categories; exactly one primary | Worker profiles. |
| KYC submit | verification_type, identifier (write-only), documents | Required types from the API. |
| Job | category, title (max 160), description, work_mode, state and city (required if ONSITE or HYBRID), budget_type, budget (naira), max budget (RANGE; at least the minimum), completion date (future); application_mode and up to 5 screening questions (text, required) before publish, locked afterwards | Draft saves allowed; publish validates fully. |
| Proposal or application | cover_letter (required), amount (naira, greater than zero), estimated_days (integer, at least 1); on application jobs price and days are optional; available_from; an answer to every required screening question (max 2,000 characters each); up to 5 portfolio samples and 5 files of 10 MB (private) | Amount limits from the job where configured. |
| Accept without price | agreed amount (naira, greater than zero, within the job’s limits) | Shown only when the proposal has no amount; sent with the accept request (OI-15 default). |
| Deliverable | message (required), files (private) | Disabled until contract ACTIVE. |
| Revision request | revision_note (required) | Shows remaining revisions. |
| Cancel contract | cancellation_reason (max 500) | States the financial consequence (OI-03 default). |
| Bank account | bank (from list), account number (digits; length per bank), then confirm resolved account name | Write-only number. |
| Payout | amount (naira, greater than zero, not above balance), bank account | Idempotency key; shows fee and net amount from API. |
| Staff actions | reason (max 500) on reject, suspend, remove; payload per action | Reason required where the API requires it. |
| Config edit | value validated by value_type | Shows previous value; audited. |


---

## 8. Implementation Notes


### 8.1 Generated Types

- packages/api-client holds generated types and the fetch wrapper. Generation runs in CI and locally on demand; a stale commit fails the build.
- Branded id types are applied in the domain wrappers; generated types remain plain strings.
- Zod schemas for forms are hand-written and checked against generated request types with compile-time assertions.


### 8.2 Money Utility

- formatMoney({ amount_kobo, currency }) returns a display string using Intl with the naira symbol and two decimals. Example: 1250000 kobo is shown as ₦12,500.00.
- parseNaira(input) accepts digits, an optional thousands separator and up to two decimals, and returns integer kobo or a typed error. Examples: “12,500.50” gives 1250050; “12500.505” is rejected; “-5”, empty and non-numeric input are rejected.
- Conversion uses string handling or integer arithmetic, never floating-point multiplication. Values outside the safe-integer range are rejected.
- Unsupported currencies fall back to the currency code with the amount; the MVP uses NGN only.

```
parseNaira("12,500.50")  -> { ok: true,  kobo: 1250050 }
parseNaira("12500.505")  -> { ok: false, error: "TOO_MANY_DECIMALS" }
parseNaira("-5")         -> { ok: false, error: "NOT_A_POSITIVE_AMOUNT" }
formatMoney({ amount_kobo: 1250000, currency: "NGN" }) -> "₦12,500.00"
```


### 8.3 Dates and Time

- Timestamps arrive in UTC and are parsed once at the API edge. A single formatter shows Africa/Lagos time.
- Deadlines show absolute time and a relative phrase; countdowns refresh without refetching.
- Date-only fields (desired completion date) are treated as calendar dates, not instants.


### 8.4 Unknown Enum Values

- Every status map has a default entry: neutral tone, the raw value as label, no actions.
- The default entry reports the unknown value once per session to the error tracker.
- Appendix A lists the values known at this version; the list is checked in CI against the generated enum types and any difference fails the build.


### 8.5 Error Code Catalogue (client mapping)

| Code | HTTP | Typical surface | Interface response |
|---|---|---|---|
| UNAUTHENTICATED | 401 | Any | Sign out; login with return path. |
| FORBIDDEN | 403 | Any | Permission message; hide action. |
| PROFILE_NOT_ACTIVE | 403 | Publish, propose, fund | Explain profile status; link to fix. |
| NOT_FOUND | 404 | Detail pages | Not-found page. |
| INVALID_STATE_TRANSITION | 409 | Lifecycle actions | Refetch; explain; show valid actions. |
| DUPLICATE_PROPOSAL | 409 | Proposal submit | Open the existing proposal. |
| CONTRACT_NOT_FUNDED | 409 (indicative) | Deliverable submit | Show funding state. |
| VALIDATION_FAILED | 422 | Forms | Map field errors; focus first. |
| TOO_MANY_REQUESTS | 429 | Auth, OTP, uploads | Cooldown message. |
| SERVER_ERROR, PROVIDER_UNAVAILABLE | 5xx | Any | Retry message with request reference. |

The full code list comes from the OpenAPI document and Backend Blueprint §9.7; codes not listed use the HTTP-level response.


### 8.6 Browser Storage Rules

| Data | Allowed storage |
|---|---|
| Session token | Not in script-readable storage. Server-held cookie per Frontend Blueprint §10.3 (Proposed). |
| Job composer draft | Local draft MAY be kept in local storage (non-sensitive), cleared on publish or logout. |
| UI preferences (theme, table density) | Local storage permitted. |
| Filters and search | URL, not storage. |
| Identity numbers, account numbers, OTPs, signed URLs, authorization URLs | Never stored; memory only. |
| Query cache | In memory; not persisted in the MVP. |


### 8.7 Feature Flags

- P1 areas are behind flags driven by configuration so navigation entries appear only when the backend slice is live.
- Policy-dependent behaviour (client review, payout approval, profile switcher) is read from the API or flags, not hard-coded, until the open items are decided.


### 8.8 Accessibility of Status and Money

- Status badges include text and an icon; tone alone is never used.
- Money values are announced with currency in screen readers (for example “12,500 naira”).
- Deadlines are announced with absolute time.


---

## 9. Changelog

| Version | Date | Summary |
|---|---|---|
| 1.0 (Draft) | October 2026 | Initial release. Client domain types by module, exposure classes, query keys and invalidation, UI state machines, route maps for web and console, form schemas, implementation notes and enumerations. |
| 1.1 (Draft) | November 2026 | Aligned with Database Design v1.1 and Backend Blueprint v1.1: job applications as proposals (application_mode, screening_questions, available_from, screening_answers, portfolio_media_ids, APPLICATION_ATTACHMENT), application submission flow (§5.12), several profiles per user, planning defaults for every open item (§10) and a new Appendix C with API coverage and requests to the backend. |


---

## 10. Open Items Affecting the Frontend Model

Each item has a planning default so work can proceed. The default is built behind configuration or the API where it is a business value; changing it does not change the data model unless noted.

| # | Open item | Planning default (model impact is read from the API) |
|---|---|---|
| FOI-01 | Token handling and session lifetime (Backend OI-09). | Server-held session cookie. Each Next.js app keeps the Sanctum bearer token on the server and sets an opaque HttpOnly, Secure, SameSite=Lax cookie; the browser never sees the token. Marketplace session: 7 days idle, 30 days absolute. Console session: 30 minutes idle, 8 hours absolute, mandatory OTP. No client-side refresh in the MVP: a 401 clears the session and returns to login with the destination restored. |
| FOI-02 | Node and framework versions, hosting, CI provider, error tracker. | Node 24 LTS, the current stable Next.js major with React 19, TypeScript strict, pnpm and Turborepo. Two separate hosting projects on separate domains. GitHub Actions for CI. Sentry for errors and web vitals, with a scrubbing filter. Versions are pinned in .nvmrc and package.json at kickoff. |
| FOI-03 | Exact response shapes (funding, /me, uploads, payouts, own-resource reads). | The generated OpenAPI document is authoritative. Until it covers a shape, the frontend builds against the shapes in the Data and State Design and mocks them. Endpoints the frontend needs that Backend Blueprint §9.9 does not list are raised as requests R1 to R14 in Data and State Design Appendix C. |
| FOI-04 | Fee and total preview before contract creation. | No preview before the contract exists. Fees are calculated once when the contract is created (BR-25) and shown from the contract. The accept dialog says that fees are added when the contract is created. |
| FOI-05 | Design deliverables and brand tokens. | A neutral placeholder token set (Tailwind preset) is used until brand tokens arrive. Tokens are due by the end of Slice 0; screens are delivered one slice ahead in Figma. Components follow the tokens, so brand changes need no screen rework. |
| FOI-06 | Whether one user may hold both profile types (Backend OI-05). | Yes. One user may hold a client and a worker profile on one login. The profile switcher appears whenever the user has more than one profile; suspension stays per profile (BR-04). |
| FOI-07 | Numeric performance budgets and test coverage thresholds. | Public pages on a mid-range phone over 4G: LCP at most 2.5 s, INP at most 200 ms, CLS at most 0.1. First-load JavaScript at most 170 KB gzipped on public pages and 250 KB on authenticated pages. Coverage: 100 percent of branches in the money utility, state machines and availableActions functions; 80 percent of lines in shared packages; 70 percent in features. |
| FOI-08 | Analytics and session-replay tooling, and what legal permits (Backend OI-11). | Cookieless, page-level analytics with no personal data. No session replay in the MVP. Restricted and Internal data is never sent to analytics or the error tracker. Counsel confirms before public launch. |
| FOI-09 | Languages beyond English at launch. | English only at launch. All copy is externalised so Nigerian Pidgin, Yoruba, Hausa and Igbo can follow without code changes. |
| OI-01 | Fee model values, rounding, payout fees. | Planning values for staging only: worker service fee 10 percent, client fee 0 percent, half-up rounding to the kobo, no payout fee. All values are configuration; the client never calculates them. |
| OI-02 | Review window, revision limit, auto-release. | Review window 7 days; 2 revisions; funds auto-release when the window ends without a decision (BR-22). |
| OI-03 | Refund policy, client fee refundability. | Full refund of the escrowed amount when a contract is cancelled before any deliverable is submitted. After the contract is ACTIVE and work has been delivered, only a dispute outcome (P1) refunds. The client fee is not refunded once the contract is ACTIVE. Counsel confirms the wording. |
| OI-04 | KYC provider and required identifiers; client profile review. | Workers submit BVN or NIN plus a government ID document. Clients need no KYC and no staff review: a client profile is ACTIVE once the email is verified. A fake provider with a manual staff review path is used until a provider is chosen. |
| OI-05 | One user holding both a client and a worker profile. | Allowed. See FOI-06. |
| OI-06 | Payout processing: automatic or staff-approved. | Automatic below a configurable threshold. Staff approval above NGN 500,000 and for the first payout to a new bank account. |
| OI-07, OI-08, OI-12 | SMS, email and storage providers; hosting and CI; PHP and Laravel versions. | No frontend dependency: the frontend talks only to the API. Frontend hosting and CI are decided in FOI-02. |
| OI-09 | Cookie-based SPA auth versus bearer tokens. | Bearer tokens on the API (backend default); the web apps hold them server-side behind a session cookie (FOI-01). No shared parent domain is needed. |
| OI-10 | Pre-publication moderation of jobs. | Off at launch. Jobs publish immediately and staff remove after publication or after a report. It is switchable by configuration; the interface shows any extra status the API returns using a neutral default. |
| OI-11 | Legal review: terms, privacy, data protection, escrow model. | Counsel review before public launch. The interface uses factual wording and makes no legal claims about escrow. |
| OI-13 | Numeric non-functional targets and rate limits. | Frontend budgets in FOI-07. The interface handles 429 with a cooldown message and never retries automatically. |
| OI-14 | Confirm the P0, P1 and Later split. | Confirmed as documented, with job application submission in P0 Slice E (Backend v1.1). |
| OI-15 | Pricing flow for job applications without a price. | The client enters the agreed price in the accept dialog. It is sent with the accept request (agreed_amount_kobo, required when the proposal has no amount, within the job’s limits) and becomes the contract amount; the proposal is unchanged. The worker sees the amount on the PENDING_FUNDING contract and may cancel it there. This needs backend support (request R7). |
| OI-16 | Screening-question and attachment limits; SHORTLISTED status. | Up to 5 screening questions (text, required flag); each answer up to 2,000 characters. Up to 5 uploaded files, each up to 10 MB (PDF, DOC, DOCX, PNG, JPG, WebP), and up to 5 portfolio samples. No SHORTLISTED status in the MVP. Status maps have a default entry, so adding it later needs no screen change. |


---

## Appendix A: Enumerated Values

Allowed values for every string-backed enum the client uses. They MUST match the backend list (Database Design Appendix A). A CI check compares them to the generated types.

| Enum | Values |
|---|---|
| users.account_type | USER, STAFF |
| users.status | ACTIVE, SUSPENDED, DELETED |
| profiles.profile_type / worker_type | CLIENT, WORKER / CREATOR, ARTISAN |
| profiles.status | INCOMPLETE, PENDING_REVIEW, ACTIVE, REJECTED, SUSPENDED, DELETED |
| kyc_verifications.verification_type | NIN, BVN, CAC, ID_DOCUMENT |
| kyc_verifications.method / status | PROVIDER, MANUAL / PENDING, IN_REVIEW, VERIFIED, REJECTED, EXPIRED |
| media.collection / visibility | AVATAR, COVER, PORTFOLIO, KYC_DOCUMENT, JOB_ATTACHMENT, APPLICATION_ATTACHMENT, DELIVERABLE, DISPUTE_EVIDENCE, MESSAGE_ATTACHMENT / PUBLIC, PRIVATE |
| categories.category_type | DIGITAL, PHYSICAL |
| job_posts.post_type / work_mode / budget_type | JOB, RFQ / REMOTE, ONSITE, HYBRID / FIXED, RANGE |
| job_posts.status | DRAFT, OPEN, IN_PROGRESS, CLOSED, CANCELLED, EXPIRED, REMOVED |
| job_posts.application_mode | PRICED_BID, APPLICATION |
| proposals.status | SUBMITTED, ACCEPTED, REJECTED, WITHDRAWN, EXPIRED |
| contracts.status | PENDING_FUNDING, ACTIVE, DELIVERED, COMPLETED, CANCELLED, DISPUTED |
| deliverables.status | SUBMITTED, ACCEPTED, REVISION_REQUESTED |
| payments.purpose / status | CONTRACT_FUNDING, SUBSCRIPTION, ADD_ON / INITIATED, PENDING, SUCCEEDED, FAILED, ABANDONED |
| escrow_holds.status | PENDING, HELD, FROZEN, SETTLED |
| wallets.wallet_type / status | WORKER, PLATFORM_REVENUE / ACTIVE, FROZEN |
| ledger_entries.entry_type / direction | ESCROW_RELEASE, PLATFORM_FEE, PAYOUT, PAYOUT_REVERSAL, ADJUSTMENT, SUBSCRIPTION_REVENUE / CREDIT, DEBIT |
| payouts.status | REQUESTED, PROCESSING, PAID, FAILED, REVERSED, CANCELLED |
| audit_logs.actor_type | USER, STAFF, SYSTEM |
| moderation_events.action | WARN, SUSPEND, REINSTATE, REMOVE, HIDE |
| reviews.status (P1) | VISIBLE, HIDDEN |
| disputes.status / resolution (P1) | OPEN, UNDER_REVIEW, RESOLVED, CLOSED / RELEASE_TO_WORKER, REFUND_TO_CLIENT, SPLIT |
| support_tickets.priority / status (P1) | LOW, NORMAL, HIGH, URGENT / OPEN, IN_PROGRESS, WAITING_ON_USER, RESOLVED, CLOSED |
| subscriptions.status (P1) | ACTIVE, PAST_DUE, CANCELLED, EXPIRED |


---

## Appendix B: Data Sensitivity and Browser Handling

| Class | Examples | Browser handling |
|---|---|---|
| Public | Display name, headline, category, public attributes, published job content, ratings | Render and cache freely. Server-rendered pages may be cached at the edge. |
| Internal | Contract amounts and status, proposals (to parties), payment status, application answers, availability and files (to the parties) | Authenticated parties and authorised staff only. No shared caching. |
| Restricted | Email, phone, address, KYC records and documents, bank account details, wallet and ledger data, audit logs | Role-gated; masked by default; not stored in browser storage; excluded from logs, error reports and analytics. |
| Secret | Password, OTP codes, tokens, keys, webhook secrets | Never rendered; never stored; token held server-side; OTP fields cleared after use. |


---

## Appendix C: API Coverage and Requests to Backend

This appendix keeps the frontend and the backend in step. C.1 maps every endpoint in Backend Blueprint v1.1 §9.9 to its frontend use. C.2 lists what the frontend needs that §9.9 does not yet describe; these are requests to the backend team, referenced as FOI-03 and resolved when the OpenAPI document covers them.


### C.1 Endpoint Coverage (Backend Blueprint §9.9)

| Endpoint | Frontend use | Key or form |
|---|---|---|
| POST /auth/register; /auth/verify-email | Register and OTP forms | auth |
| POST /auth/login; /auth/logout | Login; logout clears all private keys | [“session”] |
| POST /auth/forgot-password; /auth/reset-password | Reset password forms | auth |
| POST /admin/auth/login; /admin/auth/verify-otp | Staff two-step login | [“session”] |
| GET /me | Session bootstrap, profile switcher, abilities | [“session”] |
| POST /profiles; PATCH /profiles/{id}; POST /profiles/{id}/submit | Profile wizard, edit, submit | profiles own |
| GET /workers; GET /workers/{id} | Public worker browse and detail | [“workers”, …] |
| POST /profiles/{id}/verifications | KYC submit (write-only identifiers) | [“verifications”, profileId] |
| POST /media | Uploader (profile, KYC, job, deliverable) | no cache; memory only for private files |
| GET /categories | Category picker and filters | [“categories”, “tree”] |
| POST /jobs; PATCH /jobs/{id} | Job composer, including application mode and screening questions | [“jobs”, …] |
| POST /jobs/{id}/publish; /close; /cancel | Job lifecycle actions | jobs mine, jobs detail |
| GET /jobs; GET /jobs/{id} | Discovery and detail (public and owner variants) | [“jobs”, “list”], [“jobs”, “detail”] |
| POST /jobs/{id}/proposals | Proposal or application form | proposals mine, proposals forJob |
| PATCH /proposals/{id} | Edit while SUBMITTED | proposals mine, proposals forJob |
| POST /proposals/{id}/attachments | Application files (private) | proposals mine |
| GET /jobs/{id}/proposals | Client review list with answers and files | [“proposals”, “forJob”, jobId] |
| POST /proposals/{id}/accept; /reject; /withdraw | Decide or withdraw | proposals, jobs, contracts list |
| GET /contracts; GET /contracts/{id} | Contract list and workspace | [“contracts”, …] |
| POST /contracts/{id}/fund | Funding dialog (Idempotency-Key) | contracts detail; polling §5.7 |
| POST /contracts/{id}/deliverables | Submit work | contracts detail |
| POST /contracts/{id}/approve; /request-revision; /cancel | Review and cancel dialogs | contracts detail, wallet |
| GET /wallet; GET /wallet/transactions | Balance and statement | [“wallet”], wallet transactions |
| GET/POST /bank-accounts; DELETE /bank-accounts/{id} | Bank accounts (account number write-only) | [“bank-accounts”] |
| POST /payouts; GET /payouts | Payout request (Idempotency-Key) and history | payouts list, wallet |
| POST /webhooks/{provider} | Not used by the frontend | none |
| GET /admin/profiles; POST /admin/profiles/{id}/approve, reject, suspend, reinstate | Profile review queue and actions | [“admin”, “profiles”, …] |
| GET /admin/verifications; POST …/approve, reject | KYC review queue | [“admin”, “verifications”, …] |
| GET /admin/jobs; POST /admin/jobs/{id}/remove | Job moderation with a reason | [“admin”, “jobs”, …] |
| GET /admin/contracts; /admin/payments; /admin/payouts | Operational read models | [“admin”, …] |
| POST /admin/payouts/{id}/approve; /cancel | Payout control | admin payouts |
| GET/PATCH /admin/config | Platform configuration with previous values | [“admin”, “config”] |
| GET /admin/audit-logs | Audit viewer | [“admin”, “audit”] |
| GET/POST/PATCH /admin/categories | Category management | [“admin”, “categories”] |


### C.2 Requests to the Backend Team

| # | Request | Needed for |
|---|---|---|
| R1 | Own-jobs filter on GET /jobs (for example mine=true) returning the owner projection. Accepted: added to Backend Blueprint §9.9. | My jobs list, Slice D. |
| R2 | Own-proposals list (for example GET /proposals with mine=true). Accepted: added to Backend Blueprint §9.9. | My proposals, Slice E. |
| R3 | Own profile read: owner projection with address, status_reason and suspended_until (GET /profiles/{id} or inside /me). Accepted: added to Backend Blueprint §9.9. | Profile edit and status banners, Slice B. |
| R4 | /me returns abilities, staff permissions and profile summaries with status. Accepted: confirm in the OpenAPI document. | Guards and console navigation, Slice A. |
| R5 | Own verification list: GET /profiles/{id}/verifications with status and last four characters only. Accepted: added to Backend Blueprint §9.9. | Verification centre, Slice C. |
| R6 | Bank list and account-name resolution before save (GET /banks; POST /bank-accounts/resolve). Accepted: backend task GH-077. | Bank account form, Slice G. |
| R7 | POST /proposals/{id}/accept accepts agreed_amount_kobo, required when the proposal has no amount and validated against the job’s limits; returns the contract (OI-15). Accepted: backend task GH-075. | Accept dialog, Slices E and H. |
| R8 | Funding response shape: payment id, authorization URL and the allow-listed gateway hosts. Accepted: added to Backend Blueprint §9.9. | Funding dialog, Slice F. |
| R9 | Signed URL endpoint for private media (GET /media/{id}/signed-url), and attachments returned on the proposal resource. Accepted: backend task GH-078. | Application files, KYC documents, deliverables. |
| R10 | Public configuration: upload limits, screening-question and attachment limits, review window and revision limit. Accepted: backend task GH-076. | Forms and copy; avoids hard-coded limits. |
| R11 | Console endpoints missing from §9.9: dashboard aggregates, failed webhooks, reconciliation report, staff accounts and roles. Accepted: added to Backend Blueprint §9.9. | Console Slice J. |
| R12 | Phone verification: POST /auth/verify-phone and resend endpoints. Accepted: added to Backend Blueprint §9.9. | Account settings, Slice A. |
| R13 | Profile categories on POST and PATCH /profiles (list with one primary). Accepted: added to Backend Blueprint §9.9. | Profile wizard, Slice B. |
| R14 | Error codes for application cases (for example SCREENING_ANSWER_REQUIRED, QUESTIONS_LOCKED, ATTACHMENT_LIMIT_EXCEEDED, AGREED_AMOUNT_REQUIRED) in the contract. Accepted: added to Backend Blueprint §9.8. | Form messaging, Slice E. |


---

*END OF GIGSHIVE FRONTEND DATA AND STATE DESIGN DOCUMENTATION v1.1 (DRAFT)*

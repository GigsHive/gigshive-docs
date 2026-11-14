**GIGSHIVE**

**Database Design Documentation**

*Authoritative schema reference for the GigsHive MySQL database*

**Version 1.1 (Draft) · Backend Engineering Team**

*Initial draft. Proposes the MySQL schema for the GigsHive MVP and planned extensions, for use with Laravel Eloquent. The entity design is a proposal and is pending review by the team before it is treated as final. Version 1.1 extends proposals to cover job application submission by creator (worker) profiles.*

| **Document control**  |                                                                          |
|-----------------------|--------------------------------------------------------------------------|
| Document              | GigsHive Database Design Documentation                                   |
| Version               | 1.1 (Draft)                                                              |
| Status                | Draft: schema proposed, pending team review                              |
| Date                  | November 2026                                                            |
| Owner                 | Backend Engineering Team (schema owner role)                             |
| Database              | MySQL 8.0+ (InnoDB, utf8mb4)                                             |
| Related documents     | Backend Engineering Blueprint v1.1; MVP Scope & Implementation Plan v1.1 |
| Implementation status | Design only. No database exists yet.                                     |

**What changed in v1.1 (job application submission)**

- Proposals now double as job applications: a job has an application_mode (PRICED_BID or APPLICATION); price and delivery days become optional for APPLICATION jobs (§3.11, §3.12).

- New proposals fields: available_from, screening_answers, portfolio_media_ids; new job_posts field: screening_questions.

- Application files reuse the polymorphic media table (owner_type = proposal, collection APPLICATION_ATTACHMENT); no new tables (§3.9, new §2.24).

- New open items OI-15 and OI-16; Appendix A and relationships updated. All additions are proposals pending team review.

# Contents

1\. Purpose

2\. Key Design Decisions

## 2.24 Job Applications Extend Proposals

A creator applying to a job is modelled as a proposal. The job’s application_mode decides what the proposal must contain: PRICED_BID requires amount_kobo and estimated_days (unchanged v1.0 behaviour); APPLICATION makes them optional. Applications can carry a cover letter, answers to client-defined screening questions, an availability date, portfolio samples (references to the worker’s own PORTFOLIO media) and uploaded files. Files reuse the media table, so there is no applications table and no change to contracts: accepting an application still creates one contract, with the price agreed or entered at acceptance time (see OI-15).

3\. Entities

4\. Relationships

5\. Implementation Notes

6\. Changelog

7\. Open Items Affecting the Schema

Appendix A: Enumerated Values

Appendix B: Data Sensitivity Classification

# 1. Purpose

This document defines every entity in the GigsHive database: its table, fields, constraints and relationships, and the reasoning behind the key design decisions. It is the primary source of truth for data modelling. Schema work and migrations MUST trace back to this document, not to the Backend Engineering Blueprint or to any UI artifact directly.

> **Status:** No GigsHive database exists yet. This document is a forward-looking design for **MySQL 8.0+** accessed through **Laravel Eloquent**. Items not yet decided are marked **TBD** and collected in §7.

## 1.1 How to Read This Document

- **§2 Key Design Decisions** explains *why* the schema looks the way it does.

- **§3 Entities** lists each table with fields and constraints, grouped by module and priority (P0 = MVP core, P1 = MVP extended, Later = reserved).

- **§4 Relationships** summarises foreign keys and delete behaviour.

- **§5 Implementation Notes** covers indexing, encryption, retention and migration order.

- **§6 Changelog** and **§7 Open Items** track change and undecided points.

- **Appendix A** lists every enumerated value; **Appendix B** classifies data sensitivity.

## 1.2 Field Type Legend

| **Doc type**       | **MySQL / Laravel**                          | **Notes**                                                          |
|--------------------|----------------------------------------------|--------------------------------------------------------------------|
| ULID               | CHAR(26) / ulid()                            | Primary and foreign keys. Generated in the application.            |
| String(n)          | VARCHAR(n)                                   | Statuses and types are strings cast to PHP enums, not MySQL ENUMs. |
| Text               | TEXT                                         |                                                                    |
| Integer / SmallInt | INT / SMALLINT (unsigned where non-negative) |                                                                    |
| Kobo               | BIGINT UNSIGNED                              | Money in 1/100 Naira. Columns end in \_kobo.                       |
| Boolean            | TINYINT(1)                                   |                                                                    |
| DateTime           | TIMESTAMP/DATETIME (UTC)                     | Stored in UTC; columns end in \_at.                                |
| JSON               | JSON                                         | Validated by the application; not constrained by MySQL.            |
| Enum (string)      | VARCHAR(32)                                  | Allowed values listed in the Notes column and in Appendix A.       |

Unless stated otherwise, every table has created_at and updated_at. Fields marked *Nullable* allow NULL; all others are NOT NULL.

# 2. Key Design Decisions

## 2.1 User vs. Profile

users handles authentication only. profiles holds marketplace identity, status and reputation. One user can own more than one profile (for example a client profile and a worker profile). Suspension lives on the profile, not the user, so one problematic profile can be suspended without locking the person out of the platform.

## 2.2 Profile Types

profile_type is CLIENT or WORKER. A worker additionally has worker_type: CREATOR (digital) or ARTISAN (physical). Both are strings, not database enums, so a new type needs no ALTER TABLE.

## 2.3 Profile.attributes (JSON)

Instead of one table per profile type, profiles has a single attributes JSON column validated per type and version by the application. A companion attributes_version column records which shape a row was saved with, so old rows remain readable after the shape evolves.

> **Trade-off:** MySQL cannot enforce required keys inside JSON. This is accepted: validation lives in the application, and anything that must be filtered, joined or constrained (category, location, status) is a real column, not JSON.

## 2.4 Worker Activation Requires Staff Approval

A new profile is not usable or visible in the marketplace until it is approved. Lifecycle:

- INCOMPLETE → PENDING_REVIEW (owner submits)

- PENDING_REVIEW → ACTIVE (staff approves) or REJECTED

- REJECTED → PENDING_REVIEW (owner resubmits)

- ACTIVE ↔ SUSPENDED

- Any → DELETED (soft delete, terminal)

Whether client profiles also require review, or activate on email/phone verification, is **TBD** (OI-04). The status vocabulary supports both.

## 2.5 Restricted Identity Data Is Separate From Marketplace Data

profiles.attributes is marketplace-facing and may appear in public API responses. Identity numbers, documents and review outcomes live in kyc_verifications and private media. This separation is enforced by construction: public API Resources are built from profiles only and have no path to KYC tables.

- Raw identity numbers (NIN, BVN, etc.) are **never stored**. Only an HMAC-SHA256 hash (for duplicate detection) and the last four characters (for display) are kept.

- KYC documents are private media records served through short-lived signed URLs.

## 2.6 Verification Is a Process, Not a Profile Field

kyc_verifications records each verification attempt: type, method (provider or manual), status, outcome and reviewer. A profile may have several (for example identity and business registration). Profile activation consults verification status according to configuration (KYC_REQUIRED_FOR_WORKER), but verification never overwrites profiles.status directly.

## 2.7 Media Is a Dedicated Polymorphic Entity

All uploaded files (avatars, portfolio items, KYC documents, job attachments, deliverables, dispute evidence) are rows in media with owner_type, owner_id and a collection. This avoids URL columns scattered across tables and centralises visibility rules, access control and cleanup.

> **Trade-off:** A polymorphic owner cannot carry a database foreign key. Integrity is enforced by the owning module’s service and tests.

## 2.8 Contract Is the Single Agreement Entity

When a client accepts a proposal, a contracts row is created. It snapshots the title, agreed price, fees and rules at that moment, and carries the lifecycle PENDING_FUNDING → ACTIVE → DELIVERED → COMPLETED (plus CANCELLED and DISPUTED). There are no separate booking or order entities. Milestones, if added later, extend this model (§3.40).

## 2.9 Money Is Stored as Integer Kobo

All monetary values are BIGINT UNSIGNED in kobo with a currency code (default NGN). No floating point, no DECIMAL for stored amounts. Percentages are applied in code through a Money value object and the computed result is stored.

## 2.10 Fees Are Configuration, Snapshotted on the Contract

Fee policy is undecided (OI-01) and likely to change. Rules are therefore stored in platform_configs. When a contract is created, the computed client_fee_kobo and worker_fee_kobo are stored on it, together with fee_config_snapshot (the parameters used). Later configuration changes never alter existing contracts.

- total_charge_kobo = agreed_amount_kobo + client_fee_kobo (the amount the client pays).

- Worker credit on release = agreed_amount_kobo − worker_fee_kobo.

- Both fees may be zero.

## 2.11 Payment, Escrow, Wallet and Payout Are Separate Concepts

| **Entity**           | **Meaning**                                                                               |
|----------------------|-------------------------------------------------------------------------------------------|
| Payment              | A gateway transaction collecting money from a client.                                     |
| EscrowHold           | The platform’s recorded obligation to hold a contract’s funds until released or refunded. |
| Wallet + LedgerEntry | A worker’s earned balance (and the platform’s revenue balance), as an append-only ledger. |
| Payout               | A withdrawal from a wallet to a bank account through the gateway.                         |
| Refund               | Money returned to a client through the gateway.                                           |

> **Funds location:** Physically, money stays in the payment provider’s merchant balance until paid out. The database records who is owed what. Reconciliation against provider settlement reports is therefore mandatory (§5.8).

## 2.12 Ledger Is Append-Only; Balances Are Derived and Verified

Every balance movement is a ledger_entries row, inserted in the same transaction that updates wallets.balance_kobo, under a row lock on the wallet. Entries are never updated or deleted. A nightly check verifies invariant **I1** (wallet balance equals ledger credits minus debits) and **I2** (per escrow, released_kobo + refunded_kobo ≤ amount_kobo).

## 2.13 Payment Retries Create New Payment Rows

A failed or abandoned payment is never reused. A retry creates a new payments row with a new unique reference. A contract can therefore have many payments but at most one successful funding payment, enforced by the unique escrow_holds.contract_id.

## 2.14 Webhooks Are Stored Before They Are Processed

Every gateway callback is saved in payment_webhook_events with a unique (gateway, event_id) key before any business processing. This makes receipt idempotent, allows replay after a bug fix, and gives finance staff a trail. The payload is immutable; only the processing-status columns change.

## 2.15 Payout Reserves Funds Immediately

Requesting a payout debits the wallet in the same transaction that creates the payouts row (REQUESTED). If the transfer later fails, is reversed or is cancelled, a compensating credit is written. This prevents double-spending of a balance during the asynchronous transfer. The bank details are snapshotted onto the payout so history survives bank-account deletion.

## 2.16 Idempotency Keys Are Stored

Endpoints with financial effect require an Idempotency-Key. The key, a hash of the request, and the stored response live in idempotency_keys for a retention period so repeated requests return the original result.

## 2.17 RFQ Reuses Jobs and Proposals

A request for quote (P1) is a job_posts row with post_type = RFQ; workers answer with proposals. No new tables are needed. The column exists from day one so no migration is required later.

## 2.18 Strings Instead of MySQL ENUMs; ULIDs Instead of Auto-Increment

Statuses and types are VARCHAR columns cast to PHP backed enums. Adding a status needs a code change, not a table rebuild. Primary keys are ULIDs: non-enumerable (safe in URLs), time-sortable (good InnoDB insert locality), and generated without a database round trip.

## 2.19 Soft Deletes Only Where History Matters

deleted_at is used on users, profiles, job_posts, bank_accounts, media and messages. Financial records (payments, escrow, ledger, payouts, refunds), audit logs and webhook events are never deleted. Erasure requests for personal data are handled by anonymising the personal fields while retaining financial history (policy TBD with legal, OI-11).

## 2.20 One Dispute Active per Contract

A contract may accumulate disputes over time, but only one may be open at once, enforced in the service under a contract row lock. Opening a dispute sets escrow_holds.status = FROZEN.

## 2.21 Reviews Are Tied to Completed Contracts

A review requires a COMPLETED contract and is unique per (contract, reviewer). Average rating and count are denormalised onto profiles (updated by a queued listener) to keep listing queries cheap.

## 2.22 Platform Configuration and Audit

platform_configs holds runtime-editable business parameters; every change is audited. audit_logs is insert-only and records actor, subject, before/after values, IP and request id for every privileged or financial action.

## 2.23 Staff Are Users With a Staff Profile and Permissions

Staff authenticate through users (account_type = STAFF) and have a staff_profiles row. Authorisation uses roles and permissions tables (spatie/laravel-permission, Proposed). The role set is data, not schema.

# 3. Entities

Entities are grouped by module. Each table lists its fields, then its keys, indexes and constraints. Priorities follow the MVP Plan: **P0** = MVP core, **P1** = MVP extended, **Later** = reserved.

## Identity and Access

## 3.1 User

**Table:** users · **Priority:** P0 · Authentication only. Marketplace identity lives on Profile.

| **Field**               | **Type**      | **Notes**                                            |
|-------------------------|---------------|------------------------------------------------------|
| id                      | ULID          | PK                                                   |
| email                   | String(255)   | Login identifier. Lower-cased.                       |
| phone                   | String(20)    | Nullable. E.164 format (for example +2348012345678). |
| password                | String(255)   | Hash (bcrypt or Argon2id). Never returned or logged. |
| account_type            | Enum (string) | USER, STAFF.                                         |
| status                  | Enum (string) | ACTIVE, SUSPENDED, DELETED.                          |
| email_verified_at       | DateTime      | Nullable.                                            |
| phone_verified_at       | DateTime      | Nullable.                                            |
| last_login_at           | DateTime      | Nullable.                                            |
| created_at / updated_at | DateTime      |                                                      |
| deleted_at              | DateTime      | Nullable. Soft delete.                               |

**Keys, indexes and constraints**

- uq_users_email; uq_users_phone (multiple NULLs allowed).

- idx_users_account_type_status.

## 3.2 StaffProfile

**Table:** staff_profiles · **Priority:** P0 · Internal staff details. Roles and permissions are in §3.4.

| **Field**               | **Type**      | **Notes**                                                                         |
|-------------------------|---------------|-----------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                |
| user_id                 | ULID          | FK → users. Unique.                                                               |
| first_name              | String(80)    |                                                                                   |
| last_name               | String(80)    |                                                                                   |
| phone                   | String(20)    | Nullable.                                                                         |
| employment_status       | Enum (string) | ACTIVE, ON_LEAVE, TERMINATED. A terminated staff user is also suspended on users. |
| created_at / updated_at | DateTime      |                                                                                   |

**Keys, indexes and constraints**

- uq_staff_profiles_user_id.

- Created only by a Super Admin; never through public registration.

## 3.3 OtpCode

**Table:** otp_codes · **Priority:** P0 · One-time codes for email/phone verification, password reset and staff login.

| **Field**   | **Type**      | **Notes**                                                                   |
|-------------|---------------|-----------------------------------------------------------------------------|
| id          | ULID          | PK                                                                          |
| user_id     | ULID          | FK → users                                                                  |
| channel     | Enum (string) | EMAIL, SMS.                                                                 |
| purpose     | Enum (string) | EMAIL_VERIFICATION, PHONE_VERIFICATION, PASSWORD_RESET, STAFF_LOGIN.        |
| code_hash   | String(255)   | Hash of the code. The code itself is never stored.                          |
| attempts    | SmallInt      | Failed verification attempts. Default 0. Lockout at the configured maximum. |
| expires_at  | DateTime      |                                                                             |
| consumed_at | DateTime      | Nullable. Single use.                                                       |
| created_at  | DateTime      |                                                                             |

**Keys, indexes and constraints**

- idx_otp_codes_user_id_purpose_consumed_at; idx_otp_codes_expires_at (purge job).

## 3.4 Roles and Permissions

**Tables:** roles, permissions, model_has_roles, model_has_permissions, role_has_permissions · **Priority:** P0

Standard tables of spatie/laravel-permission (Proposed, PD-02). The package migration is published and adjusted so that model_id is CHAR(26) (ULID). Roles and permissions are seeded data:

| **Role (Proposed)**  | **Typical permissions**                                              |
|----------------------|----------------------------------------------------------------------|
| SUPER_ADMIN          | All, including staff management and configuration.                   |
| VERIFICATION_OFFICER | profiles.review, verifications.review.                               |
| MODERATOR            | jobs.moderate, reviews.moderate, profiles.suspend.                   |
| SUPPORT              | tickets.manage, disputes.handle, read-only operational views.        |
| FINANCE              | finance.view, finance.manage (refunds, payout approval), audit.view. |

## 3.5 PersonalAccessToken

**Table:** personal_access_tokens · **Priority:** P0 · API tokens (Laravel Sanctum, Proposed). Standard package table, adjusted for ULID morphs.

| **Field**                     | **Type**      | **Notes**                                                   |
|-------------------------------|---------------|-------------------------------------------------------------|
| id                            | BigInt        | Package default PK.                                         |
| tokenable_type / tokenable_id | String / ULID | Owner (a User). Created with ulidMorphs.                    |
| name                          | String(100)   | Device or client name.                                      |
| token                         | String(64)    | SHA-256 hash of the token. Unique.                          |
| abilities                     | Text          | Nullable. JSON list, for example \["client"\], \["staff"\]. |
| last_used_at                  | DateTime      | Nullable.                                                   |
| expires_at                    | DateTime      | Nullable. Expiry policy TBD (OI-09).                        |
| created_at / updated_at       | DateTime      |                                                             |

**Keys, indexes and constraints**

- uq_personal_access_tokens_token; idx_personal_access_tokens_tokenable.

## Profiles, Verification and Media

## 3.6 Profile

**Table:** profiles · **Priority:** P0 · Marketplace identity. Belongs to a User.

| **Field**               | **Type**      | **Notes**                                                                                |
|-------------------------|---------------|------------------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                       |
| user_id                 | ULID          | FK → users                                                                               |
| profile_type            | Enum (string) | CLIENT, WORKER.                                                                          |
| worker_type             | Enum (string) | Nullable. CREATOR, ARTISAN. Required when profile_type = WORKER; must be NULL otherwise. |
| display_name            | String(120)   | Public name.                                                                             |
| headline                | String(160)   | Nullable. Short tagline.                                                                 |
| bio                     | Text          | Nullable.                                                                                |
| country                 | String(2)     | ISO 3166-1 alpha-2. Default NG.                                                          |
| state                   | String(80)    | Nullable.                                                                                |
| city                    | String(80)    | Nullable.                                                                                |
| address                 | String(255)   | Nullable. **Private**: omitted from public Resources.                                    |
| attributes              | JSON          | Type-specific marketplace fields (§3.6.1). Validated by the application.                 |
| attributes_version      | SmallInt      | Shape version of attributes. Default 1.                                                  |
| status                  | Enum (string) | INCOMPLETE, PENDING_REVIEW, ACTIVE, REJECTED, SUSPENDED, DELETED.                        |
| status_reason           | String(500)   | Nullable. Rejection or suspension reason shown to the owner.                             |
| suspended_until         | DateTime      | Nullable. Set for temporary suspensions.                                                 |
| submitted_at            | DateTime      | Nullable.                                                                                |
| activated_at            | DateTime      | Nullable.                                                                                |
| rating_average          | Decimal(3,2)  | Nullable. **P1.** Denormalised from reviews.                                             |
| rating_count            | Integer       | Default 0. **P1.** Denormalised.                                                         |
| created_at / updated_at | DateTime      |                                                                                          |
| deleted_at              | DateTime      | Nullable. Soft delete.                                                                   |

**Keys, indexes and constraints**

- uq_profiles_user_id_profile_type.

- idx_profiles_profile_type_status; idx_profiles_state_city.

- Check: worker_type IS NOT NULL when profile_type = 'WORKER'.

### 3.6.1 Attributes shapes (by type)

Not tables. JSON shapes inside profiles.attributes, validated per profile type and attributes_version. These shapes are **Proposed** and are finalised with the product owner.

- **CLIENT:** client_kind (INDIVIDUAL \| COMPANY), company_name (nullable), industry (nullable), website (nullable).

- **WORKER / CREATOR:** years_of_experience (integer), languages (array of strings), portfolio_links (array of URLs), availability (AVAILABLE \| LIMITED \| UNAVAILABLE).

- **WORKER / ARTISAN:** years_of_experience (integer), service_areas (array of state/city pairs), certifications (array of strings), availability.

> **Rule:** Identity numbers, ID documents and bank details are **never** placed in attributes. See §2.5 and §3.8.

## 3.7 ProfileCategory

**Table:** profile_categories · **Priority:** P0 · Pivot: the categories a worker profile serves.

| **Field**   | **Type** | **Notes**                                           |
|-------------|----------|-----------------------------------------------------|
| profile_id  | ULID     | FK → profiles. Part of PK.                          |
| category_id | ULID     | FK → categories. Part of PK.                        |
| is_primary  | Boolean  | At most one primary per profile (service-enforced). |
| created_at  | DateTime |                                                     |

**Keys, indexes and constraints**

- Composite PK (profile_id, category_id); idx_profile_categories_category_id.

## 3.8 KycVerification

**Table:** kyc_verifications · **Priority:** P0 · One verification attempt for a profile. Restricted data: never exposed in marketplace responses.

| **Field**               | **Type**      | **Notes**                                                                                           |
|-------------------------|---------------|-----------------------------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                                  |
| profile_id              | ULID          | FK → profiles                                                                                       |
| verification_type       | Enum (string) | NIN, BVN, CAC, ID_DOCUMENT. Required types per profile type are configuration (OI-04).              |
| method                  | Enum (string) | PROVIDER, MANUAL.                                                                                   |
| status                  | Enum (string) | PENDING, IN_REVIEW, VERIFIED, REJECTED, EXPIRED.                                                    |
| identifier_hash         | String(64)    | Nullable. HMAC-SHA256 of the identifier with a server secret. For duplicate detection only.         |
| identifier_last4        | String(4)     | Nullable. For display.                                                                              |
| provider                | String(50)    | Nullable. Adapter name.                                                                             |
| provider_reference      | String(100)   | Nullable.                                                                                           |
| provider_result         | Enum (string) | Nullable. MATCHED, MISMATCH, UNAVAILABLE.                                                           |
| submitted_data          | JSON          | Nullable. Encrypted cast. Non-identifier fields used for matching (for example names as submitted). |
| rejection_reason        | String(500)   | Nullable.                                                                                           |
| reviewed_by_user_id     | ULID          | FK → users. Nullable. Staff reviewer.                                                               |
| submitted_at            | DateTime      |                                                                                                     |
| reviewed_at             | DateTime      | Nullable.                                                                                           |
| verified_at             | DateTime      | Nullable.                                                                                           |
| expires_at              | DateTime      | Nullable.                                                                                           |
| created_at / updated_at | DateTime      |                                                                                                     |

**Keys, indexes and constraints**

- idx_kyc_verifications_profile_id_status; idx_kyc_verifications_type_identifier_hash.

- MySQL has no partial unique index. Uniqueness of a VERIFIED identifier is enforced in the service under lock and tested.

- Supporting documents are media rows with collection = KYC_DOCUMENT and visibility = PRIVATE.

## 3.9 Media

**Table:** media · **Priority:** P0 · Metadata for every uploaded file. Bytes live in object storage.

| **Field**           | **Type**      | **Notes**                                                                                                                          |
|---------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------|
| id                  | ULID          | PK                                                                                                                                 |
| owner_type          | String(60)    | Morph alias, for example profile, job_post, proposal, deliverable, dispute.                                                        |
| owner_id            | ULID          | AVATAR, COVER, PORTFOLIO, KYC_DOCUMENT, JOB_ATTACHMENT, APPLICATION_ATTACHMENT, DELIVERABLE, DISPUTE_EVIDENCE, MESSAGE_ATTACHMENT. |
| collection          | Enum (string) | AVATAR, COVER, PORTFOLIO, KYC_DOCUMENT, JOB_ATTACHMENT, DELIVERABLE, DISPUTE_EVIDENCE, MESSAGE_ATTACHMENT.                         |
| disk                | String(30)    | Filesystem disk name.                                                                                                              |
| path                | String(500)   | Generated object key. Never the user-supplied name.                                                                                |
| original_name       | String(255)   | For display only.                                                                                                                  |
| mime_type           | String(100)   | Detected from content.                                                                                                             |
| size_bytes          | BigInt        |                                                                                                                                    |
| visibility          | Enum (string) | PUBLIC, PRIVATE. Private files are served by signed URL.                                                                           |
| checksum_sha256     | String(64)    | Nullable.                                                                                                                          |
| uploaded_by_user_id | ULID          | FK → users                                                                                                                         |
| created_at          | DateTime      |                                                                                                                                    |
| deleted_at          | DateTime      | Nullable. Soft delete; background job removes the object later.                                                                    |

**Keys, indexes and constraints**

- idx_media_owner (owner_type, owner_id, collection); idx_media_uploaded_by_user_id.

## Catalog, Jobs and Proposals

## 3.10 Category

**Table:** categories · **Priority:** P0 · Hierarchical taxonomy for jobs and worker profiles.

| **Field**               | **Type**      | **Notes**                                                                          |
|-------------------------|---------------|------------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                 |
| parent_id               | ULID          | FK → categories. Nullable. Self-reference; depth limited to two levels (Proposed). |
| name                    | String(100)   |                                                                                    |
| slug                    | String(120)   | Unique.                                                                            |
| category_type           | Enum (string) | DIGITAL, PHYSICAL.                                                                 |
| description             | String(500)   | Nullable.                                                                          |
| sort_order              | SmallInt      | Default 0.                                                                         |
| is_active               | Boolean       | Default true.                                                                      |
| created_at / updated_at | DateTime      |                                                                                    |

**Keys, indexes and constraints**

- uq_categories_slug; idx_categories_parent_id_sort_order.

- Seeded from the reference taxonomy (list TBD).

## 3.11 JobPost

**Table:** job_posts · **Priority:** P0 · A client’s request for work. post_type = RFQ is reserved for P1.

| **Field**               | **Type**      | **Notes**                                                                                                                              |
|-------------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                                                                     |
| client_profile_id       | ULID          | FK → profiles                                                                                                                          |
| category_id             | ULID          | FK → categories                                                                                                                        |
| post_type               | Enum (string) | JOB, RFQ. Only JOB is enabled in P0.                                                                                                   |
| title                   | String(160)   |                                                                                                                                        |
| description             | Text          |                                                                                                                                        |
| work_mode               | Enum (string) | REMOTE, ONSITE, HYBRID.                                                                                                                |
| location_state          | String(80)    | Nullable. Required for ONSITE/HYBRID.                                                                                                  |
| location_city           | String(80)    | Nullable.                                                                                                                              |
| budget_type             | Enum (string) | FIXED, RANGE.                                                                                                                          |
| budget_min_kobo         | Kobo          | For FIXED, the budget.                                                                                                                 |
| budget_max_kobo         | Kobo          | Nullable. Required for RANGE.                                                                                                          |
| currency                | String(3)     | Default NGN.                                                                                                                           |
| desired_completion_date | Date          | Nullable.                                                                                                                              |
| application_mode        | Enum (string) | PRICED_BID, APPLICATION. Default PRICED_BID. Fixed once the job is published.                                                          |
| screening_questions     | JSON          | Nullable. Up to 5 client-defined questions: \[{id, text, required}\]. Validated by the application. Locked once the job has proposals. |
| status                  | Enum (string) | DRAFT, OPEN, IN_PROGRESS, CLOSED, CANCELLED, EXPIRED, REMOVED.                                                                         |
| removal_reason          | String(500)   | Nullable. Set on moderation removal.                                                                                                   |
| proposals_count         | Integer       | Default 0. Denormalised counter, maintained transactionally.                                                                           |
| published_at            | DateTime      | Nullable.                                                                                                                              |
| expires_at              | DateTime      | Nullable.                                                                                                                              |
| closed_at               | DateTime      | Nullable.                                                                                                                              |
| created_at / updated_at | DateTime      |                                                                                                                                        |
| deleted_at              | DateTime      | Nullable. Soft delete.                                                                                                                 |

**Keys, indexes and constraints**

- idx_job_posts_status_category_id_published_at (discovery).

- idx_job_posts_client_profile_id_status; idx_job_posts_status_expires_at (expiry job).

- FULLTEXT ft_job_posts_title_description (initial keyword search).

- Check: budget_max_kobo \>= budget_min_kobo when set.

## 3.12 Proposal

**Table:** proposals · **Priority:** P0 · A worker’s offer on a job: a priced proposal or a job application with optional price (§2.24); also a quote on an RFQ.

| **Field**               | **Type**      | **Notes**                                                                                                                    |
|-------------------------|---------------|------------------------------------------------------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                                                           |
| job_post_id             | ULID          | FK → job_posts                                                                                                               |
| worker_profile_id       | ULID          | FK → profiles                                                                                                                |
| cover_letter            | Text          |                                                                                                                              |
| amount_kobo             | Kobo          | Proposed price. Required when the job is PRICED_BID; nullable for APPLICATION jobs.                                          |
| currency                | String(3)     | Default NGN.                                                                                                                 |
| estimated_days          | SmallInt      | Estimated delivery time in days. Required when the job is PRICED_BID; nullable for APPLICATION jobs.                         |
| available_from          | Date          | Nullable. Date the worker can start.                                                                                         |
| screening_answers       | JSON          | Nullable. \[{question_id, answer}\] answering job_posts.screening_questions. Required questions enforced by the application. |
| portfolio_media_ids     | JSON          | Nullable. Up to 5 IDs of the worker’s own PORTFOLIO media offered as samples. Ownership validated on write; no database FK.  |
| status                  | Enum (string) | SUBMITTED, ACCEPTED, REJECTED, WITHDRAWN, EXPIRED.                                                                           |
| connects_spent          | SmallInt      | Default 0. **P1.**                                                                                                           |
| submitted_at            | DateTime      |                                                                                                                              |
| decided_at              | DateTime      | Nullable.                                                                                                                    |
| withdrawn_at            | DateTime      | Nullable.                                                                                                                    |
| created_at / updated_at | DateTime      |                                                                                                                              |

**Keys, indexes and constraints**

- uq_proposals_job_post_id_worker_profile_id (one proposal per worker per job; a withdrawn proposal can be edited and resubmitted).

- idx_proposals_worker_profile_id_status; idx_proposals_job_post_id_status.

- Check: amount_kobo \> 0 when set. Application rule: amount_kobo and estimated_days are NOT NULL when the job’s application_mode is PRICED_BID (enforced by the application, not the database).

- Application files: media rows with owner_type = proposal, collection = APPLICATION_ATTACHMENT, visibility PRIVATE (readable by the applying worker, the job’s client and authorised staff). Proposed limit: 5 files per proposal.

## Contracts and Deliverables

## 3.13 Contract

**Table:** contracts · **Priority:** P0 · The agreement created from an accepted proposal. Snapshots price, fees and rules.

| **Field**               | **Type**      | **Notes**                                                                                                                |
|-------------------------|---------------|--------------------------------------------------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                                                       |
| job_post_id             | ULID          | FK → job_posts                                                                                                           |
| proposal_id             | ULID          | FK → proposals. Unique.                                                                                                  |
| client_profile_id       | ULID          | FK → profiles                                                                                                            |
| worker_profile_id       | ULID          | FK → profiles                                                                                                            |
| title                   | String(160)   | Snapshot of the job title.                                                                                               |
| scope_summary           | Text          | Nullable. Snapshot of the agreed scope.                                                                                  |
| agreed_amount_kobo      | Kobo          | Price agreed with the worker. For an application without a price, the amount the client supplied when accepting (BR-19). |
| client_fee_kobo         | Kobo          | Client-side service fee. Default 0. Snapshot (BR-25).                                                                    |
| worker_fee_kobo         | Kobo          | Worker-side platform fee. Default 0. Snapshot.                                                                           |
| total_charge_kobo       | Kobo          | Amount the client pays = agreed + client fee.                                                                            |
| currency                | String(3)     | Default NGN.                                                                                                             |
| fee_config_snapshot     | JSON          | The fee parameters used at creation, for audit.                                                                          |
| status                  | Enum (string) | PENDING_FUNDING, ACTIVE, DELIVERED, COMPLETED, CANCELLED, DISPUTED.                                                      |
| revision_limit          | SmallInt      | Snapshot of DEFAULT_REVISION_LIMIT.                                                                                      |
| revisions_used          | SmallInt      | Default 0.                                                                                                               |
| due_at                  | DateTime      | Nullable. Agreed delivery date.                                                                                          |
| funded_at               | DateTime      | Nullable.                                                                                                                |
| delivered_at            | DateTime      | Nullable. Latest delivery.                                                                                               |
| review_deadline_at      | DateTime      | Nullable. Set on delivery; drives auto-release (BR-23).                                                                  |
| completed_at            | DateTime      | Nullable.                                                                                                                |
| cancelled_at            | DateTime      | Nullable.                                                                                                                |
| cancelled_by_profile_id | ULID          | FK → profiles. Nullable.                                                                                                 |
| cancellation_reason     | String(500)   | Nullable.                                                                                                                |
| created_at / updated_at | DateTime      |                                                                                                                          |

**Keys, indexes and constraints**

- uq_contracts_proposal_id.

- idx_contracts_client_profile_id_status; idx_contracts_worker_profile_id_status; idx_contracts_status_review_deadline_at (auto-release job).

- Check: total_charge_kobo = agreed_amount_kobo + client_fee_kobo; worker_fee_kobo \<= agreed_amount_kobo; client_profile_id \<\> worker_profile_id.

## 3.14 Deliverable

**Table:** deliverables · **Priority:** P0 · A submission of work by the worker. Files are media rows.

| **Field**               | **Type**      | **Notes**                                                  |
|-------------------------|---------------|------------------------------------------------------------|
| id                      | ULID          | PK                                                         |
| contract_id             | ULID          | FK → contracts                                             |
| submitted_by_profile_id | ULID          | FK → profiles                                              |
| sequence                | SmallInt      | 1 for the first submission; increments with each revision. |
| message                 | Text          | Worker’s delivery note.                                    |
| status                  | Enum (string) | SUBMITTED, ACCEPTED, REVISION_REQUESTED.                   |
| revision_note           | Text          | Nullable. Client feedback when a revision is requested.    |
| submitted_at            | DateTime      |                                                            |
| responded_at            | DateTime      | Nullable.                                                  |
| created_at / updated_at | DateTime      |                                                            |

**Keys, indexes and constraints**

- uq_deliverables_contract_id_sequence.

- Files: media.collection = DELIVERABLE, owner_type = deliverable.

## Payments and Escrow

## 3.15 Payment

**Table:** payments · **Priority:** P0 · A gateway transaction collecting money from a client.

| **Field**               | **Type**      | **Notes**                                                                      |
|-------------------------|---------------|--------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                             |
| payer_profile_id        | ULID          | FK → profiles                                                                  |
| purpose                 | Enum (string) | CONTRACT_FUNDING (P0), SUBSCRIPTION (P1), ADD_ON (Later).                      |
| contract_id             | ULID          | FK → contracts. Nullable. Required when purpose is CONTRACT_FUNDING.           |
| gateway                 | String(30)    | Adapter name, for example paystack.                                            |
| reference               | String(64)    | Our unique reference sent to the gateway.                                      |
| gateway_reference       | String(100)   | Nullable. Provider’s transaction id.                                           |
| idempotency_key         | String(100)   | Nullable.                                                                      |
| amount_kobo             | Kobo          | Amount charged. For funding equals contracts.total_charge_kobo.                |
| currency                | String(3)     | Default NGN.                                                                   |
| channel                 | String(30)    | Nullable. Payment channel reported by the gateway (card, bank transfer, etc.). |
| gateway_fee_kobo        | Kobo          | Nullable. Processing fee charged to the platform by the gateway.               |
| refunded_kobo           | Kobo          | Default 0. Running total of completed refunds.                                 |
| status                  | Enum (string) | INITIATED, PENDING, SUCCEEDED, FAILED, ABANDONED.                              |
| failure_reason          | String(255)   | Nullable.                                                                      |
| authorization_url       | String(500)   | Nullable. Hosted payment page URL.                                             |
| metadata                | JSON          | Nullable.                                                                      |
| initiated_at            | DateTime      |                                                                                |
| paid_at                 | DateTime      | Nullable.                                                                      |
| expires_at              | DateTime      | Nullable.                                                                      |
| created_at / updated_at | DateTime      |                                                                                |

**Keys, indexes and constraints**

- uq_payments_reference; uq_payments_payer_profile_id_idempotency_key.

- idx_payments_contract_id_status; idx_payments_status_initiated_at (reconciliation, abandonment); idx_payments_gateway_reference.

- Check: amount_kobo \> 0; refunded_kobo \<= amount_kobo.

## 3.16 PaymentWebhookEvent

**Table:** payment_webhook_events · **Priority:** P0 · Raw gateway callbacks (payments and transfers), stored before processing.

| **Field**       | **Type**      | **Notes**                                                     |
|-----------------|---------------|---------------------------------------------------------------|
| id              | ULID          | PK                                                            |
| gateway         | String(30)    |                                                               |
| event_id        | String(100)   | Gateway event id; if absent, a hash of the payload.           |
| event_type      | String(80)    | Gateway event name.                                           |
| reference       | String(100)   | Nullable. Payment or transfer reference found in the payload. |
| payload         | JSON          | Raw body. Immutable.                                          |
| signature_valid | Boolean       |                                                               |
| status          | Enum (string) | RECEIVED, PROCESSED, FAILED, IGNORED.                         |
| attempts        | SmallInt      | Default 0.                                                    |
| error_message   | Text          | Nullable.                                                     |
| received_at     | DateTime      |                                                               |
| processed_at    | DateTime      | Nullable.                                                     |

**Keys, indexes and constraints**

- uq_payment_webhook_events_gateway_event_id.

- idx_payment_webhook_events_reference; idx_payment_webhook_events_status_received_at.

- No updated_at; only the status columns change after insert.

## 3.17 EscrowHold

**Table:** escrow_holds · **Priority:** P0 · The platform’s recorded obligation to hold a contract’s funds.

| **Field**               | **Type**      | **Notes**                                                                            |
|-------------------------|---------------|--------------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                   |
| contract_id             | ULID          | FK → contracts. Unique: one hold per contract.                                       |
| payment_id              | ULID          | FK → payments. The successful funding payment.                                       |
| amount_kobo             | Kobo          | Held principal = agreed_amount_kobo.                                                 |
| fee_kobo                | Kobo          | Client fee collected with the payment. Default 0.                                    |
| released_kobo           | Kobo          | Default 0. Total released to the worker (before worker fee).                         |
| refunded_kobo           | Kobo          | Default 0. Total refunded to the client.                                             |
| fee_recognised_kobo     | Kobo          | Default 0. Fee moved to platform revenue. Rules depend on the refund policy (OI-03). |
| status                  | Enum (string) | PENDING, HELD, FROZEN, SETTLED.                                                      |
| held_at                 | DateTime      | Nullable.                                                                            |
| frozen_at               | DateTime      | Nullable.                                                                            |
| settled_at              | DateTime      | Nullable.                                                                            |
| created_at / updated_at | DateTime      |                                                                                      |

**Keys, indexes and constraints**

- uq_escrow_holds_contract_id; idx_escrow_holds_payment_id; idx_escrow_holds_status.

- Check (invariant I2): released_kobo + refunded_kobo \<= amount_kobo.

- SETTLED when released_kobo + refunded_kobo = amount_kobo.

## 3.18 Refund

**Table:** refunds · **Priority:** P0 · Money returned to a client through the gateway.

| **Field**               | **Type**      | **Notes**                                                             |
|-------------------------|---------------|-----------------------------------------------------------------------|
| id                      | ULID          | PK                                                                    |
| payment_id              | ULID          | FK → payments                                                         |
| contract_id             | ULID          | FK → contracts. Nullable.                                             |
| escrow_hold_id          | ULID          | FK → escrow_holds. Nullable.                                          |
| amount_kobo             | Kobo          |                                                                       |
| reason_code             | Enum (string) | DISPUTE_RESOLUTION, CANCELLATION, DUPLICATE_PAYMENT, GOODWILL, OTHER. |
| note                    | Text          | Nullable.                                                             |
| status                  | Enum (string) | PENDING, PROCESSING, COMPLETED, FAILED.                               |
| gateway_reference       | String(100)   | Nullable.                                                             |
| idempotency_key         | String(100)   |                                                                       |
| initiated_by_user_id    | ULID          | FK → users                                                            |
| approved_by_user_id     | ULID          | FK → users. Nullable. Second approver above threshold.                |
| failure_reason          | String(255)   | Nullable.                                                             |
| processed_at            | DateTime      | Nullable.                                                             |
| created_at / updated_at | DateTime      |                                                                       |

**Keys, indexes and constraints**

- uq_refunds_idempotency_key; idx_refunds_payment_id_status; idx_refunds_contract_id.

## Wallet and Payouts

## 3.19 Wallet

**Table:** wallets · **Priority:** P0 · A balance holder. One per worker profile, plus a platform revenue wallet.

| **Field**               | **Type**      | **Notes**                                              |
|-------------------------|---------------|--------------------------------------------------------|
| id                      | ULID          | PK                                                     |
| profile_id              | ULID          | FK → profiles. Nullable. NULL for the platform wallet. |
| wallet_type             | Enum (string) | WORKER, PLATFORM_REVENUE.                              |
| currency                | String(3)     | Default NGN.                                           |
| balance_kobo            | Kobo          | Available balance. Default 0. Never negative (BR-32).  |
| status                  | Enum (string) | ACTIVE, FROZEN.                                        |
| created_at / updated_at | DateTime      |                                                        |

**Keys, indexes and constraints**

- uq_wallets_profile_id (multiple NULLs allowed).

- Exactly one PLATFORM_REVENUE wallet per currency, created by the seeder and checked by the service.

- Check: balance_kobo \>= 0.

## 3.20 LedgerEntry

**Table:** ledger_entries · **Priority:** P0 · Immutable record of every balance movement.

| **Field**          | **Type**      | **Notes**                                                                                     |
|--------------------|---------------|-----------------------------------------------------------------------------------------------|
| id                 | ULID          | PK                                                                                            |
| wallet_id          | ULID          | FK → wallets                                                                                  |
| entry_type         | Enum (string) | ESCROW_RELEASE, PLATFORM_FEE, PAYOUT, PAYOUT_REVERSAL, ADJUSTMENT, SUBSCRIPTION_REVENUE (P1). |
| direction          | Enum (string) | CREDIT, DEBIT.                                                                                |
| amount_kobo        | Kobo          | Always positive; direction gives the sign.                                                    |
| balance_after_kobo | Kobo          | Wallet balance after this entry.                                                              |
| reference          | String(100)   | Unique movement key, for example release:{contract_id}:worker. Makes posting idempotent.      |
| contract_id        | ULID          | FK → contracts. Nullable.                                                                     |
| payment_id         | ULID          | FK → payments. Nullable.                                                                      |
| payout_id          | ULID          | FK → payouts. Nullable.                                                                       |
| description        | String(255)   |                                                                                               |
| created_at         | DateTime      | No updated_at: entries are never updated.                                                     |

**Keys, indexes and constraints**

- uq_ledger_entries_reference; idx_ledger_entries_wallet_id_created_at; idx_ledger_entries_contract_id; idx_ledger_entries_payout_id.

- Insert-only. Application role has no UPDATE/DELETE privilege on this table (Proposed).

- Manual ADJUSTMENT entries require a specific permission and an audit record.

## 3.21 BankAccount

**Table:** bank_accounts · **Priority:** P0 · A worker’s payout destination, resolved with the gateway before saving.

| **Field**                | **Type**    | **Notes**                                                  |
|--------------------------|-------------|------------------------------------------------------------|
| id                       | ULID        | PK                                                         |
| profile_id               | ULID        | FK → profiles                                              |
| bank_code                | String(20)  |                                                            |
| bank_name                | String(100) |                                                            |
| account_number_encrypted | Text        | Encrypted cast.                                            |
| account_number_last4     | String(4)   | For display.                                               |
| account_number_hash      | String(64)  | HMAC-SHA256, for duplicate detection.                      |
| account_name             | String(150) | As resolved by the gateway.                                |
| gateway_recipient_code   | String(100) | Nullable. Transfer recipient id at the gateway.            |
| is_default               | Boolean     | Default false. One default per profile (service-enforced). |
| resolved_at              | DateTime    |                                                            |
| created_at / updated_at  | DateTime    |                                                            |
| deleted_at               | DateTime    | Nullable. Soft delete.                                     |

**Keys, indexes and constraints**

- uq_bank_accounts_profile_id_bank_code_account_number_hash; idx_bank_accounts_profile_id.

## 3.22 Payout

**Table:** payouts · **Priority:** P0 · A withdrawal from a wallet to a bank account.

| **Field**               | **Type**      | **Notes**                                                         |
|-------------------------|---------------|-------------------------------------------------------------------|
| id                      | ULID          | PK                                                                |
| wallet_id               | ULID          | FK → wallets                                                      |
| bank_account_id         | ULID          | FK → bank_accounts                                                |
| bank_name_snapshot      | String(100)   | Preserved if the bank account is later deleted.                   |
| account_last4_snapshot  | String(4)     |                                                                   |
| account_name_snapshot   | String(150)   |                                                                   |
| amount_kobo             | Kobo          | Amount debited from the wallet.                                   |
| fee_kobo                | Kobo          | Platform payout fee. Default 0 (policy TBD).                      |
| gateway_fee_kobo        | Kobo          | Nullable. Transfer fee charged by the gateway.                    |
| net_amount_kobo         | Kobo          | Amount sent to the bank.                                          |
| currency                | String(3)     | Default NGN.                                                      |
| status                  | Enum (string) | REQUESTED, PROCESSING, PAID, FAILED, REVERSED, CANCELLED.         |
| reference               | String(64)    | Our unique transfer reference.                                    |
| gateway                 | String(30)    |                                                                   |
| gateway_transfer_code   | String(100)   | Nullable.                                                         |
| idempotency_key         | String(100)   |                                                                   |
| failure_reason          | String(255)   | Nullable.                                                         |
| approved_by_user_id     | ULID          | FK → users. Nullable. Used if manual approval is adopted (OI-06). |
| approved_at             | DateTime      | Nullable.                                                         |
| requested_at            | DateTime      |                                                                   |
| processed_at            | DateTime      | Nullable.                                                         |
| created_at / updated_at | DateTime      |                                                                   |

**Keys, indexes and constraints**

- uq_payouts_reference; uq_payouts_wallet_id_idempotency_key.

- idx_payouts_wallet_id_status; idx_payouts_status_requested_at.

- Check: net_amount_kobo = amount_kobo - fee_kobo - gateway_fee_kobo (when fees are known); amount_kobo \> 0.

## Administration and Shared Infrastructure

## 3.23 PlatformConfig

**Table:** platform_configs · **Priority:** P0 · Runtime-editable business parameters. Cached; every change is audited.

| **Field**               | **Type**      | **Notes**                                     |
|-------------------------|---------------|-----------------------------------------------|
| id                      | ULID          | PK                                            |
| group                   | String(50)    | For example fees, escrow, kyc, auth, payouts. |
| key                     | String(100)   | UPPER_SNAKE, for example REVIEW_WINDOW_DAYS.  |
| value                   | JSON          | The value (scalar or object).                 |
| value_type              | Enum (string) | STRING, INTEGER, BOOLEAN, DECIMAL, JSON.      |
| description             | String(255)   |                                               |
| updated_by_user_id      | ULID          | FK → users. Nullable.                         |
| created_at / updated_at | DateTime      |                                               |

**Keys, indexes and constraints**

- uq_platform_configs_key.

- Initial keys are listed in Blueprint §6.13. **All numeric values are TBD.**

## 3.24 AuditLog

**Table:** audit_logs · **Priority:** P0 · Immutable record of privileged and financial actions.

| **Field**     | **Type**      | **Notes**                                                      |
|---------------|---------------|----------------------------------------------------------------|
| id            | ULID          | PK                                                             |
| actor_user_id | ULID          | FK → users. Nullable (system actions).                         |
| actor_type    | Enum (string) | USER, STAFF, SYSTEM.                                           |
| action        | String(100)   | For example profile.approved, payout.approved, config.updated. |
| subject_type  | String(60)    |                                                                |
| subject_id    | ULID          | Nullable.                                                      |
| old_values    | JSON          | Nullable. Sensitive fields redacted.                           |
| new_values    | JSON          | Nullable. Sensitive fields redacted.                           |
| ip_address    | String(45)    | Nullable.                                                      |
| user_agent    | String(255)   | Nullable.                                                      |
| request_id    | String(40)    | Nullable. Correlates with logs.                                |
| created_at    | DateTime      | No updated_at: insert-only.                                    |

**Keys, indexes and constraints**

- idx_audit_logs_subject (subject_type, subject_id, created_at); idx_audit_logs_actor_user_id_created_at; idx_audit_logs_action_created_at.

- Candidate for partitioning by month as volume grows (§5.9).

## 3.25 ModerationEvent

**Table:** moderation_events · **Priority:** P0 · Record of moderation actions against profiles, jobs and (P1) reviews.

| **Field**            | **Type**      | **Notes**                                       |
|----------------------|---------------|-------------------------------------------------|
| id                   | ULID          | PK                                              |
| profile_id           | ULID          | FK → profiles. Nullable. Profile affected.      |
| subject_type         | String(60)    |                                                 |
| subject_id           | ULID          |                                                 |
| action               | Enum (string) | WARN, SUSPEND, REINSTATE, REMOVE, HIDE.         |
| reason_code          | String(50)    |                                                 |
| note                 | Text          | Nullable.                                       |
| expires_at           | DateTime      | Nullable. For temporary actions.                |
| performed_by_user_id | ULID          | FK → users. Nullable. NULL for automated rules. |
| created_at           | DateTime      |                                                 |

**Keys, indexes and constraints**

- idx_moderation_events_profile_id_created_at; idx_moderation_events_subject.

## 3.26 IdempotencyKey

**Table:** idempotency_keys · **Priority:** P0 · Stored results of idempotent requests (Blueprint §9.8).

| **Field**       | **Type**    | **Notes**                                 |
|-----------------|-------------|-------------------------------------------|
| id              | ULID        | PK                                        |
| user_id         | ULID        | FK → users                                |
| key             | String(100) | Client-supplied Idempotency-Key.          |
| endpoint        | String(150) | Method and route.                         |
| request_hash    | String(64)  | SHA-256 of the request body.              |
| response_status | SmallInt    | Nullable until completed.                 |
| response_body   | JSON        | Nullable.                                 |
| locked_at       | DateTime    | Nullable. In-flight marker.               |
| expires_at      | DateTime    | Retention end; pruned by a scheduled job. |
| created_at      | DateTime    |                                           |

**Keys, indexes and constraints**

- uq_idempotency_keys_user_id_key_endpoint; idx_idempotency_keys_expires_at.

## P1 Entities (MVP Extended)

P1 entities are specified here so that the P0 schema leaves room for them. Detail may be refined when the slice is scheduled; any change is made here first.

## 3.27 Notification

**Table:** notifications · **Priority:** P1 · In-app notifications (Laravel’s notifications table, with ULID keys).

| **Field**                       | **Type**      | **Notes**                       |
|---------------------------------|---------------|---------------------------------|
| id                              | ULID          | PK.                             |
| type                            | String(150)   | Notification class.             |
| notifiable_type / notifiable_id | String / ULID | Recipient (a User). ulidMorphs. |
| data                            | JSON          | Payload shown to the user.      |
| read_at                         | DateTime      | Nullable.                       |
| created_at / updated_at         | DateTime      |                                 |

**Keys, indexes and constraints**

- idx_notifications_notifiable_read_at_created_at.

- Email and SMS delivery are not stored here; delivery attempts are logged by the queue and provider.

## 3.28 Conversation

**Table:** conversations · **Priority:** P1 · A message thread, optionally tied to a job or contract.

| **Field**               | **Type** | **Notes**                 |
|-------------------------|----------|---------------------------|
| id                      | ULID     | PK                        |
| job_post_id             | ULID     | FK → job_posts. Nullable. |
| contract_id             | ULID     | FK → contracts. Nullable. |
| created_by_profile_id   | ULID     | FK → profiles             |
| last_message_at         | DateTime | Nullable.                 |
| created_at / updated_at | DateTime |                           |

**Keys, indexes and constraints**

- idx_conversations_contract_id; idx_conversations_last_message_at.

## 3.29 ConversationParticipant

**Table:** conversation_participants · **Priority:** P1 · Profiles taking part in a conversation.

| **Field**       | **Type** | **Notes**                       |
|-----------------|----------|---------------------------------|
| conversation_id | ULID     | FK → conversations. Part of PK. |
| profile_id      | ULID     | FK → profiles. Part of PK.      |
| last_read_at    | DateTime | Nullable.                       |
| created_at      | DateTime |                                 |

**Keys, indexes and constraints**

- Composite PK (conversation_id, profile_id); idx_conversation_participants_profile_id.

## 3.30 Message

**Table:** messages · **Priority:** P1 · A message in a conversation.

| **Field**         | **Type** | **Notes**              |
|-------------------|----------|------------------------|
| id                | ULID     | PK                     |
| conversation_id   | ULID     | FK → conversations     |
| sender_profile_id | ULID     | FK → profiles          |
| body              | Text     |                        |
| created_at        | DateTime |                        |
| deleted_at        | DateTime | Nullable. Soft delete. |

**Keys, indexes and constraints**

- idx_messages_conversation_id_created_at.

- Attachments: media.collection = MESSAGE_ATTACHMENT.

## 3.31 Review

**Table:** reviews · **Priority:** P1 · A rating given by one party about the other after a completed contract.

| **Field**               | **Type**      | **Notes**        |
|-------------------------|---------------|------------------|
| id                      | ULID          | PK               |
| contract_id             | ULID          | FK → contracts   |
| reviewer_profile_id     | ULID          | FK → profiles    |
| reviewee_profile_id     | ULID          | FK → profiles    |
| rating                  | TinyInt       | 1 to 5.          |
| comment                 | Text          | Nullable.        |
| status                  | Enum (string) | VISIBLE, HIDDEN. |
| created_at / updated_at | DateTime      |                  |

**Keys, indexes and constraints**

- uq_reviews_contract_id_reviewer_profile_id; idx_reviews_reviewee_profile_id_status.

- Check: rating BETWEEN 1 AND 5; reviewer_profile_id \<\> reviewee_profile_id.

- Service requires contracts.status = COMPLETED.

## 3.32 Dispute

**Table:** disputes · **Priority:** P1 · A disagreement over a contract, resolved by staff.

| **Field**               | **Type**      | **Notes**                                              |
|-------------------------|---------------|--------------------------------------------------------|
| id                      | ULID          | PK                                                     |
| contract_id             | ULID          | FK → contracts                                         |
| raised_by_profile_id    | ULID          | FK → profiles                                          |
| reason_code             | String(50)    |                                                        |
| description             | Text          |                                                        |
| status                  | Enum (string) | OPEN, UNDER_REVIEW, RESOLVED, CLOSED.                  |
| resolution              | Enum (string) | Nullable. RELEASE_TO_WORKER, REFUND_TO_CLIENT, SPLIT.  |
| worker_amount_kobo      | Kobo          | Nullable. Amount released to the worker on resolution. |
| client_refund_kobo      | Kobo          | Nullable. Amount refunded to the client on resolution. |
| resolution_note         | Text          | Nullable.                                              |
| assigned_to_user_id     | ULID          | FK → users. Nullable. Staff owner.                     |
| opened_at               | DateTime      |                                                        |
| resolved_at             | DateTime      | Nullable.                                              |
| created_at / updated_at | DateTime      |                                                        |

**Keys, indexes and constraints**

- idx_disputes_contract_id_status; idx_disputes_status_assigned_to_user_id.

- Check: worker_amount_kobo + client_refund_kobo = escrow amount is verified by the service when resolving.

- Evidence: media.collection = DISPUTE_EVIDENCE.

## 3.33 DisputeEvent

**Table:** dispute_events · **Priority:** P1 · Immutable timeline of a dispute.

| **Field**     | **Type**      | **Notes**                                          |
|---------------|---------------|----------------------------------------------------|
| id            | ULID          | PK                                                 |
| dispute_id    | ULID          | FK → disputes                                      |
| actor_user_id | ULID          | FK → users                                         |
| event_type    | Enum (string) | COMMENT, EVIDENCE_ADDED, STATUS_CHANGED, RESOLVED. |
| note          | Text          | Nullable.                                          |
| created_at    | DateTime      |                                                    |

**Keys, indexes and constraints**

- idx_dispute_events_dispute_id_created_at.

## 3.34 SupportTicket

**Table:** support_tickets · **Priority:** P1 · A general support request from a user. Replies table is specified when the slice is scheduled.

| **Field**               | **Type**      | **Notes**                                             |
|-------------------------|---------------|-------------------------------------------------------|
| id                      | ULID          | PK                                                    |
| user_id                 | ULID          | FK → users                                            |
| profile_id              | ULID          | FK → profiles. Nullable.                              |
| contract_id             | ULID          | FK → contracts. Nullable.                             |
| subject                 | String(160)   |                                                       |
| category                | String(40)    |                                                       |
| priority                | Enum (string) | LOW, NORMAL, HIGH, URGENT.                            |
| status                  | Enum (string) | OPEN, IN_PROGRESS, WAITING_ON_USER, RESOLVED, CLOSED. |
| description             | Text          |                                                       |
| assigned_to_user_id     | ULID          | FK → users. Nullable.                                 |
| resolved_at             | DateTime      | Nullable.                                             |
| created_at / updated_at | DateTime      |                                                       |

**Keys, indexes and constraints**

- idx_support_tickets_status_priority; idx_support_tickets_user_id.

## 3.35 SubscriptionPlan

**Table:** subscription_plans · **Priority:** P1 · A purchasable worker plan.

| **Field**               | **Type**      | **Notes**                      |
|-------------------------|---------------|--------------------------------|
| id                      | ULID          | PK                             |
| code                    | String(40)    | Unique, for example FREE, PRO. |
| name                    | String(100)   |                                |
| price_kobo              | Kobo          | TBD.                           |
| currency                | String(3)     | Default NGN.                   |
| billing_interval        | Enum (string) | MONTHLY, YEARLY.               |
| connects_per_cycle      | Integer       | TBD.                           |
| features                | JSON          | Nullable.                      |
| is_active               | Boolean       |                                |
| created_at / updated_at | DateTime      |                                |

**Keys, indexes and constraints**

- uq_subscription_plans_code.

- Plans are seeded and changed through staff tools; existing subscriptions keep their original terms through the plan row’s history policy (TBD).

## 3.36 Subscription

**Table:** subscriptions · **Priority:** P1 · A worker’s subscription to a plan.

| **Field**               | **Type**      | **Notes**                                                                          |
|-------------------------|---------------|------------------------------------------------------------------------------------|
| id                      | ULID          | PK                                                                                 |
| profile_id              | ULID          | FK → profiles                                                                      |
| subscription_plan_id    | ULID          | FK → subscription_plans                                                            |
| payment_id              | ULID          | FK → payments. Nullable. Payment for the current period (owner-side payment link). |
| status                  | Enum (string) | ACTIVE, PAST_DUE, CANCELLED, EXPIRED.                                              |
| current_period_start    | DateTime      |                                                                                    |
| current_period_end      | DateTime      |                                                                                    |
| cancel_at_period_end    | Boolean       | Default false.                                                                     |
| cancelled_at            | DateTime      | Nullable.                                                                          |
| created_at / updated_at | DateTime      |                                                                                    |

**Keys, indexes and constraints**

- idx_subscriptions_profile_id_status; idx_subscriptions_status_current_period_end (renewal job).

## 3.37 ConnectsLedger

**Table:** connects_ledger · **Priority:** P1 · Append-only record of connect grants and spends.

| **Field**       | **Type**      | **Notes**                                 |
|-----------------|---------------|-------------------------------------------|
| id              | ULID          | PK                                        |
| profile_id      | ULID          | FK → profiles                             |
| change_amount   | Integer       | Signed: positive grant, negative spend.   |
| balance_after   | Integer       |                                           |
| reason          | Enum (string) | GRANT, SPEND, REFUND, EXPIRE, ADJUSTMENT. |
| proposal_id     | ULID          | FK → proposals. Nullable.                 |
| subscription_id | ULID          | FK → subscriptions. Nullable.             |
| reference       | String(100)   | Unique movement key.                      |
| created_at      | DateTime      |                                           |

**Keys, indexes and constraints**

- uq_connects_ledger_reference; idx_connects_ledger_profile_id_created_at.

## 3.38 Skill (with pivots)

**Table:** skills, profile_skills, job_post_skills · **Priority:** P1 · Skills taxonomy for matching and search.

| **Field**          | **Type**                | **Notes**           |
|--------------------|-------------------------|---------------------|
| skills.id          | ULID                    | PK.                 |
| skills.category_id | ULID                    | FK → categories     |
| skills.name / slug | String                  | Slug unique.        |
| skills.is_active   | Boolean                 |                     |
| profile_skills     | (profile_id, skill_id)  | Composite PK pivot. |
| job_post_skills    | (job_post_id, skill_id) | Composite PK pivot. |

**Keys, indexes and constraints**

- uq_skills_slug; idx_skills_category_id.

## 3.39 Framework Tables

Laravel-managed tables that are not part of the domain model but must exist:

| **Table**                 | **Purpose**                                                                                        |
|---------------------------|----------------------------------------------------------------------------------------------------|
| migrations                | Migration history.                                                                                 |
| failed_jobs               | Queue jobs that exhausted retries (surfaced in the admin console). Queues themselves run in Redis. |
| job_batches               | Batch metadata, if batches are used.                                                               |
| Cache, locks, rate limits | Redis only. No database tables.                                                                    |

## 3.40 Reserved Entities (Later)

Not built in the MVP. Listed so that today’s schema does not block them.

| **Capability**                                                | **Expected tables**                             | **How the current schema accommodates it**                                                                              |
|---------------------------------------------------------------|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Milestone escrow / part-payment (mobilization)                | contract_milestones; escrow_holds per milestone | contracts is a single-amount agreement; escrow_holds.contract_id unique will be relaxed to (contract_id, milestone_id). |
| Paid add-ons (featured job, extended review, extra revisions) | add_ons, add_on_purchases                       | payments.purpose = ADD_ON; contracts.revision_limit and review_deadline_at are already per-contract values.             |
| Additional payment gateways                                   | None                                            | payments.gateway, payouts.gateway and the gateway interfaces.                                                           |
| Career hub, resume parsing                                    | resumes, career_posts                           | media for files; versioned profiles.attributes.                                                                         |
| Referral or promotions                                        | TBD                                             | Not in scope; would use ledger_entries for any payable reward.                                                          |

# 4. Relationships

## 4.1 Overview

<img src="media/image1.png" title="Figure 1. Entity relationship overview (blue: P0 core, amber: P1, green: administration)" style="width:6.25in;height:4.22917in" alt="Figure 1. Entity relationship overview (blue: P0 core, amber: P1, green: administration)" />

*Figure 1. Entity relationship overview (blue: P0 core, amber: P1, green: administration)*

## 4.2 Foreign Keys and Delete Behaviour

Historical and financial relationships use RESTRICT so that records cannot be orphaned or silently removed. CASCADE is used only for ephemeral children.

| **Parent**            | **Child**              | **Cardinality**               | **FK column**                                 | **On delete**    |
|-----------------------|------------------------|-------------------------------|-----------------------------------------------|------------------|
| users                 | staff_profiles         | 1 : 0..1                      | user_id                                       | RESTRICT         |
| users                 | profiles               | 1 : N                         | user_id                                       | RESTRICT         |
| users                 | otp_codes              | 1 : N                         | user_id                                       | CASCADE          |
| profiles              | kyc_verifications      | 1 : N                         | profile_id                                    | RESTRICT         |
| profiles / categories | profile_categories     | N : M                         | profile_id, category_id                       | CASCADE          |
| categories            | categories             | 1 : N (self)                  | parent_id                                     | RESTRICT         |
| categories            | job_posts              | 1 : N                         | category_id                                   | RESTRICT         |
| profiles (client)     | job_posts              | 1 : N                         | client_profile_id                             | RESTRICT         |
| job_posts             | proposals              | 1 : N                         | job_post_id                                   | RESTRICT         |
| profiles (worker)     | proposals              | 1 : N                         | worker_profile_id                             | RESTRICT         |
| proposals             | contracts              | 1 : 0..1                      | proposal_id (unique)                          | RESTRICT         |
| proposals             | media                  | 1 : N                         | owner_type = proposal, owner_id (polymorphic) | No FK            |
| job_posts             | contracts              | 1 : N                         | job_post_id                                   | RESTRICT         |
| profiles              | contracts              | 1 : N (as client, as worker)  | client_profile_id, worker_profile_id          | RESTRICT         |
| contracts             | deliverables           | 1 : N                         | contract_id                                   | RESTRICT         |
| contracts             | payments               | 1 : N                         | contract_id                                   | RESTRICT         |
| contracts             | escrow_holds           | 1 : 1                         | contract_id (unique)                          | RESTRICT         |
| payments              | escrow_holds           | 1 : 0..1                      | payment_id                                    | RESTRICT         |
| payments              | refunds                | 1 : N                         | payment_id                                    | RESTRICT         |
| payments / payouts    | payment_webhook_events | 1 : N (logical, by reference) | none (stored before matching)                 | —                |
| profiles              | wallets                | 1 : 0..1                      | profile_id (unique)                           | RESTRICT         |
| wallets               | ledger_entries         | 1 : N                         | wallet_id                                     | RESTRICT         |
| wallets               | payouts                | 1 : N                         | wallet_id                                     | RESTRICT         |
| profiles              | bank_accounts          | 1 : N                         | profile_id                                    | RESTRICT         |
| bank_accounts         | payouts                | 1 : N                         | bank_account_id                               | RESTRICT         |
| users                 | audit_logs             | 1 : N                         | actor_user_id                                 | RESTRICT         |
| profiles              | moderation_events      | 1 : N                         | profile_id                                    | RESTRICT         |
| owner (polymorphic)   | media                  | 1 : N                         | owner_type, owner_id                          | Service-enforced |
| contracts             | reviews (P1)           | 1 : N (max 2)                 | contract_id                                   | RESTRICT         |
| contracts             | disputes (P1)          | 1 : N (one open)              | contract_id                                   | RESTRICT         |
| conversations         | messages (P1)          | 1 : N                         | conversation_id                               | RESTRICT         |
| subscription_plans    | subscriptions (P1)     | 1 : N                         | subscription_plan_id                          | RESTRICT         |

## 4.3 Module Ownership Reminder

Foreign keys across modules are allowed at the database level. Application code MUST NOT traverse Eloquent relationships across module boundaries; it uses the owning module’s public service interface (Blueprint §5.5).

# 5. Implementation Notes

## 5.1 Identifiers

Use Laravel’s HasUlids trait on all models. Migrations declare \$table-\>ulid('id')-\>primary() and foreign keys with foreignUlid(...)-\>constrained(). ULIDs are the only identifiers exposed in the API.

## 5.2 Money

- Columns are unsignedBigInteger named \*\_kobo.

- Models cast money columns to a Money value object or expose accessors; arithmetic never uses native floats.

- Rounding mode for percentage fees is fixed once the fee decision is made (OI-01) and covered by tests.

## 5.3 Time

timestamps and all \_at columns store UTC. The application timezone is UTC; presentation converts to Africa/Lagos. Deadlines are stored as absolute timestamps.

## 5.4 JSON and Encryption

- JSON columns are cast to arrays or typed DTOs and validated before save.

- Fields marked *Encrypted cast* use Laravel’s encrypter (APP_KEY-based). Key rotation procedure is documented in the operations runbook (TBD).

- HMAC hashes use a dedicated secret (IDENTIFIER_HMAC_KEY), not APP_KEY, so they can be rotated independently.

## 5.5 Indexing

- Indexes listed per entity are the **initial** set, designed around known queries: discovery, dashboards, reconciliation and scheduled jobs. They are reviewed against real query plans (EXPLAIN) before launch.

- Composite indexes follow the leftmost-prefix rule; put equality columns first, range or sort columns last.

- Do not add speculative indexes: each one slows writes on ledger_entries, payments and audit_logs.

- FULLTEXT on job_posts is the first search mechanism; a dedicated search engine is deferred (Blueprint §14.5).

## 5.6 Constraints and Integrity

- MySQL 8.0.16+ enforces CHECK constraints; they are used for money invariants and ranges.

- Rules MySQL cannot express (partial uniqueness, polymorphic ownership, “one default per profile”) are enforced in services under row locks and have dedicated tests.

- All foreign keys are real constraints, with the delete behaviour in §4.2.

## 5.7 Concurrency

- Money-affecting transactions lock rows in the order **contract → escrow_hold → wallet** to avoid deadlocks.

- Unique reference columns on payments, payouts and ledger entries make retries safe.

- Counters (proposals_count, rating_count) are updated in the same transaction as the change they count, or recomputed by a reconciliation job.

## 5.8 Reconciliation

- **Ledger check (nightly):** for every wallet, balance_kobo equals credits minus debits; alert on drift (I1).

- **Escrow check (nightly):** for every hold, released_kobo + refunded_kobo \<= amount_kobo (I2); SETTLED holds balance exactly.

- **Gateway reconciliation (daily):** compare payments, refunds and payouts against the provider’s settlement/transfer report; discrepancies are listed for finance review.

- **Pending sweeps (every few minutes):** payments and payouts stuck in PENDING/PROCESSING are verified against the gateway.

## 5.9 Retention

| **Data**                        | **Retention (Proposed; confirm with legal)**                                          |
|---------------------------------|---------------------------------------------------------------------------------------|
| otp_codes                       | Purge after expiry plus a short grace period.                                         |
| idempotency_keys                | Purge after expires_at (for example 24–72 hours).                                     |
| payment_webhook_events payloads | Keep for the audit period; archive or null the payload after the period (period TBD). |
| audit_logs                      | Keep for the audit period; partition by month; archive older partitions (period TBD). |
| Financial records               | Never deleted; retained per Nigerian record-keeping requirements (legal review).      |
| KYC documents                   | Retained while the profile is active; deletion schedule after closure TBD.            |
| Soft-deleted users/profiles     | Personal fields anonymised on erasure request; financial history retained.            |

## 5.10 Migration Order

Because tables reference each other, the schema owner keeps one ordered migration history. Create tables in this dependency order:

1.  users, otp_codes, roles/permissions tables, personal_access_tokens, staff_profiles

2.  categories, profiles, profile_categories, media

3.  kyc_verifications

4.  job_posts, proposals

5.  contracts, deliverables

6.  payments, payment_webhook_events, escrow_holds, refunds

7.  wallets, ledger_entries, bank_accounts, payouts

8.  platform_configs, audit_logs, moderation_events, idempotency_keys

9.  P1 tables when scheduled: notifications, messaging, reviews, disputes and events, support_tickets, subscription tables, skills

> **Circular reference:** ledger_entries.payout_id references payouts, which references wallets. Create ledger_entries without the payout_id foreign key first, then add the constraint after payouts exists.

## 5.11 Seed Data

- Reference data (all environments): categories, roles and permissions, default platform_configs keys (values TBD), the platform revenue wallet, subscription plans (P1).

- Demo data (non-production only): sample users, profiles, jobs and contracts for development and acceptance testing.

# 6. Changelog

| **Version**   | **Date**      | **Summary**                                                                                                                                                                                                                                                                                                                                  |
|---------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1.0 (Draft)   | October 2026  | Initial release. Defines the MySQL schema for the GigsHive MVP and planned extensions: identity, profiles, KYC, media, catalog, jobs, proposals, contracts, payments, escrow, wallet, payouts, administration; P1 entities for notifications, messaging, reviews, disputes, support and subscriptions; reserved entities for later features. |
| 1.1 (Draft)   | November 2026 | Added job application submission: application_mode and screening_questions on job_posts; available_from, screening_answers, portfolio_media_ids on proposals; APPLICATION_ATTACHMENT media collection; §2.24; OI-15, OI-16.                                                                                                                  |
| 1.1 (aligned) | November 2026 | Aligned with Frontend v1.1 and the Architecture Decisions: open items closed with decisions, agreed_amount_kobo source clarified, configuration keys listed in Backend Blueprint §6.13.                                                                                                                                                      |

# 7. Open Items Affecting the Schema

| **\#** | **Open item**                                                                                                               | **Schema impact**                                                                                                                                                                                                                                              |
|--------|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| OI-01  | Fee formulas, rounding mode, whether worker or payout fees apply.                                                           | None to structure (fields exist); affects platform_configs values and tests. Planning values set (Architecture Decisions D14): worker fee 10 percent, client fee 0 percent, half-up rounding; all configuration.                                               |
| OI-03  | Refund policy, including client-fee refunds.                                                                                | escrow_holds.fee_recognised_kobo semantics; refund reason codes. Decided: full escrow refund before any deliverable; client fee non-refundable once ACTIVE.                                                                                                    |
| OI-04  | KYC provider and required identifiers; client profile review.                                                               | kyc_verifications.verification_type values; profiles.status flow for clients. Decided: workers BVN or NIN plus ID document; clients no KYC and no review (ACTIVE after email verification); fake provider until chosen.                                        |
| OI-05  | One user holding both profile types.                                                                                        | None (policy only). Decided: allowed; one user may hold a client and a worker profile.                                                                                                                                                                         |
| OI-06  | Payout approval model.                                                                                                      | Use of payouts.approved\_\* fields. Decided: automatic payouts up to NGN 500,000; staff approval above that and for a new bank account's first payout.                                                                                                         |
| OI-09  | Token expiry and refresh.                                                                                                   | personal_access_tokens.expires_at usage; possibly a refresh-token table. Decided: bearer tokens on the API; the web apps hold them server-side behind a session cookie.                                                                                        |
| OI-11  | Legal: retention periods, erasure, escrow model.                                                                            | Retention jobs; anonymisation approach. Counsel review before public launch.                                                                                                                                                                                   |
| OI-14  | P0/P1/Later feature split.                                                                                                  | Which migrations are written first. Confirmed as documented.                                                                                                                                                                                                   |
| OI-15  | Does accepting an APPLICATION job without a price need a client-entered price before funding, and where is it stored?       | contracts snapshot source (proposals.amount_kobo vs. an acceptance-time amount); possibly a nullable-to-set flow on proposals. Decided: the client supplies agreed_amount_kobo when accepting an unpriced application (BR-19); it becomes the contract amount. |
| OI-16  | Screening-question limits, attachment limits (count, size, types) and whether SHORTLISTED is needed as an applicant status. | Limits are configuration; SHORTLISTED would add a proposals.status value. Decided: 5 screening questions, 2,000 characters per answer, 5 files of 10 MB, 5 portfolio samples; no SHORTLISTED in the MVP.                                                       |

# Appendix A: Enumerated Values

Allowed values for every string-backed enum. PHP backed enums are the code source of truth and MUST match this list.

| **Enum**                                            | **Values**                                                                                                                                          |
|-----------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| users.account_type                                  | USER, STAFF                                                                                                                                         |
| users.status                                        | ACTIVE, SUSPENDED, DELETED                                                                                                                          |
| staff_profiles.employment_status                    | ACTIVE, ON_LEAVE, TERMINATED                                                                                                                        |
| otp_codes.channel / purpose                         | EMAIL, SMS / EMAIL_VERIFICATION, PHONE_VERIFICATION, PASSWORD_RESET, STAFF_LOGIN                                                                    |
| profiles.profile_type / worker_type                 | CLIENT, WORKER / CREATOR, ARTISAN                                                                                                                   |
| profiles.status                                     | INCOMPLETE, PENDING_REVIEW, ACTIVE, REJECTED, SUSPENDED, DELETED                                                                                    |
| kyc_verifications.verification_type                 | NIN, BVN, CAC, ID_DOCUMENT                                                                                                                          |
| kyc_verifications.method / status / provider_result | PROVIDER, MANUAL / PENDING, IN_REVIEW, VERIFIED, REJECTED, EXPIRED / MATCHED, MISMATCH, UNAVAILABLE                                                 |
| media.collection / visibility                       | AVATAR, COVER, PORTFOLIO, KYC_DOCUMENT, JOB_ATTACHMENT, APPLICATION_ATTACHMENT, DELIVERABLE, DISPUTE_EVIDENCE, MESSAGE_ATTACHMENT / PUBLIC, PRIVATE |
| categories.category_type                            | DIGITAL, PHYSICAL                                                                                                                                   |
| job_posts.post_type / work_mode / budget_type       | JOB, RFQ / REMOTE, ONSITE, HYBRID / FIXED, RANGE                                                                                                    |
| job_posts.status                                    | DRAFT, OPEN, IN_PROGRESS, CLOSED, CANCELLED, EXPIRED, REMOVED                                                                                       |
| job_posts.application_mode                          | PRICED_BID, APPLICATION                                                                                                                             |
| proposals.status                                    | SUBMITTED, ACCEPTED, REJECTED, WITHDRAWN, EXPIRED                                                                                                   |
| contracts.status                                    | PENDING_FUNDING, ACTIVE, DELIVERED, COMPLETED, CANCELLED, DISPUTED                                                                                  |
| deliverables.status                                 | SUBMITTED, ACCEPTED, REVISION_REQUESTED                                                                                                             |
| payments.purpose / status                           | CONTRACT_FUNDING, SUBSCRIPTION, ADD_ON / INITIATED, PENDING, SUCCEEDED, FAILED, ABANDONED                                                           |
| payment_webhook_events.status                       | RECEIVED, PROCESSED, FAILED, IGNORED                                                                                                                |
| escrow_holds.status                                 | PENDING, HELD, FROZEN, SETTLED                                                                                                                      |
| refunds.reason_code / status                        | DISPUTE_RESOLUTION, CANCELLATION, DUPLICATE_PAYMENT, GOODWILL, OTHER / PENDING, PROCESSING, COMPLETED, FAILED                                       |
| wallets.wallet_type / status                        | WORKER, PLATFORM_REVENUE / ACTIVE, FROZEN                                                                                                           |
| ledger_entries.entry_type / direction               | ESCROW_RELEASE, PLATFORM_FEE, PAYOUT, PAYOUT_REVERSAL, ADJUSTMENT, SUBSCRIPTION_REVENUE / CREDIT, DEBIT                                             |
| payouts.status                                      | REQUESTED, PROCESSING, PAID, FAILED, REVERSED, CANCELLED                                                                                            |
| platform_configs.value_type                         | STRING, INTEGER, BOOLEAN, DECIMAL, JSON                                                                                                             |
| audit_logs.actor_type                               | USER, STAFF, SYSTEM                                                                                                                                 |
| moderation_events.action                            | WARN, SUSPEND, REINSTATE, REMOVE, HIDE                                                                                                              |
| reviews.status                                      | VISIBLE, HIDDEN                                                                                                                                     |
| disputes.status / resolution                        | OPEN, UNDER_REVIEW, RESOLVED, CLOSED / RELEASE_TO_WORKER, REFUND_TO_CLIENT, SPLIT                                                                   |
| support_tickets.priority / status                   | LOW, NORMAL, HIGH, URGENT / OPEN, IN_PROGRESS, WAITING_ON_USER, RESOLVED, CLOSED                                                                    |
| subscriptions.status                                | ACTIVE, PAST_DUE, CANCELLED, EXPIRED                                                                                                                |

## Appendix B: Data Sensitivity Classification

| **Class**  | **Examples**                                                                                                | **Handling**                                                                                  |
|------------|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Public     | Display name, headline, category, public attributes, published job content, ratings.                        | May appear in public API responses.                                                           |
| Internal   | Contract amounts and status, proposals (to parties), payment status.                                        | Authenticated parties and authorised staff only.                                              |
| Restricted | Email, phone, address, KYC records and documents, bank account details, wallet and ledger data, audit logs. | Never in ordinary Resources; role-gated; access audited where applicable; excluded from logs. |
| Secret     | Password hashes, OTP hashes, API tokens, HMAC and encryption keys, webhook secrets.                         | Never returned or logged; environment/secret store only.                                      |

**END OF GIGSHIVE DATABASE DESIGN DOCUMENTATION v1.1**

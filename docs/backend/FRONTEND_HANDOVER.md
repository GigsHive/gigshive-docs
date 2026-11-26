# Frontend handover (GH-063)

Everything the web and mobile teams need to build against the backend. The machine-readable contract is `openapi/openapi.json` in the backend repo (also served at `/api/v1/docs/openapi.json` when `API_DOCS_ENABLED=true`). This page explains what the spec cannot: the conventions, the journeys and the state rules. The endpoint list is at the end.

## 1. Conventions

- **Base URL:** `/api/v1`. JSON in, JSON out. Send `Accept: application/json`.
- **Success:** `{"data": ...}`. A list adds `"meta"` with `total`, `page` and `per_page` (some lists use `current_page`; read both).
- **Errors:** `{"error": {"code", "message", "details", "request_id"}}`. Branch on `code`, show `message`, quote `request_id` to support. `details` holds field errors for `VALIDATION_FAILED`.
- **Ids** are 26-character strings (ULID). Treat them as opaque.
- **Money** is always an integer in kobo (`5000000` = ₦50,000). Never send or show floats. Currency is `NGN`.
- **Dates** are ISO 8601 with offset (UTC).
- **Auth:** `Authorization: Bearer <token>`. Customer tokens last 30 days; staff tokens last 8 hours. A customer token never opens a staff route and the reverse. Log out with `POST /auth/logout`.
- **Idempotency:** endpoints marked "Key" in the table need an `Idempotency-Key` header (1 to 100 characters: letters, digits, dot, underscore, colon or hyphen; a UUID is best). Generate one per user action and reuse it only when retrying the same action. The same key with the same body replays the first answer; the same key with a different body is `IDEMPOTENCY_KEY_REUSED`.
- **Rate limits** return 429 `TOO_MANY_REQUESTS`: login 5 a minute, registration 10 an hour, one-time codes 3 sends a minute, bank-account lookups 10 a minute. Back off and show a message.

| Code | HTTP | Meaning for the UI |
|---|---|---|
| UNAUTHENTICATED | 401 | Token missing, expired or revoked: send the user to log in. |
| FORBIDDEN | 403 | Not allowed. Also used when a staff permission is missing. |
| NOT_FOUND | 404 | Missing, or not yours. The two look identical on purpose. |
| VALIDATION_FAILED | 422 | Show `details` against the fields. |
| INVALID_STATE_TRANSITION | 409 | The record is not in a state that allows this. Reload it. |
| REVISION_LIMIT_REACHED | 409 | No revision rounds left; the client can approve instead. |
| EMAIL_NOT_VERIFIED | 403 | Ask for the email code first. |
| PROFILE_NOT_ACTIVE | 403 | The profile is not approved yet (or is suspended). |
| VERIFICATION_REQUIRED | 409 | Identity verification must finish first. |
| IDENTIFIER_ALREADY_VERIFIED | 409 | That BVN/NIN/document belongs to another profile. |
| INSUFFICIENT_BALANCE | 422 | Withdrawal is above the wallet balance. |
| PAYOUT_BELOW_MINIMUM | 422 | Below the minimum withdrawal; show the message from the API. |
| WALLET_FROZEN | 409 | Wallet cannot be used; contact support. |
| DUPLICATE_BANK_ACCOUNT | 409 | The account is already saved. |
| IDEMPOTENCY_KEY_INVALID / IDEMPOTENCY_KEY_REUSED / IDEMPOTENCY_REQUEST_IN_PROGRESS | 400 / 409 / 409 | Missing or bad key; key reused with another body; the first request is still running (retry shortly). |
| PROVIDER_UNAVAILABLE | 502 | The payment or bank provider failed. Nothing was changed; offer a retry. |
| LEDGER_REFERENCE_CONFLICT | 409 | Internal duplicate guard; treat as a retry. |

Public settings the UI needs (screening-question, file and portfolio limits, the review window, the default revision limit) are at `GET /api/v1/config/public`. Read them instead of hard-coding numbers. Fees and the minimum payout are not published there: show the amounts the API returns on each contract and payout.

## 2. State rules the UI must follow

- **Profile:** INCOMPLETE → PENDING_REVIEW (after `submit`) → ACTIVE, or REJECTED (can edit and resubmit), SUSPENDED (staff action, reversible). A worker may also need verification (BVN, NIN or ID) before approval; the verification list shows each attempt's status.
- **Job:** DRAFT → OPEN (publish) → IN_PROGRESS (a proposal is accepted) → CLOSED (work approved). Also CANCELLED (client), EXPIRED (after `JOB_EXPIRY_DAYS`), REMOVED (staff). Drafts are visible only to their owner.
- **Proposal:** SUBMITTED → ACCEPTED, REJECTED, WITHDRAWN or EXPIRED. Attachments and edits are allowed only while SUBMITTED.
- **Contract:** PENDING_FUNDING → ACTIVE (payment confirmed) → DELIVERED → COMPLETED. Also CANCELLED. `DISPUTED` exists as a status but no dispute endpoints are built (see section 5).
- **Payout:** REQUESTED (money reserved at once) → PROCESSING → PAID, or FAILED / CANCELLED / REVERSED (the money returns to the wallet). A payout stays REQUESTED until staff approve it when it is the first to a new account or above the auto-approve limit.

## 3. Journeys

**Sign-up and onboarding.** `POST /auth/register` → verify email with the code (`/auth/email/verify`, resend with `/auth/email/resend`) → `POST /profiles` with a type (client or worker) → fill attributes with `PATCH /profiles/{id}` → workers add verification (`POST /profiles/{id}/verifications`) → `POST /profiles/{id}/submit` → staff approve. Poll `GET /profiles/me` or watch notifications for the decision.

**Hiring.** Client: create a job (`POST /jobs`), `publish`. Worker: browse `GET /jobs`, `POST /jobs/{id}/proposals`, optionally add files (`/proposals/{id}/attachments`, up to the configured limit). Client: `GET /jobs/{id}/proposals`, `POST /proposals/{id}/accept`. This creates a contract in PENDING_FUNDING and the job goes IN_PROGRESS.

**Paying.** Client: `POST /contracts/{id}/fund` with an `Idempotency-Key`. The answer holds `authorization_url`: open it so the client pays at Paystack, then return to your app and poll `GET /contracts/{id}` until `status` is ACTIVE (confirmation arrives by webhook, and a background check catches missed ones; allow up to a minute). If the client abandons, the payment expires after `PAYMENT_ABANDON_AFTER_MINUTES` and they can fund again. Never mark a contract paid from the redirect alone.

**Delivering.** Worker: `POST /contracts/{id}/deliverables` (message plus uploaded files). The contract becomes DELIVERED with a `review_deadline_at`. Client: `approve` (releases the money), or `request-revision` (back to ACTIVE; limited by `revision_limit`). If the client does nothing until the deadline, the money is released automatically. Show the deadline as a countdown.

**Cancelling.** Either party may `POST /contracts/{id}/cancel` before any work is delivered. A funded contract is refunded to the client through the gateway (the answer says how much). After delivery it cannot be cancelled.

**Getting paid.** The worker's balance is `GET /wallet`, history is `GET /wallet/transactions`. Add a bank account (`GET /banks`, `POST /bank-accounts/resolve` to show the account name, then `POST /bank-accounts`), then `POST /payouts` with an `Idempotency-Key`. Show REQUESTED as "waiting for approval" or "sending" depending on the payout's approval fields; PAID is final. A rejected or failed payout shows its reason and the money is back in the wallet.

**Files.** Upload with `POST /media` (multipart: `file`, `owner_type`, `owner_id`, `collection`), show private files through `GET /media/{id}/signed-url` (the link expires after a few minutes; do not cache it). Public files such as avatars have a stable URL.

**Notifications.** `GET /notifications`, `/notifications/unread-count`, `POST /notifications/{id}/read`, `/read-all`, and `GET|PUT /notifications/preferences` for the email switch. There is no push or websocket in the MVP: poll the unread count (every 30 to 60 seconds while the app is open). Notification `data` carries ids only; fetch the record for details.

## 4. Staff console

Staff sign in with `POST /staff/auth/login` then `/staff/auth/verify` (one-time code). Roles are seeded; the UI should show a menu item only if the staff member's permissions (from `GET /staff/auth/me`) allow it.

| Role | Permissions |
|---|---|
| SUPER_ADMIN | everything |
| VERIFICATION_OFFICER | dashboard.view, profiles.review, verifications.review |
| MODERATOR | dashboard.view, jobs.moderate, reviews.moderate, profiles.suspend |
| SUPPORT | dashboard.view, tickets.manage, disputes.handle |
| FINANCE | dashboard.view, finance.view, finance.manage, audit.view |

`GET /admin/dashboard` returns counts per area and omits areas the staff member cannot open. `GET /admin/reconciliation` returns the finance integrity checks (`healthy` plus one entry per check with a count and sample ids). Payout approval is `POST /admin/payouts/{id}/approve` or `/reject` (a reason is required to reject). When dual approval is turned on, large payouts need two different staff members: the first call records the first approval and the payout stays waiting.

## 5. Not in the MVP

No messaging between users, no ratings or reviews endpoints, no dispute endpoints, no push notifications, no subscriptions, no multi-currency. Do not build screens that depend on them. Contract `DISPUTED` and the `tickets.manage`, `disputes.handle` and `reviews.moderate` permissions are reserved for later.

# Endpoint reference

Generated from `openapi/openapi.json` (the machine-readable source of truth; the live copy is served at `/api/v1/docs/openapi.json` when `API_DOCS_ENABLED` is on). **Who** is `public` (no token), `user` (customer token) or `staff` (console token, with the permission shown). **Key** marks endpoints that require an `Idempotency-Key` header.

## Administration

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/audit-logs` | Auditlog Index | staff (`audit.view`) |  |
| GET | `/api/v1/admin/config` | Config Index | staff (`config.manage`) |  |
| PATCH | `/api/v1/admin/config/{key}` | Config Update | staff (`config.manage`) |  |
| GET | `/api/v1/admin/dashboard` | Dashboard Show | staff (`dashboard.view`) |  |
| GET | `/api/v1/admin/reconciliation` | Reconciliation Show | staff (`finance.view`) |  |
| GET | `/api/v1/config/public` | Public limits for uploads, screening and review windows | public |  |

## Catalog

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/categories` | All categories including inactive | staff (`catalog.manage`) |  |
| POST | `/api/v1/admin/categories` | Create a category or subcategory | staff (`catalog.manage`) |  |
| PATCH | `/api/v1/admin/categories/{id}` | Edit a category, reorder it or deactivate it | staff (`catalog.manage`) |  |
| GET | `/api/v1/categories` | Active categories as a two-level tree | public |  |

## Contracts

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/contracts` | All contracts with their escrow state, newest first; filter by status, escrow status or a party | staff (`finance.view`) |  |
| GET | `/api/v1/contracts` | My contracts as client or worker, newest first; optional status filter | user |  |
| GET | `/api/v1/contracts/{id}` | One of my contracts with its deliverables | user |  |
| POST | `/api/v1/contracts/{id}/approve` | Client approves the work; the contract is COMPLETED and the escrow release is triggered | user |  |
| POST | `/api/v1/contracts/{id}/cancel` | Cancel a contract before any work is delivered (idempotent). A funded contract is refunded per the refund policy | user | yes |
| POST | `/api/v1/contracts/{id}/deliverables` | Worker hands in work; the contract becomes DELIVERED and the review window starts | user |  |
| POST | `/api/v1/contracts/{id}/fund` | Start paying for a contract (idempotent). Open authorization_url to pay; the contract becomes ACTIVE when the payment is confirmed | user | yes |
| POST | `/api/v1/contracts/{id}/request-revision` | Client sends the work back with a note; limited by the contract revision limit | user |  |

## General

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/ping` | Closure Handle | public |  |

## Identity

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/staff` | List staff | staff (`staff.manage`) |  |
| POST | `/api/v1/admin/staff` | Create a staff member; they get a code to set their password | staff (`staff.manage`) |  |
| PATCH | `/api/v1/admin/staff/{id}` | Change roles or employment status | staff (`staff.manage`) |  |
| POST | `/api/v1/auth/email/resend` | Send a new email verification code | user |  |
| POST | `/api/v1/auth/email/verify` | Verify the email address with the emailed code | user |  |
| POST | `/api/v1/auth/login` | Sign in with email and password | public |  |
| POST | `/api/v1/auth/logout` | Revoke the current token | user |  |
| GET | `/api/v1/auth/me` | The signed-in user | user |  |
| POST | `/api/v1/auth/password/change` | Change password; ends all other sessions | user |  |
| POST | `/api/v1/auth/password/forgot` | Email a password reset code (always 204) | public |  |
| POST | `/api/v1/auth/password/reset` | Set a new password with the code; ends every session | public |  |
| POST | `/api/v1/auth/phone/send` | Text a verification code to the phone (optionally a new number) | user |  |
| POST | `/api/v1/auth/phone/verify` | Verify the phone with the texted code | user |  |
| POST | `/api/v1/auth/register` | Create a marketplace account and email a verification code | public |  |
| POST | `/api/v1/staff/auth/login` | Staff sign-in step 1: password, then a code is emailed | public |  |
| POST | `/api/v1/staff/auth/logout` | Revoke the current staff token | staff |  |
| GET | `/api/v1/staff/auth/me` | The signed-in staff member | staff |  |
| POST | `/api/v1/staff/auth/verify` | Staff sign-in step 2: code for an 8-hour staff token | public |  |

## Jobs

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/jobs` | Job queue for staff; defaults to OPEN, newest first; drafts are never listed | staff (`jobs.moderate`) |  |
| POST | `/api/v1/admin/jobs/{id}/remove` | Remove an open job that breaks the rules; the owner sees the reason and waiting proposals expire | staff (`jobs.moderate`) |  |
| GET | `/api/v1/jobs` | Discover open jobs (public). mine=true lists my own jobs in every status (sign-in required) | public |  |
| POST | `/api/v1/jobs` | Create a job draft (client profile required) | user |  |
| GET | `/api/v1/jobs/{id}` | View a job: open jobs are public, the owner also sees drafts and closed jobs | public |  |
| PATCH | `/api/v1/jobs/{id}` | Edit a draft or open job; category and application mode are fixed once published | user |  |
| POST | `/api/v1/jobs/{id}/cancel` | Cancel a draft or open job | user |  |
| POST | `/api/v1/jobs/{id}/close` | Close an open job | user |  |
| POST | `/api/v1/jobs/{id}/publish` | Publish a draft (active client profile and verified email) | user |  |

## Media

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| POST | `/api/v1/media` | Upload a file to a record the caller manages (multipart) | user |  |
| DELETE | `/api/v1/media/{id}` | Delete a file (soft delete; the stored file is removed later) | user |  |
| GET | `/api/v1/media/{id}/signed-url` | Get a URL for a file: plain for public files, short-lived and signed for private ones | user |  |

## Notifications

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/notifications` | My notifications, newest first; unread=true shows only unread | user |  |
| GET | `/api/v1/notifications/preferences` | My notification settings; in-app is always on, email can be turned off | user |  |
| PUT | `/api/v1/notifications/preferences` | Turn notification emails on or off | user |  |
| POST | `/api/v1/notifications/read-all` | Mark all my notifications as read | user |  |
| GET | `/api/v1/notifications/unread-count` | Number of unread notifications | user |  |
| POST | `/api/v1/notifications/{id}/read` | Mark one notification as read | user |  |

## Payments

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/payments` | Payments, newest first; filter by status, purpose or contract | staff (`finance.view`) |  |
| GET | `/api/v1/admin/refunds` | Refunds, newest first; filter by status or contract | staff (`finance.view`) |  |
| GET | `/api/v1/admin/webhook-events` | Gateway webhook events without their payloads; filter by status or reference | staff (`finance.view`) |  |
| POST | `/api/v1/webhooks/{provider}` | Receive a payment gateway event (signature-authenticated, not for browsers) | public |  |

## Profiles

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/profiles` | Profile review queue; filter by status and type, oldest submission first | staff (`profiles.review`) |  |
| POST | `/api/v1/admin/profiles/{id}/approve` | Approve a worker profile under review | staff (`profiles.review`) |  |
| POST | `/api/v1/admin/profiles/{id}/reinstate` | Reinstate a suspended profile | staff (`profiles.suspend`) |  |
| POST | `/api/v1/admin/profiles/{id}/reject` | Reject a profile under review with a reason | staff (`profiles.review`) |  |
| POST | `/api/v1/admin/profiles/{id}/suspend` | Suspend an active profile (the account stays usable, BR-04) | staff (`profiles.suspend`) |  |
| POST | `/api/v1/profiles` | Create a client or worker profile (starts INCOMPLETE) | user |  |
| GET | `/api/v1/profiles/me` | My profiles (client and/or worker) | user |  |
| GET | `/api/v1/profiles/{id}` | One of my profiles | user |  |
| PATCH | `/api/v1/profiles/{id}` | Edit my profile; attributes are validated for its type | user |  |
| POST | `/api/v1/profiles/{id}/submit` | Submit my profile: workers go to review, clients become active. Needs a verified email | user |  |
| GET | `/api/v1/workers` | Browse active workers; filter by category, location, type or name | public |  |
| GET | `/api/v1/workers/{id}` | One active worker profile (public fields only) | public |  |

## Proposals

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/jobs/{id}/proposals` | Proposals on my job (withdrawn ones are hidden); filter by status, sort by date or amount | user |  |
| POST | `/api/v1/jobs/{id}/proposals` | Submit a proposal or application on an open job (active, verified worker) | user |  |
| GET | `/api/v1/proposals/mine` | My proposals, newest first | user |  |
| GET | `/api/v1/proposals/{id}` | One proposal: the worker who sent it, or the client who owns the job | user |  |
| PATCH | `/api/v1/proposals/{id}` | Edit my proposal; editing a withdrawn one resubmits it while the job is open | user |  |
| POST | `/api/v1/proposals/{id}/accept` | Accept a proposal: rejects the others, moves the job to IN_PROGRESS and creates the contract. An unpriced application needs agreed_amount_kobo | user |  |
| GET | `/api/v1/proposals/{id}/attachments` | Files on a proposal, for the applicant or the job client; open one with GET /media/{id}/signed-url | user |  |
| POST | `/api/v1/proposals/{id}/attachments` | Attach a file (PDF, JPEG, PNG or WebP) to my submitted proposal; limits are in public config | user |  |
| DELETE | `/api/v1/proposals/{id}/attachments/{mediaId}` | Remove a file from my submitted proposal | user |  |
| POST | `/api/v1/proposals/{id}/reject` | Reject a submitted proposal on my job | user |  |
| POST | `/api/v1/proposals/{id}/withdraw` | Withdraw a submitted proposal | user |  |

## Verification

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/verifications` | Verification queue; defaults to IN_REVIEW, oldest first | staff (`verifications.review`) |  |
| POST | `/api/v1/admin/verifications/{id}/approve` | Approve a verification (409 if the identifier is already verified on another profile) | staff (`verifications.review`) |  |
| POST | `/api/v1/admin/verifications/{id}/reject` | Reject a verification with a reason the worker can read | staff (`verifications.review`) |  |
| GET | `/api/v1/profiles/{id}/verifications` | My verification attempts for a profile (status and last four characters only) | user |  |
| POST | `/api/v1/profiles/{id}/verifications` | Submit identity details and an optional document (multipart) for verification | user |  |

## Wallet

| Method | Path | What it does | Who | Key |
|---|---|---|---|---|
| GET | `/api/v1/admin/payouts` | All payouts, newest first; filter by status, worker or reference. Bank name and last 4 digits only. | staff (`finance.view`) |  |
| POST | `/api/v1/admin/payouts/{id}/approve` | Approve a payout that is waiting. With dual approval on, the first call records the first approver and a different staff member must approve again. | staff (`finance.manage`) |  |
| POST | `/api/v1/admin/payouts/{id}/reject` | Reject a payout that has not been sent. The worker gets the full amount back and sees the reason. | staff (`finance.manage`) |  |
| GET | `/api/v1/bank-accounts` | My saved bank accounts | user |  |
| POST | `/api/v1/bank-accounts` | Save a bank account (resolved with the gateway first) | user |  |
| POST | `/api/v1/bank-accounts/resolve` | Look up the account holder name before saving | user |  |
| DELETE | `/api/v1/bank-accounts/{id}` | Remove a bank account | user |  |
| GET | `/api/v1/banks` | Banks that can receive payouts | user |  |
| GET | `/api/v1/payouts` | My payouts, newest first | user |  |
| POST | `/api/v1/payouts` | Withdraw money from the wallet to a saved bank account (idempotent). The amount is reserved at once | user | yes |
| GET | `/api/v1/payouts/{id}` | One of my payouts | user |  |
| POST | `/api/v1/payouts/{id}/cancel` | Cancel a payout that has not been sent yet (idempotent). The money returns to the wallet | user | yes |
| GET | `/api/v1/wallet` | Your balance, and the amount already on its way to the bank. | user |  |
| GET | `/api/v1/wallet/transactions` | Your wallet statement, newest first; filter by type or direction. | user |  |

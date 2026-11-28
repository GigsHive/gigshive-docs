# Launch decisions (made by Backend B on the owner's delegation, 26 November 2026)

The product owner was not available, so these were decided by Backend B with the project lead's go-ahead. Each is a reasoned default,
not a sign-off: the real owner can change any of them, and a few depend on a contract or account only a person can set up (marked **Action**).
Each has a row in `V1_2_BACKEND_DECISIONS.md` (D-128 to D-139) with status `Decided`.

## Summary

| ID | Question | Decision |
|---|---|---|
| D-128 | Payout fee (D-094) | None charged to the worker. The platform absorbs Paystack's transfer fee at launch. Review after 3 months of real data. |
| D-129 | Dual approval (D-101) | **On** from ₦1,000,000 (`PAYOUT_DUAL_APPROVAL_MIN_KOBO=100000000`). Auto-approve stays at ₦500,000. Needs two Finance accounts. |
| D-130 | Paystack sandbox items (D-062, D-072, D-097, D-123d) | Launch gates, not choices: all must pass in staging. Transfers need OTP off and the server IPs allow-listed. |
| D-131 | Refund and fee policy (D-068, D-071) | Keep as built. Strays refunded by staff within 2 business days. The client fee on cancel is moot while the client fee is 0%. |
| D-132 | Bank name matching (D-061) | Do not block launch. First payout to every new bank account needs staff approval, already built; Finance compares the names. |
| D-133 | Disputes (D-113) | Not in the MVP. Launch as an invite-only beta; the dispute flow is the first task after launch and must precede public launch. |
| D-134 | Search (D-107) | Search text needs at least 3 characters (built). Keep exact page totals. |
| D-135 | Security open items (D-127) | S-05 built with the suspend/delete feature; S-06 no web origin at launch; S-07 done; S-08 12 MB limit; S-09 leaked-password check on in production (built). |
| D-136 | Email and SMS providers | Email: Amazon SES (already supported). SMS: none at launch (codes go by email; no SMS adapter exists). |
| D-137 | Storage, backups, on-call | S3 private bucket, daily backups with point-in-time recovery, restore rehearsal before launch, on-call by role. |

## Reasoning

**D-128 Payout fee.** A fee on withdrawal punishes the worker for being paid and the Blueprint leaves it to configuration (OI-01). Paystack charges
a small fixed fee per transfer (tiered by amount; confirm the current table on the Paystack pricing page). The 10% worker fee already pays for it.
Record the real gateway fee in `gateway_fee_kobo` when the adapter can read it. Revisit if transfers exceed a set share of revenue.

**D-129 Dual approval.** The cost is one extra click for large payouts, which are rare; the benefit is that no single staff account can
send ₦1M or more. Payouts up to ₦500,000 still send automatically; ₦500,000 to under ₦1,000,000 need one Finance approval. **Action:** create at least two Finance accounts
before launch, otherwise large payouts wait. Set `PAYOUT_DUAL_APPROVAL_MIN_KOBO=100000000` in production.

**D-130 Paystack sandbox.** None of these can be decided from here; they are checked in `STAGING_ACCEPTANCE.md` section B. Rules decided now:
(a) go-live is blocked until each passes; (b) in the Paystack dashboard, turn OTP confirmation for transfers off (API transfers cannot wait for an OTP) and restrict the key to
the production server addresses; (c) keep a float in the Paystack balance of at least three days of expected withdrawals, with an alert below two days;
(d) if the real webhooks carry the newer timestamped `Paystack-Signature` header, update the adapter before launch (the check of the legacy header stays until then).
Both header names are accepted during staging so the result can be logged.

**D-131 Refunds and fees.** Money for a contract that is no longer waiting for funding stays recorded and raises a critical log line; staff refund it within 2 business days
from the refunds tools. Cancellation before any deliverable stays as built (D-071). The client fee on cancellation is 0 at launch because the client fee is 0%, so
`REFUND_CLIENT_FEE_ON_CANCEL` has no effect today; decide it when a client fee is introduced. A two-step "agreed cancellation" after work has started is not built; that case
becomes a dispute.

**D-132 Bank name matching.** Matching needs the verified legal name, which the Verification module does not expose. Building that interface for launch is more risk than it removes.
Instead, the first payout to a bank account that has never been paid always waits for Finance approval (whatever the amount), where staff compare the resolved account name with the worker's name.
This was already built (OI-06, `PayoutService::requiresApproval`), so no code change is needed. Finance must actually do the name comparison at that step.

**D-133 Disputes.** There is no dispute endpoint. Delivered work that the client does not approve is settled by revisions (limit 2) or by auto-release after 7 days; that favours the worker.
So launch **invite-only** with a small cohort, and give support one named person to handle complaints by hand. Before public launch, build the dispute flow (freeze the hold, evidence,
staff decision); the release code already accepts a staff resolution of a disputed contract. Confirm with a staging test that staff can stop an auto-release (for example by extending the review window) because there is
no dispute state to use today.

**D-134 Search.** Terms under 3 characters scan every open job (195 ms at 150,000 jobs, about 1.3 s at 1,000,000). Require 3 or more characters for `q` (422 `VALIDATION_FAILED`), which also
matches the full-text index. Keep exact page totals at launch; switch to "has more" paging when open jobs pass about 200,000. Built in the GH-060 follow-up PR (validation `min:3` on `GET /jobs`, test updated).

**D-135 Security items.** S-05: a rule for the team: no endpoint that suspends or deletes a marketplace user ships without revoking that user's tokens and rejecting non-active users in the same change.
S-06: the mobile apps do not use CORS and tokens travel in a header, so no web origin is allowed at launch; add an explicit list when a web client exists (`config/cors.php`).
S-07: the security headers middleware is merged (GH-060 A). S-08: set `client_max_body_size 12m` (largest upload limit is 10 MB plus form overhead) and the matching PHP limits.
S-09: turn on the leaked-password check for registration, password change and reset in production (built: `Password::defaults()` with `uncompromised()` when `APP_ENV=production`); it calls the Have I Been Pwned range service, which sends only part of a hash.

**D-136 Email and SMS.** Amazon SES is already a supported mail transport, is cheap and needs only domain verification and a sending-limit increase (**Action:** verify the domain with SPF, DKIM and DMARC and request production access).
Postmark is the fallback if deliverability is poor. SMS: the Sms module has only `log` and `fake` adapters, and verification and password reset codes are sent by email, so no SMS provider is needed for launch.
Choose one (for example a Nigerian aggregator with a registered sender ID) when SMS is required, and then build the adapter.

**D-137 Storage, backups, on-call.**
- Storage: Amazon S3 in one region (af-south-1 for latency), a private bucket with Block Public Access on and versioning on, and a separate public bucket for public images only. **Action:** create the buckets and an access key limited to them.
- Backups: a daily full backup kept for 30 days plus point-in-time recovery for 7 days; a restore is rehearsed before launch and then every quarter. Restores need two people: the engineer and the project lead.
- On-call: Backend A and Backend B alternate weeks, with the project lead as escalation. **Action:** record the names and phone numbers and the alert channel in the runbook. Money alerts (reconciliation, failed webhooks, payouts stuck) page immediately; everything else is next business day.

## The other open rows (every remaining `Needs owner` or `Open` row in the log)

The log had 44 rows waiting for the owner. The decisions above cover the ones that block launch. The rest are choices already built and tested; the proposal is to **confirm them as built**. The owner may change any of them, but each change is new work. Three need a short answer:

| Row | Question | Proposed answer |
|---|---|---|
| D-024 (D-138) | Pre-moderation of new jobs (OI-10)? | Stay off at launch; jobs go straight to OPEN. Moderators remove bad jobs afterwards (D-047). Revisit if spam appears in the beta. |
| D-030 (D-139) | Must a bid stay inside the job's budget range? | No. Clients see the amount and choose. Revisit if complaints arrive. |
| D-052 | Notifications were built before the plan order allowed. | Accept: it is in-app only, needs nothing from production readiness, and is merged. |

Confirm as built (no change proposed): D-002, D-004, D-005, D-010, D-021, D-029, D-035, D-041, D-045, D-047, D-051, D-057, D-058, D-059, D-060, D-062 (see D-130),
D-064, D-065, D-069, D-075, D-078, D-081, D-088, D-089, D-104, D-109, D-110, D-117, D-118, D-120, D-123.

Two of these have a task attached: **D-117** (a true parallel withdrawal test needs MySQL) is run during staging acceptance, and **D-118 and D-120** (KYC checks as queued jobs with an
encrypted payload) mean `failed_jobs` must be pruned weekly, which is already in the runbook and the production checklist.

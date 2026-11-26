# Authorization and money-flow checks (additions to the acceptance and readiness checklists)

Written by Backend A to fill the gaps in `STAGING_ACCEPTANCE.md` and `PRODUCTION_READINESS.md`. Number them as extra items in sections C, D and 1 to 5 respectively. The CI authorization matrix (`tests/Feature/Security/ObjectAccessTest.php`) already proves these on SQLite; staging proves them with the real stack.

## Staging, add to section C (money flows)

11. **Conservation after every flow.** For each contract finished, cancelled or refunded: what the client paid equals the money returned to the client plus the fees the platform keeps plus the worker's net. Check against `GET /admin/contracts`, `/admin/payments`, `/admin/refunds` and the two wallets.
12. **Parallel withdrawals (MySQL row lock).** Worker with a ₦10 balance: send ten withdrawals of ₦3 at once, each with its own `Idempotency-Key` (`seq 10 | xargs -P10 -I{} curl -s -o /dev/null -w "%{http_code}\n" -X POST $API/payouts -H "Authorization: Bearer $WORKER" -H "Idempotency-Key: par-{}" -H 'Content-Type: application/json' -d '{"bank_account_id":"…","amount_kobo":300}'`). Exactly three succeed, seven answer `INSUFFICIENT_BALANCE`, the wallet ends at ₦1, and `wallet:verify-ledger` exits 0.
13. **Parallel approve and auto-release.** With a delivered contract past its deadline, send the client's `approve` and run `contracts:auto-release` at the same moment, ten times over ten contracts. Each contract pays the worker exactly once.
14. **Parallel funding.** Two `POST /contracts/{id}/fund` at once with different keys: one payment is created or the second is refused; never two charges for one contract. Then the same key twice in parallel: the second answers `IDEMPOTENCY_REQUEST_IN_PROGRESS` or replays the first.
15. **Parallel cancel and delivery.** Client cancels while the worker delivers: exactly one wins and the other gets `INVALID_STATE_TRANSITION`; money ends consistent (refund, or held for review).
16. **Idempotent replay.** Repeat any keyed request with the same key and body: same answer, header `Idempotent-Replayed: true`, no second effect. Reuse the key with a different body: `IDEMPOTENCY_KEY_REUSED`.
17. **Two staff, one payout.** Two Finance users approve the same payout at the same moment: one payment goes out. With dual approval on, one approval keeps it waiting; the same person cannot approve twice.
18. **Staff reject.** Reject a payout waiting approval: the worker's wallet gets the whole amount back once; rejecting again changes nothing.
19. **Nightly check.** At 02:00 the scheduler runs `wallet:verify-ledger`; confirm the run in the scheduler log, and force a mismatch on a copy of the database to see the `ledger.invariant_failed` critical log line and the alert.

## Staging, add to section D (authorization spot checks)

With three ordinary accounts (client, worker, stranger) and five staff roles:

- [ ] The stranger gets 403 or 404 on the client's and worker's contract, proposals, deliverable files, payout, bank account, notification and media link (try 8 calls with real ids).
- [ ] The worker cannot approve or fund their own contract; the client cannot deliver.
- [ ] A client cannot read another client's job proposals; a draft job is invisible to everyone but its owner.
- [ ] Staff by role: Verification officer sees only profile and verification queues; Moderator only jobs; Support none of the finance screens; Finance cannot approve verifications or change platform config; only Super Admin manages staff and config. `GET /admin/dashboard` shows each role only its own sections.
- [ ] A suspended or terminated staff account's token stops working at once.
- [ ] Private file links: owner and staff open them; a signed link copied to another person works only until it expires (5 minutes), so never log or email one.
- [ ] No endpoint answers with another person's bank account number, BVN or NIN: only last four digits and the bank name appear.

## Staging, KYC (if a provider is chosen later)

With `KYC_DRIVER` other than `manual`: a matching identity verifies without staff; a mismatch lands in `IN_REVIEW` with the provider's answer; stop the provider and confirm the attempt lands in `IN_REVIEW` after the retries; a second profile with the same BVN is refused on match. Prune `failed_jobs` (D-120) and confirm no identity number appears in any log.

## Production readiness, add

- [ ] **Never rotate `APP_KEY` casually.** It protects encrypted KYC data, queued job payloads and the hashing of one-time codes. Back it up with the other keys, store it in a second secure place, and treat a change as a data migration, not a config edit.
- [ ] The database backup and the key backup are stored separately, and a restore has been rehearsed with both.
- [ ] A **service staff account** with only the Finance role polls `GET /admin/reconciliation` every 15 minutes; its token is rotated at least every 8 hours or it logs in through a script.
- [ ] Alerts exist for the log lines `ledger.invariant_failed`, `payout.amount_mismatch`, `contracts.funded_but_not_pending` and `payments.webhook_rejected` bursts (many from one address).
- [ ] Every Finance and Super Admin account uses a unique strong password and the one-time-code login; leavers are terminated the same day (this ends their tokens).
- [ ] The first real-money smoke test ends with conservation checked by hand: client's payment = worker net + fees + any refund, and the platform wallet equals the sum of fees.
- [ ] After launch, any new route is added to the authorization matrix test before it is merged.

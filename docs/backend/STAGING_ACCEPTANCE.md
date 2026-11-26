# Staging acceptance checklist (GH-062)

Run once on a staging environment that matches production (MySQL 8, Redis, queue worker, scheduler, real object storage, HTTPS)
and uses Paystack **test** keys. Needs from Ayomide: the staging server, a Paystack test secret key, and the staging webhook URL
saved in the Paystack test dashboard (`https://<staging host>/api/v1/webhooks/paystack`). Record the result (pass, fail, note, date, who) next to each line.

## A. Environment before testing

- [ ] `APP_ENV=production`, `APP_DEBUG=false`, `PAYMENTS_COLLECTION_DRIVER=paystack`, `PAYMENTS_PAYOUT_DRIVER=paystack`, `PAYSTACK_SECRET_KEY` = test key, `PAYMENTS_ALLOW_FAKE` unset.
- [ ] `TRUSTED_PROXIES` set to the load balancer; check by calling the API from two networks and confirming rate limits are counted per client.
- [ ] `MEDIA_PRIVATE_DISK` and `MEDIA_PUBLIC_DISK` on the object store; `QUEUE_CONNECTION` and `CACHE_STORE` on Redis.
- [ ] Migrations run, seeders run (roles, platform settings, platform wallet), first Super Admin created.
- [ ] `GET /health`, `GET /ready`, `GET /api/v1/ping` answer 200; `GET /admin/reconciliation` shows `healthy: true`.
- [ ] Queue worker and exactly one scheduler running (runbook section 1). Security headers present on a response.
- [ ] `POST /api/v1/webhooks/fake` answers 404 (fake gateway is refused).

## B. Paystack facts that tests could not confirm (close these decisions)

- [ ] The signature header name on real webhooks is `X-Paystack-Signature` and our check accepts a real event (D-062).
- [ ] Event names and payload fields for transfer success, failure and reversal match what the adapter maps (D-072).
- [ ] Refund webhook mapping: a test refund ends COMPLETED and the contract state follows (D-097).
- [ ] Which test events carry a reference in different letter case (the adapter lowercases; payouts match case-insensitively).
- [ ] A bank account resolves (name lookup) with Paystack's test bank; note the name format returned (D-061).

## C. End-to-end flows (use two real test accounts: a client and a worker)

1. **Sign-up and sign-in.** Register both, verify email with the code, sign in, sign out, reset password (all sessions end).
2. **Worker onboarding.** Profile, skills, upload a profile photo and an ID document (private file opens only through the signed link, and only for the owner and staff); staff approve verification.
3. **Job to contract.** Client posts a job, worker sends a proposal, client accepts, a contract is created PENDING_FUNDING.
4. **Funding.** Client starts payment, pays with a Paystack test card (success). Webhook arrives, contract becomes ACTIVE, escrow held, fees correct. Repeat with a failed card and with abandoning the payment page (expires after 30 minutes or reconciles).
5. **Lost webhook.** Pay, then block or delay the webhook; `payments:reconcile-pending` settles it. Redeliver the same webhook from the dashboard: nothing is processed twice.
6. **Delivery and release.** Worker delivers, client approves, escrow settles, worker wallet credited, platform fee recorded. Also: client stays silent and `contracts:auto-release` releases after the deadline (shorten the review window in platform settings for this test, then restore it).
7. **Revision and refund.** A revision request (limit 2); a refund path as the runbook describes; wallet and ledger agree after each.
8. **Withdrawal.** Worker adds a bank account and requests a payout under the auto-approve limit: it sends, Paystack reports success, status PAID, notification sent. Then one over the limit: waits for Finance approval, then sends. Then a rejected one: full amount returns. Then a transfer that Paystack fails: amount returns once.
9. **Outage.** Use an invalid key briefly: funding and payouts answer `PROVIDER_UNAVAILABLE`, nothing changes, payouts retry after the key is restored.
10. **Reconciliation.** After all of the above `GET /admin/reconciliation` is `healthy: true`, `wallet:verify-ledger` exits 0, failed webhooks is 0.

## D. Security spot checks on staging

- [ ] Wrong password 6 times from one address is throttled; the same email from many addresses is capped (30 an hour).
- [ ] A webhook with a bad signature is rejected and stores nothing as processed.
- [ ] A user token is refused on staff routes and a staff token on user routes.
- [ ] A private file link stops working after 5 minutes and for another user.
- [ ] Error responses show a `request_id` and no stack trace; the API docs page is off.
- [ ] Logs hold no request bodies, passwords, codes or secret keys.

## E. Sign-off

Staging passes when every box above is ticked or has a logged decision. Failures become GH issues; do not move to production
readiness (PRODUCTION_READINESS.md) with open items in sections B or C.

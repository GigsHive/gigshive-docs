# Production readiness checklist (GH-064)

Done after staging acceptance (STAGING_ACCEPTANCE.md) passes. Items marked **Decision** need an owner before launch (see also the open
decisions in OPERATIONS_RUNBOOK.md section 8 and `V1_2_BACKEND_DECISIONS.md` rows marked "Needs owner").

## 1. Secrets and configuration

- [ ] Live Paystack secret key in the host secret store only; test key removed. Live webhook URL saved in the Paystack live dashboard.
- [ ] `BANK_ACCOUNT_HASH_KEY` and `KYC_HMAC_KEY` generated once, backed up in a second secure place (changing them breaks duplicate detection).
- [ ] `APP_KEY` generated and backed up; `APP_ENV=production`, `APP_DEBUG=false`, `API_DOCS_ENABLED` off.
- [ ] `PAYMENTS_COLLECTION_DRIVER=paystack`, `PAYMENTS_PAYOUT_DRIVER=paystack`, `PAYMENTS_ALLOW_FAKE` unset (the app refuses the fake gateways in production).
- [ ] `TRUSTED_PROXIES`, `API_RATE_LIMIT_*` and per-email limits reviewed. Request body limits at the web server (D-127).
- [ ] **Decision:** mail and SMS providers, then `MAIL_*` and `SMS_DRIVER` set and a real message received.
- [ ] **Decision:** object storage provider and bucket policy (private bucket, versioning on, public bucket only for public files).
- [ ] **Decision:** dual approval for large payouts: on or off, and the amount (`PAYOUT_DUAL_APPROVAL_MIN_KOBO`); confirm auto-approve limit (D-094, D-101, D-107).

## 2. Data and recovery

- [ ] Daily full database backup plus point-in-time recovery if offered. **Decision:** retention period and who may restore.
- [ ] A restore rehearsed on a copy; afterwards `GET /admin/reconciliation` and `payments:reconcile-pending` run before the scheduler is restarted.
- [ ] Object store versioning on; a deleted file recovered once as a test.
- [ ] Production database user has only the rights the app needs (no DROP or GRANT); credentials rotated from staging.

## 3. Monitoring and alerting (runbook section 7)

- [ ] Alerts wired and each fired once on purpose: `/ready` non-200; `payments` queue backlog over 5 minutes; failed webhook events above 0; reconciliation `healthy: false` (poll every 15 minutes with a service staff account); payouts PROCESSING over 24 hours; any `critical` log line; elevated 5xx.
- [ ] Error tracker receives a test exception and scrubs sensitive fields.
- [ ] **Decision:** on-call contact and who is told first about a money alert.
- [ ] Logs retained and searchable by `request_id`.

## 4. Release rehearsal

- [ ] Full deploy from scratch to a clean environment using runbook section 4 (migrate, caches, queue restart, health checks).
- [ ] Rollback rehearsed (previous release redeployed, `queue:restart`, scheduler stopped first for a money change).
- [ ] "Stop the money" drill: stop `payouts:process` and `contracts:auto-release`, confirm nothing sends, restart.
- [ ] One scheduler only; worker restarts on deploy; `failed_jobs` pruning scheduled weekly.

## 5. Go-live day

- [ ] CI green on main (`gh pr checks`), PHPStan included. Latest main is what is deployed.
- [ ] Platform settings checked against the intended business values (fees 10% worker and 0% client, review window, minimum payout, verification required).
- [ ] Real-money smoke test with a small amount: fund a contract, release it, withdraw to a real bank account, then confirm reconciliation is healthy and the ledger verifies.
- [ ] Super Admin and Finance accounts created with strong passwords; no shared accounts; staff tokens last 8 hours.
- [ ] First 24 hours: reconciliation checked hourly, failed webhooks and payout queue watched, a named person on call.

## 6. Still open before launch

Owner confirmation of D-094, D-097, D-101, D-107 and D-127 (security open items), the Paystack facts in STAGING_ACCEPTANCE.md section B, the refund and fee policy items (D-068, D-071), and legal name for bank-name matching (D-061).

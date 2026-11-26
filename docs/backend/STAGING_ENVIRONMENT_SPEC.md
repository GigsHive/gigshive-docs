# Staging environment spec (GH-062 / GH-064 prep)

What Ayomide needs to provide so the staging checklist (`STAGING_ACCEPTANCE.md`) can run. Staging must behave like production in every way that matters to money: same database engine, real object storage, HTTPS, queue worker and one scheduler. Only the Paystack keys differ (test keys).

## 1. Servers and services

| Need | Spec | Why |
|---|---|---|
| App server | 1 VM or container host, 2 vCPU, 2 GB RAM or more, PHP 8.3 with `pdo_mysql`, `redis`, `intl`, `mbstring`, `fileinfo`, `bcmath`, `gd` or `imagick`; nginx + PHP-FPM | Runs the API. `fileinfo` is required: uploads are checked by content. |
| Database | MySQL 8.0, utf8mb4, InnoDB, a dedicated database and user (no `DROP`/`GRANT` rights) | The row-lock and concurrency checks only mean something on MySQL. CI runs on SQLite. |
| Cache, queue, locks | Redis 6 or later (one instance is enough) | Rate limits, config cache, scheduler locks, queues. |
| Queue worker | One long-running process: `php artisan queue:work --queue=payments,notifications,default --tries=3` under a supervisor (systemd or Supervisor) | Webhooks, emails and KYC checks are queued jobs. |
| Scheduler | Exactly one `php artisan schedule:work` (or a one-minute cron running `schedule:run`) | Payouts, auto-release, expiry, reconcile, nightly ledger check. Two schedulers would run tasks twice. |
| Object storage | An S3-compatible bucket pair: one private (block public access, versioning on), one public for avatars and portfolios | Tests signed links and visibility. |
| HTTPS and domain | A public hostname (for example `staging-api.<domain>`) with a valid TLS certificate; load balancer or reverse proxy | Paystack must reach the webhook URL over HTTPS. HSTS and trusted-proxy behaviour are only visible behind it. |
| Email | A real sender (SMTP or provider) with SPF and DKIM for the sending domain, or a mail catcher such as Mailpit for staging | Email verification and password-reset codes. |
| Error tracking and logs | Sentry (or similar) DSN and a log destination searchable by `request_id` | Alert drills in `PRODUCTION_READINESS.md`. |

## 2. Accounts and keys from Ayomide

1. **Paystack test keys:** the test secret key. Save the staging webhook URL `https://<staging host>/api/v1/webhooks/paystack` in the Paystack **test** dashboard.
2. **Hash and crypto keys,** generated once for staging: `APP_KEY`, `BANK_ACCOUNT_HASH_KEY`, `KYC_HMAC_KEY`. Do not reuse them in production.
3. **Two test people** with real, readable inboxes (a client and a worker), and one more address for a second worker.
4. **Staff accounts:** a Super Admin (created with the staff tooling), then a Finance user, a Verification officer, a Moderator and a Support agent, to test permissions.
5. **A service staff account** with Finance role used only to poll `GET /admin/reconciliation` (the alert check).

## 3. Environment variables for staging

```
APP_ENV=production          # staging runs production code paths on purpose
APP_DEBUG=false
APP_URL=https://<staging host>
API_DOCS_ENABLED=false
DB_CONNECTION=mysql  DB_HOST=…  DB_DATABASE=…  DB_USERNAME=…  DB_PASSWORD=…
REDIS_HOST=…   QUEUE_CONNECTION=redis   CACHE_STORE=redis
PAYMENTS_COLLECTION_DRIVER=paystack   PAYMENTS_PAYOUT_DRIVER=paystack
PAYSTACK_SECRET_KEY=<test key>        # PAYMENTS_ALLOW_FAKE must NOT be set
TRUSTED_PROXIES=<load balancer address list or *>
MEDIA_PRIVATE_DISK=s3-private  MEDIA_PUBLIC_DISK=s3-public  AWS_*=…
MAIL_*=…   KYC_DRIVER=manual
```

Shorten two business rules for the test run through `PATCH /admin/config/{key}` (and put them back afterwards): `REVIEW_WINDOW_DAYS` (so auto-release can be seen in minutes, not days) and `PAYMENT_ABANDON_AFTER_MINUTES`.

## 4. First-run order

1. `php artisan migrate --force`, then the seeders (`IdentitySeeder`, `PlatformConfigSeeder`, `PlatformWalletSeeder`).
2. Create the first Super Admin, then the other staff accounts.
3. `php artisan config:cache route:cache event:cache`, start the worker and the scheduler.
4. Check `GET /health`, `GET /ready`, `GET /api/v1/ping`, `GET /admin/reconciliation` (healthy).
5. Hand over to the checklist.

## 5. Done when

The Paystack test dashboard shows the webhook URL as reachable, `/ready` is 200 over HTTPS, a test email arrives, and a file uploaded to the private bucket opens only through a signed link.

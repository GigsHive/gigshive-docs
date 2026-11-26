# Security review, Backend B share (GH-060)

Status: first pass, 26 November 2026, code as of PR #75. Owner: Backend B. Scope: authentication, rate limits, uploads and
file access, webhook signature checks, secrets and logging. Authorization (staff permissions, who may see which contract,
proposal or payout) and the money flows are Backend A's share.

Severity: High = a stranger can cause financial loss or take over accounts; Medium = abuse or outage is realistic;
Low = hardening; Info = checked and fine.

## Fixed in the same PR

| # | Severity | Finding | Fix |
|---|---|---|---|
| S-01 | High | The fake payment and payout gateways are the default driver (`PAYMENTS_*_DRIVER=fake`) and can also be named in a URL (`POST /webhooks/fake`). Their webhook signature is the constant `fake-signature`, which is in the source. On a production server left on the default, anyone could mark payments paid, fund contracts for free and withdraw the money. | The fake driver is refused when `APP_ENV=production` unless `PAYMENTS_ALLOW_FAKE=true`: a server left on the default fails with an error when a payment starts, and `POST /webhooks/fake` answers 404. |
| S-02 | Medium | No trusted proxy setting. Behind a load balancer every request appears to come from the balancer's address, so the per-address limits (10 registrations per hour, login, reset) would throttle all users together. | `TRUSTED_PROXIES` (comma separated addresses, or `*`) now configures it. **Must be set on every deployed environment.** |
| S-03 | Medium | No general rate limit; only login, registration, codes and webhooks were limited. A signed-in caller could hammer any endpoint. | A ceiling on all API routes: 300 requests a minute per signed-in user, 120 per address for everyone else (`API_RATE_LIMIT_PER_USER`, `API_RATE_LIMIT_PER_ADDRESS`). Gateway webhooks are exempt. |
| S-04 | Medium | The login and password-reset limits were per email and address, so rotating addresses allowed unlimited password guesses against one account and unlimited reset emails to one person (and unlimited fresh codes to guess). | Added a cap per email across all addresses: 30 login attempts an hour, 10 code requests an hour. Trade-off: someone can lock a victim out of password login for up to an hour; password reset still works. |

## Open, needs an owner

| # | Severity | Finding | Recommendation |
|---|---|---|---|
| S-05 | Medium (latent) | The marketplace token is not checked against the account status on each request, and nothing revokes it. No endpoint suspends or deletes a marketplace user today, so nothing is exposed yet, but the first one that does would leave the user's token (30 days) working. | When a user suspend or delete action is built: revoke the user's tokens and make the auth guard reject non-ACTIVE users. |
| S-06 | Low | No CORS configuration, so browsers on another origin are blocked. Fine for the mobile apps; a web client would fail. | If a web client is planned, add `config/cors.php` with an explicit list of origins. |
| S-07 | Low | The app sets no security headers (HSTS, `X-Content-Type-Options`, referrer policy). | Set them at the proxy or CDN. |
| S-08 | Low | The size limit on uploads is checked after the file has been received. | Set `client_max_body_size`, `upload_max_filesize` and `post_max_size` to the largest collection limit plus a margin. The new general limit bounds request counts. |
| S-09 | Low | Passwords need 8 characters with letters and numbers; there is no check against known leaked passwords. | Consider `Password::uncompromised()` in production (it calls the Have I Been Pwned range API). |

## Checked and fine

- Tokens: 30-day expiry for users, 8 hours for staff, stored hashed; password reset signs out every session, password change keeps only the current one.
- Login: same error for unknown email, wrong password and staff accounts, and the hash is checked even when there is no user, so response time does not reveal which emails exist.
- One-time codes: six random digits from `random_int`, stored as an HMAC (not the code), expire after 10 minutes, five wrong guesses lock the code, issuing a new code cancels the old one.
- Uploads: the type is detected from the file's content (never the client's header or extension), only JPEG, PNG, WebP and PDF are allowed (no SVG or HTML), stored under a server-made name, private files only through a 5 minute signed link and only to someone allowed to see the owner record (everyone else gets "not found").
- Webhooks: HMAC-SHA512 over the raw body compared with `hash_equals`; events stored raw and immutable; a repeated event is answered without being processed twice; the payload alone is never trusted: payments and transfers are confirmed with the gateway, and an event for another gateway than the payment's is ignored.
- Secrets and logging: all secrets come from the environment; the example file holds placeholders; request bodies and webhook payloads are never logged; the error tracker scrubs sensitive fields; `APP_DEBUG` defaults to off and the API docs are off in production.
- No outbound request is made to an address supplied by a user.

## Deployment checklist from this review

`APP_ENV=production`, `APP_DEBUG=false`, `PAYMENTS_COLLECTION_DRIVER=paystack`, `PAYMENTS_PAYOUT_DRIVER=paystack`, `PAYSTACK_SECRET_KEY` set,
`TRUSTED_PROXIES` set, `MEDIA_PRIVATE_DISK=s3`, request body limits at the web server.

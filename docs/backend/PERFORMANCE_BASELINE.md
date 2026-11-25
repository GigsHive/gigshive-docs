# Performance baseline and index review (GH-061)

Status: first baseline, taken 25 November 2026 on the code as of PR #67. Owner: Backend B. Re-run it before launch and
after any change to a list query (tools are in the backend repo under `tools/perf/`).

## How it was measured

- Database: MariaDB 10.11 (MySQL 8 was not available in the build sandbox). The optimizer is close to MySQL 8 but not
  identical, so read plans as a strong guide and repeat the `EXPLAIN` run on the staging MySQL before go-live.
- Data: 30,000 profiles (15,000 workers with wallets and bank accounts), 150,000 jobs (about 56,000 open), 400,000
  proposals, 40,000 contracts with payments and escrow holds, 800,000 ledger entries, 300,000 notifications, 30,000
  payouts. Random but realistic spread of statuses, states and budgets. Foreign-key checks were off while loading.
- Method: the real API and scheduled commands were run through the application against that data (one request at a
  time, warm buffer pool, no network) with every SQL statement captured. Each distinct `SELECT` was then run through
  `EXPLAIN`. Times are therefore database plus application time for one request, not network time.

## Result

| Request or command | Before | After | Queries before | Queries after |
|---|---|---|---|---|
| `GET /jobs` (discovery, newest) | 356 ms | 39 ms | 3 | 3 |
| `GET /jobs?category_id&state` | 23 ms | 20 ms | 5 | 5 |
| `GET /jobs` budget range, sorted by budget | 348 ms | 189 ms | 3 | 3 |
| `GET /jobs?q=logo design` (full-text) | 5 ms | 3 ms | 3 | 3 |
| `GET /jobs?q=ui` (short term, LIKE) | 400 ms | 195 ms | 3 | 3 |
| `GET /contracts` (page of 20) | 15 ms | 9 ms | 36 to 48 | 7 to 14 |
| `GET /workers?state` | 27 ms | 14 ms | 3 | 3 |
| `GET /admin/jobs` | 205 ms | 15 ms | 6 | 6 |
| `GET /admin/contracts` | 69 ms | 11 ms | 7 | 7 |
| `GET /admin/payments` | 44 ms | 9 ms | 6 | 6 |
| `GET /admin/payouts` (and filters) | 8 to 19 ms | 6 to 10 ms | 7 to 8 | 7 to 8 |
| `contracts:auto-release` (200 due contracts) | 1,842 ms | 806 ms | 2,851 | 1,651 |
| Everything else (wallet, statement, payouts, notifications, proposals, admin refunds, profiles, audit, webhook events) | under 30 ms | under 15 ms | | |

Every endpoint is now under 200 ms on this data; all but the two cases below are under 40 ms.

## What was found and fixed

1. **Job discovery and the admin job list sorted every match.** `WHERE status = ? ORDER BY published_at DESC` had no
   index that served the ordering, so the database sorted about 73,000 rows per request, and the page total scanned
   the whole table. Added `(status, published_at)`, `(status, budget_min_kobo)`, `(status, location_state,
   published_at)` and a covering `(status, expires_at, deleted_at)` for the total. The tie-breaker after the main sort
   is now `id` in the same direction as the sort (it was always ascending), so the index can give the order directly.
2. **Unfiltered admin lists sorted the whole table:** payments, contracts and payouts, newest first. Added an index on
   `initiated_at`, `created_at` and `requested_at`.
3. **Payout queue and job.** Added `(status, approved_at, requested_at)` and `(status, updated_at)` for the approval
   queue, the sending job and the reconcile pass.
4. **Worker search and the staff review queue** scanned all profiles. Added `(profile_type, status, state)` and
   `(status, submitted_at)`.
5. **Platform wallet lookup** (one per escrow release) scanned every wallet. Added `(wallet_type, currency)`. Together
   with the fix below this halved the cost of `contracts:auto-release`.
6. **N+1 on `GET /contracts`:** one profile lookup per contract (23 for a page of 20). The list now looks up every name
   once and works out the user's role from the profile ids it already has. A page costs a fixed 7 queries (14 for a
   user who is both client and worker); a test guards against it coming back.

## Left as it is (decisions for the owner)

- **Short search terms.** Terms under 3 characters cannot use the full-text index and fall back to
  `LIKE '%term%'`, which scans every open job (195 ms at 150,000 jobs; expect about 1.3 s at 1,000,000). Options: require
  at least 3 characters for `q`, or search the title by prefix only for short terms.
- **Budget filter and page totals.** The range filter cannot use an index and the total (`COUNT(*)`) reads about 70,000
  index entries (189 ms). Fine at launch size. If it grows, cache the total for a few seconds or stop returning exact
  totals past a few pages.
- **Scheduled jobs make many small queries:** `contracts:auto-release` runs about 8 queries per contract, and
  `payouts:process` about 17 per payout. That is expected (each money move runs in its own transaction with locks, on
  purpose) and cheap, but keep the per-run limits (200 and 50) in place.
- **Not measured:** concurrent load, network time, real MySQL 8 plans, and the proposals list for a client with very
  many applications. Repeat on staging with the provider sandboxes (GH-062).

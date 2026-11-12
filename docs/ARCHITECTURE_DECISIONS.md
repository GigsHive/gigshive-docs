# GigsHive Architecture Decisions

**Status: Accepted** · Decided by the engineering lead, November 2026 · Applies to Frontend v1.1 and Backend v1.1 docs.

These decisions are final for the MVP. Change one only by editing this file in a pull request. Business values (fees, windows, limits) are configuration, so changing them never needs a code change.

## 1. Product model

| # | Decision |
|---|---|
| D1 | A job application is a **proposal on an APPLICATION-mode job**, submitted with the worker profile. No applicant login, profile type, organization or vacancy entity. Employer vacancies and candidate CVs are Later. |
| D2 | One login. A user may hold a client and a worker profile; the UI has a profile switcher. Suspension is per profile. |
| D3 | Clients need no KYC and no review: ACTIVE once the email is verified. Workers submit BVN or NIN plus an ID document and are reviewed by staff before ACTIVE. |
| D4 | Jobs publish immediately (no pre-moderation). Staff remove after publication. A configuration switch can turn pre-moderation on. |

## 2. Backend

| # | Decision |
|---|---|
| D5 | Laravel modular monolith, PHP and Laravel pinned in `composer.lock`, MySQL 8, Redis (cache, queues, locks), Sanctum bearer tokens, spatie/laravel-permission, Horizon, Pest, Pint, Larastan, Docker. |
| D6 | REST, JSON, URI-versioned `/api/v1`. Envelope `{ data, meta }` and `{ error: { code, message, details, request_id } }`. Cursor pagination (page numbers allowed for admin). |
| D7 | **Contract first.** The backend generates the OpenAPI 3 document from code and publishes it in CI on every merge. It is the only source of truth for shapes. Error codes are part of the contract and never change within `v1`. |
| D8 | Money is integer kobo everywhere. Fees are computed once at contract creation and snapshotted (BR-25). The ledger is append-only. |
| D9 | Payment success comes only from a verified webhook or server-side verification (BR-30). Paystack is the first provider behind `PaymentGatewayInterface`; a fake gateway is used in local, CI and staging until sandbox keys are live. |
| D10 | Idempotency-Key is required on fund, payout and staff refund. The same key and body returns the stored result; a different body returns 409. |
| D11 | KYC, SMS, email and storage are provider interfaces. Fakes ship first: a fake KYC provider with a manual staff review path, log-driver SMS and email locally, S3-compatible storage with private buckets and signed URLs. |
| D12 | Unpriced applications: `POST /proposals/{id}/accept` takes `agreed_amount_kobo`, required when the proposal has no amount and within the job's limits. It becomes the contract amount. |
| D13 | Application limits: 5 screening questions, 2,000 characters per answer, 5 files of 10 MB (PDF, DOC, DOCX, PNG, JPG, WebP), 5 portfolio samples. No SHORTLISTED status in the MVP. |
| D14 | Business planning values (configuration): worker fee 10 percent, client fee 0 percent, half-up rounding, review window 7 days, 2 revisions, auto-release at window end. Refund: full escrow refund if cancelled before any deliverable; client fee non-refundable once ACTIVE. Payouts automatic below NGN 500,000; staff approval above that and for a new bank account's first payout. |
| D15 | Environments: local, CI, staging (provider sandbox), production. Trunk-based on `main`, protected, one approving review, Conventional Commits, tags `vMAJOR.MINOR.PATCH`. |

## 3. Frontend

| # | Decision |
|---|---|
| D16 | Two Next.js apps (App Router) in one pnpm and Turborepo monorepo: `apps/web` (marketplace) and `apps/admin` (staff console), deployed separately on separate domains. TypeScript strict. Node 24 LTS, React 19, current stable Next.js at kickoff. |
| D17 | Server-held session. Each app keeps the Sanctum token on the server and sets an HttpOnly, Secure, SameSite=Lax cookie. Marketplace: 7 days idle, 30 absolute. Console: 30 minutes idle, 8 hours absolute, mandatory OTP. No client refresh; a 401 returns to login with the destination restored. |
| D18 | Types are generated from the OpenAPI document into `packages/api-client` and never hand-edited. Until an endpoint exists, the frontend develops against mocks of the shapes in the Data and State Design. |
| D19 | TanStack Query for server state, Zod and React Hook Form for forms, Tailwind with headless primitives, WCAG 2.1 AA. Restricted data (identity numbers, account numbers, OTPs, signed URLs) is memory only and never logged. |
| D20 | English only at launch, with all copy externalised. Cookieless page-level analytics, no session replay. Sentry with a scrubbing filter. |
| D21 | Budgets: LCP at most 2.5 s, INP at most 200 ms, CLS at most 0.1, first-load JS at most 170 KB gzipped on public pages. Coverage: 100 percent branches for money, state machines and availableActions; 80 percent shared packages; 70 percent features. |

## 4. How the two teams work together

| # | Decision |
|---|---|
| D22 | Docs and code stay aligned through the OpenAPI document. A frontend need that is not in it is raised as a numbered request (Data and State Design, Appendix C.2). The backend answers each request in the next sprint or the frontend keeps the mock. |
| D23 | The first request batch is **R1 to R14** (own jobs and proposals lists, own profile read, verification list, bank lookup, accept with agreed price, signed-URL endpoint, public config, phone verification, console endpoints, error codes). The backend schedules them with the slice that needs them (tasks GH-075 to GH-078 plus the console endpoints in Slice J). |
| D24 | Slice order is the same on both sides: 0, A, B, C, D, E, F and G in parallel, H, I, J, K. A frontend slice is accepted only against its backend counterpart on staging. |
| D25 | Docs live in `docs/`. A change to scope or a rule starts as a pull request to the relevant doc and this file, then code follows. |

## Start here

**Backend, Slice 0 and A:** repo and Docker setup, CI with style, static analysis, tests and OpenAPI publishing; shared kernel (envelope, errors, ULIDs, money); Identity (register, OTP, login, `/me` with abilities and permissions); staff RBAC and audit log.

**Frontend, Slice 0 and A:** monorepo and CI, both app shells, design tokens and base components, generated API client and mocks, session proxy, register, OTP, login, reset, session bootstrap, profile switcher, staff login with OTP.

**Both, week 1:** agree the OpenAPI skeleton for `/auth/*` and `/me`, then each side builds against it.

# 16. UI Screen Inventory & Route Map - Catalyst Platform

## 1. Overview

This document is the **frontend build checklist** — every screen, its URL route, access guard, and primary components. Every page listed here must be designed and coded. Nothing ships without it.

---

## 2. Public (Unauthenticated) Routes

| Screen Name | Route URL | Description | Guard |
| :--- | :--- | :--- | :--- |
| **Landing / Homepage** | `/` | Hero, How It Works, Pricing, Testimonials, CTA | Public |
| **How It Works** | `/how-it-works` | Step-by-step visual explainer for both roles | Public |
| **Pricing Plans** | `/pricing` | Subscription tier comparison table | Public |
| **Browse Jobs** | `/jobs` | Paginated public job listings with filters | Public |
| **Job Detail** | `/jobs/{slug}` | Full job post view, proposal count, client info | Public |
| **Creator Directory** | `/creators` | Browse verified creators by category, skills | Public |
| **Creator Public Profile** | `/creators/{username}` | Creator's public profile, portfolio, stats | Public |
| **Login** | `/login` | Email/password login + Google OAuth | Guest only |
| **Register** | `/register` | Role selection + sign-up form | Guest only |
| **Forgot Password** | `/forgot-password` | Password reset request form | Guest only |
| **Reset Password** | `/reset-password/{token}` | New password form | Guest only |
| **Email Verification** | `/email/verify/{id}/{hash}` | Auto-redirect after email link click | Guest only |
| **Terms of Service** | `/terms` | Platform legal terms | Public |
| **Privacy Policy** | `/privacy` | Data privacy & NDPR policy | Public |
| **Community Guidelines** | `/guidelines` | Allowed content & banned job types | Public |

---

## 3. Onboarding Routes (Authenticated, Incomplete Profile)

| Screen Name | Route URL | Description | Guard |
| :--- | :--- | :--- | :--- |
| **KYC Verification** | `/onboarding/verify-identity` | BVN/NIN entry form + real-time check | Auth + Unverified |
| **Profile Setup** | `/onboarding/setup-profile` | Photo, title, bio, skills, location | Auth + Verified |
| **Portfolio Upload** | `/onboarding/portfolio` | Upload up to 3 portfolio samples | Auth + Profile Set |
| **Choose Subscription** | `/onboarding/subscribe` | Plan selection cards + Paystack checkout | Auth + Creator |

---

## 4. Creator Dashboard Routes (Authenticated Creator)

| Screen Name | Route URL | Description | Guard |
| :--- | :--- | :--- | :--- |
| **Creator Dashboard** | `/dashboard` | Overview: connects, active contracts, earnings, notifications | Auth + Creator |
| **Browse Jobs** | `/dashboard/jobs` | Filtered job feed with apply button | Auth + Creator + Active Sub |
| **Job Detail (Applied)** | `/dashboard/jobs/{slug}` | Full job view + proposal submission form | Auth + Creator + Active Sub |
| **My Proposals** | `/dashboard/proposals` | All submitted proposals + status | Auth + Creator |
| **My Contracts** | `/dashboard/contracts` | Active, completed, disputed contracts | Auth + Creator |
| **Contract Detail** | `/dashboard/contracts/{id}` | Contract overview, deliverables, timer, chat | Auth + Creator |
| **Submit Deliverables** | `/dashboard/contracts/{id}/submit` | File upload + notes submission form | Auth + Creator |
| **My Profile (Edit)** | `/dashboard/profile` | Edit all profile sections | Auth + Creator |
| **Portfolio Manager** | `/dashboard/portfolio` | Add / edit / remove portfolio items | Auth + Creator |
| **Wallet & Earnings** | `/dashboard/wallet` | Balance, pending escrow, payout history | Auth + Creator |
| **Withdraw Funds** | `/dashboard/wallet/withdraw` | Bank account entry + transfer request | Auth + Creator + Verified |
| **Subscription** | `/dashboard/subscription` | Current plan, billing date, upgrade/cancel | Auth + Creator |
| **Notifications** | `/dashboard/notifications` | All notifications with read/unread state | Auth |
| **Messages** | `/dashboard/messages` | All conversations list | Auth |
| **Message Thread** | `/dashboard/messages/{conversation_id}` | Single conversation thread with chat UI | Auth |
| **Settings** | `/dashboard/settings` | Email, password, 2FA, notification preferences | Auth |

---

## 5. Client (Company) Dashboard Routes (Authenticated Client)

| Screen Name | Route URL | Description | Guard |
| :--- | :--- | :--- | :--- |
| **Client Dashboard** | `/dashboard` | Overview: active jobs, proposals received, escrow summary | Auth + Client |
| **Post a Job** | `/dashboard/jobs/create` | Job post creation form | Auth + Client + Verified |
| **My Jobs** | `/dashboard/jobs` | All job posts: draft, open, in-progress, completed | Auth + Client |
| **Job Post Edit** | `/dashboard/jobs/{id}/edit` | Edit an existing job post | Auth + Client |
| **View Job Proposals** | `/dashboard/jobs/{id}/proposals` | All proposals received for a job | Auth + Client |
| **Proposal Detail** | `/dashboard/jobs/{id}/proposals/{proposal_id}` | Single proposal view + accept/reject action | Auth + Client |
| **My Contracts** | `/dashboard/contracts` | Active, completed, disputed contracts | Auth + Client |
| **Contract Detail** | `/dashboard/contracts/{id}` | Contract overview, deliverables review, timer, chat | Auth + Client |
| **Review Submission** | `/dashboard/contracts/{id}/review` | Approve / request revision / dispute | Auth + Client |
| **Fund Escrow** | `/dashboard/contracts/{id}/fund` | Paystack checkout for escrow deposit | Auth + Client |
| **Messages** | `/dashboard/messages` | All conversations | Auth |
| **Message Thread** | `/dashboard/messages/{conversation_id}` | Single chat thread | Auth |
| **Company Profile (Edit)** | `/dashboard/company-profile` | Edit company info, CAC, logo, description | Auth + Client |
| **Notifications** | `/dashboard/notifications` | All notifications | Auth |
| **Settings** | `/dashboard/settings` | Account settings | Auth |

---

## 6. Admin Panel Routes (`/admin`)

| Screen Name | Route URL | Description | Guard |
| :--- | :--- | :--- | :--- |
| **Admin Login** | `/admin/login` | Admin-only login screen | Admin Guest |
| **Admin Dashboard** | `/admin/dashboard` | Platform KPIs overview | Admin Auth |
| **User Management** | `/admin/users` | Searchable user table | Admin Auth |
| **User Detail** | `/admin/users/{id}` | Full user profile & actions | Admin Auth |
| **KYC Queue** | `/admin/kyc` | Pending verification approvals | Moderator+ |
| **KYC Review** | `/admin/kyc/{user_id}` | Individual KYC review + ruling | Moderator+ |
| **Escrow Vault** | `/admin/escrow` | All active escrow vaults | Finance+ |
| **Dispute Queue** | `/admin/disputes` | Open disputes sorted by priority | Moderator+ |
| **Dispute Detail** | `/admin/disputes/{id}` | Full dispute review + ruling panel | Moderator+ |
| **Job Moderation** | `/admin/jobs` | Flagged or pending approval job posts | Moderator+ |
| **Subscription Revenue** | `/admin/revenue` | MRR, churn, plan breakdown | Finance+ |
| **Platform Settings** | `/admin/settings` | Platform config key-value pairs | Super Admin |
| **Audit Log** | `/admin/audit-log` | All admin actions history | Super Admin |

---

## 7. Component Inventory Per Key Screen

### `Contract Detail` (Most Complex Screen)
```
ContractDetail.vue
├── ContractHeader.vue          (Job title, client/creator info, status badge)
├── EscrowStatusCard.vue        (Amount locked, status, escrow state badge)
├── ReviewTimerCountdown.vue    (Real-time 120hr countdown clock display)
├── DeliverablesList.vue        (Submitted files / links from creator)
├── ContractTimeline.vue        (State history: created, funded, submitted, etc.)
├── RevisionHistory.vue         (List of revision requests and notes)
├── ActionButtons.vue           (Approve / Request Revision / Dispute)
└── ChatPanel.vue               (Inline in-app chat thread)
```

### Total Screen Count Summary:
- **Public**: 14 screens
- **Onboarding**: 4 screens
- **Creator Dashboard**: 16 screens
- **Client Dashboard**: 14 screens
- **Admin Panel**: 13 screens
- **TOTAL**: **61 screens**

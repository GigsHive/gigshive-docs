# 14. MVP Feature Scope vs Phase 2 Roadmap - Catalyst Platform

## 1. MVP Philosophy

The goal of MVP is to launch with the **minimum viable set of features** that delivers the complete core value loop end-to-end:

> **Post Job → Submit Proposal → Fund Escrow → Work → Submit Deliverable → Review → Payout**

Everything outside this loop is Phase 2.

---

## 2. MVP Feature Scope (Day 1 Launch)

### ✅ Authentication & KYC
- [x] Email/Password Registration & Login
- [x] Google OAuth (Optional shortcut)
- [x] Email verification
- [x] Mandatory BVN/NIN verification via Paystack Identity API
- [x] Unverified account restrictions and public visibility gate

### ✅ Subscriptions & Connects
- [x] 3 Subscription Plans: Starter, Pro, Agency (Monthly + Annual)
- [x] Paystack card tokenization & recurring billing
- [x] Connects deduction on proposal submission
- [x] Low connects in-app warning

### ✅ Creator Profiles
- [x] Photo, title, bio, skills, subcategory selection
- [x] Portfolio upload (up to 3 samples at launch)
- [x] Verified badge display
- [x] Subscription tier badge (Pro / Agency)

### ✅ Job Posting (Client)
- [x] Create job post: title, description, budget, job type (Fixed / Milestone), review window, required skills
- [x] Attach requirement files (PDF, images)
- [x] Job publish / draft / close actions
- [x] Featured job listing add-on (₦5,000)

### ✅ Proposals & Hiring
- [x] Browse & filter jobs (category, budget, skill, client verification)
- [x] Submit proposal with cover letter, bid amount, timeline
- [x] Client reviews proposals, shortlists, accepts one
- [x] Rejected proposals notification

### ✅ Contracts & Escrow
- [x] Contract creation on proposal acceptance
- [x] Escrow funding via Paystack (cards, virtual bank transfer, USSD)
- [x] Webhook real-time escrow status update
- [x] Extended review window add-on (₦3,000)
- [x] Extra revision round add-on (₦2,500)

### ✅ Work Submission & Review Timer
- [x] Creator submits deliverables (files + links + notes)
- [x] 5-day review timer countdown on both dashboards
- [x] 24-hour reminder SMS/email to client
- [x] Manual client approval → funds release
- [x] Auto-approval on timer expiry (cPanel Cron job)
- [x] Client revision request (up to 2 free rounds)

### ✅ Dispute System
- [x] Raise dispute button (freezes escrow)
- [x] Admin arbitration queue
- [x] Admin ruling: full release / full refund / split
- [x] Both parties notified of ruling

### ✅ Wallet & Payouts
- [x] Creator Available Wallet with pending escrow view
- [x] Bank account name inquiry (NIBSS/Paystack resolve)
- [x] Instant NGN bank transfer via Paystack Transfers API

### ✅ In-App Messaging
- [x] Conversation per job/contract
- [x] File & image sharing in chat
- [x] System event messages in thread (escrow funded, revision requested, etc.)
- [x] Unread message badge counter

### ✅ Notifications
- [x] In-app notification bell
- [x] Email notifications (all key events)
- [x] SMS via Termii for critical financial events

### ✅ Admin Panel
- [x] KYC review queue (approve/reject)
- [x] User management (suspend/verify/credits)
- [x] Dispute arbitration panel
- [x] Escrow vault financial overview
- [x] Platform config settings

---

## 3. Phase 2 Feature Roadmap (Post-MVP)

### 🔵 Phase 2A — Creator Experience Enhancements (Month 2–3)
- [ ] Agency sub-accounts (team seats, up to 5 members under Agency plan)
- [ ] Extended portfolio (up to 20 portfolio items with detailed case studies)
- [ ] Creator skill verification tests / badges (prove you know what you claim)
- [ ] Profile view analytics (how many clients viewed your profile)
- [ ] Proposal templates (save and reuse cover letter templates)

### 🔵 Phase 2B — Client Power Tools (Month 3–4)
- [ ] Private job posts (invite-only, not publicly listed)
- [ ] Job post templates for repeat briefs
- [ ] Client talent shortlisting boards (Kanban-style)
- [ ] Multiple milestone escrow releases per contract
- [ ] Contract extension requests

### 🔵 Phase 2C — Trust & Discovery (Month 4–5)
- [ ] Creator star rating & public review system (clients rate after contract)
- [ ] Top Rated Creator badge (auto-awarded at 4.8+ average, 5+ contracts)
- [ ] Recommended Creators algorithm (based on skill match + rating + response time)
- [ ] Category-level leaderboards

### 🔵 Phase 2D — Financial & Platform Scaling (Month 5–6)
- [ ] Flutterwave as secondary payment fallback
- [ ] NGN wallet-to-wallet payments (internal transfers between platform users)
- [ ] Invoice generation (PDF invoice for every completed contract)
- [ ] Annual earnings report PDF export for creators
- [ ] Platform revenue analytics dashboard upgrade

### 🔵 Phase 2E — Mobile App (Month 6–9)
- [ ] React Native or Flutter mobile app (iOS + Android)
- [ ] Push notifications via Firebase Cloud Messaging
- [ ] Mobile-first chat with voice note support
- [ ] Biometric login (Face ID / Fingerprint)

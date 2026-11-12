# 18. Email Template Inventory - Catalyst Platform

## 1. Overview

All transactional emails follow a consistent **Catalyst Branded Email Layout** — Indigo header with logo, clean white body, Emerald CTA button, and a slim footer with unsubscribe/legal links.

**From address**: `notifications@catalyst.ng`
**Reply-to**: `support@catalyst.ng`
**Send via**: Laravel Mailable + cPanel SMTP / Resend API (if upgraded)

---

## 2. Template Layout Anatomy

```
┌────────────────────────────────────────┐
│  [Catalyst Logo]     catalyst.ng       │  ← Indigo header (#4F46E5)
├────────────────────────────────────────┤
│                                        │
│  Hi {First Name},                      │
│                                        │
│  [Subject-Specific Body Copy]          │
│                                        │
│  [Primary CTA Button — Emerald]        │  ← #10B981 button
│                                        │
│  Warm regards,                         │
│  The Catalyst Team                     │
│                                        │
├────────────────────────────────────────┤
│  © 2025 Catalyst • Nigeria             │  ← Slim dark footer
│  [Unsubscribe] [Privacy] [Terms]       │
└────────────────────────────────────────┘
```

---

## 3. Email Template Inventory

### AUTH-001: Welcome Email

- **Trigger**: Successful account registration
- **Subject**: `Welcome to Catalyst, {first_name} 🚀 Let's get you set up`
- **Body**:
  > Hi {first_name}, welcome to Catalyst — Nigeria's first marketplace where creators keep 100% of their earnings. Your account is almost ready. Complete your identity verification to unlock your public profile and start applying for work.
  >
- **CTA**: `Verify My Identity →` (links to `/onboarding/verify-identity`)

---

### AUTH-002: Email Verification

- **Trigger**: After registration, email confirmation request
- **Subject**: `Confirm your email address to activate your Catalyst account`
- **Body**:
  > Click the button below to confirm your email. This link expires in 60 minutes.
  >
- **CTA**: `Confirm Email Address →`

---

### AUTH-003: Password Reset

- **Trigger**: Forgot password request
- **Subject**: `Reset your Catalyst password`
- **Body**:
  > We received a request to reset your password. Click below to set a new one. This link expires in 30 minutes. If you did not make this request, ignore this email.
  >
- **CTA**: `Reset My Password →`

---

### KYC-001: Identity Verification Approved

- **Trigger**: BVN/NIN verified (automated or admin manual approval)
- **Subject**: `✅ Your identity has been verified on Catalyst`
- **Body**:
  > Great news, {first_name}! Your identity has been verified. Your profile is now public and visible to companies. Choose a subscription plan to start submitting proposals and earning with 0% deductions.
  >
- **CTA**: `Choose My Plan →` (links to `/onboarding/subscribe`)

---

### KYC-002: Identity Verification Rejected

- **Trigger**: Admin rejects KYC or BVN mismatch
- **Subject**: `Action Required: Identity verification issue on your Catalyst account`
- **Body**:
  > Hi {first_name}, we were unable to verify your identity. Reason: {rejection_reason}. Please update your details and try again, or contact our support team if you believe this is an error.
  >
- **CTA**: `Try Again →`

---

### SUB-001: Subscription Activated

- **Trigger**: First successful subscription payment
- **Subject**: `🎉 You're subscribed! {plan_name} plan is now active`
- **Body**:
  > Your {plan_name} plan is active. You have {connects_count} proposal connects ready to use. Browse open jobs and start applying. Remember — every naira you earn is 100% yours.
  >
- **CTA**: `Browse Open Jobs →`

---

### SUB-002: Subscription Renewal Successful

- **Trigger**: Monthly/annual auto-renewal charged
- **Subject**: `Catalyst subscription renewed — {connects_count} new connects added`
- **Body**:
  > Your {plan_name} subscription has been successfully renewed. ₦{amount} was charged to your card ending in {last4}. Your {connects_count} connects are ready for this month.
  >
- **CTA**: `View Dashboard →`

---

### SUB-003: Subscription Renewal Failed

- **Trigger**: Card charge fails on renewal attempt
- **Subject**: `⚠️ Action needed — Your Catalyst subscription renewal failed`
- **Body**:
  > We were unable to renew your {plan_name} subscription. Your proposal access will be restricted in 48 hours if payment is not updated. Please update your payment method to avoid interruption.
  >
- **CTA**: `Update Payment Method →`

---

### JOB-001: New Proposal Received (Client)

- **Trigger**: Creator submits a proposal on client's job
- **Subject**: `New proposal on "{job_title}" — {creator_name} applied`
- **Body**:
  > {creator_name} has submitted a proposal on your job "{job_title}". Bid amount: ₦{bid_amount}. Delivery: {estimated_days} days. Review their proposal and portfolio to decide if they're the right fit.
  >
- **CTA**: `Review Proposal →`

---

### JOB-002: Proposal Accepted (Creator)

- **Trigger**: Client accepts creator's proposal
- **Subject**: `🎉 Your proposal was accepted — "{job_title}"`
- **Body**:
  > Great news! {company_name} has accepted your proposal for "{job_title}". The contract has been created. Work begins once the client funds the escrow vault. You will be notified as soon as funds are locked.
  >
- **CTA**: `View Contract →`

---

### ESCROW-001: Escrow Funded — Work Can Begin (Creator)

- **Trigger**: Paystack webhook confirms escrow payment
- **Subject**: `💰 Escrow funded — You can begin work on "{job_title}"`
- **Body**:
  > {company_name} has deposited ₦{amount} into the Catalyst escrow vault for your contract "{job_title}". Funds are securely locked and will be released to your wallet once the work is reviewed and approved. You may begin work now.
  >
- **CTA**: `Open Contract →`

---

### ESCROW-002: Work Submitted — Review Window Started (Client)

- **Trigger**: Creator submits deliverables
- **Subject**: `📦 {creator_name} has submitted work — You have 5 days to review`
- **Body**:
  > {creator_name} has submitted their deliverables for "{job_title}". You have 5 days (until {review_deadline}) to review the work and approve it or request revisions. If you take no action, funds will be automatically released to the creator on {review_deadline}.
  >
- **CTA**: `Review Submitted Work →`

---

### ESCROW-003: Review Timer Reminder — 24 Hours Left (Client)

- **Trigger**: 24 hours before review deadline (cron job)
- **Subject**: `⏰ Last chance to review — 24 hours left on "{job_title}"`
- **Body**:
  > Reminder: You have less than 24 hours to review the submitted work for "{job_title}". If no action is taken by {review_deadline}, the ₦{amount} escrow will be automatically released to {creator_name}.
  >
- **CTA**: `Review Now →`

---

### ESCROW-004: Funds Released to Wallet (Creator)

- **Trigger**: Approval (manual or auto) releases escrow to creator wallet
- **Subject**: `✅ ₦{amount} has been released to your Catalyst wallet`
- **Body**:
  > Your payment of ₦{amount} for "{job_title}" has been released to your Catalyst wallet. Your available balance is now ₦{new_balance}. You can withdraw to your Nigerian bank account anytime.
  >
- **CTA**: `Withdraw to My Bank →`

---

### PAYOUT-001: Payout Successful (Creator)

- **Trigger**: Paystack transfer to creator's bank succeeds
- **Subject**: `💸 ₦{amount} sent to {bank_name} — {account_name}`
- **Body**:
  > Your withdrawal of ₦{amount} has been successfully sent to {account_name} at {bank_name} (account ending {last4}). Most transfers arrive within 10–60 seconds depending on your bank.
  >
- **CTA**: `View Wallet →`

---

### PAYOUT-002: Payout Failed (Creator)

- **Trigger**: Paystack transfer fails or is returned
- **Subject**: `⚠️ Payout of ₦{amount} failed — Action required`
- **Body**:
  > Your withdrawal of ₦{amount} to {bank_name} could not be completed. Reason: {gateway_reason}. The funds have been returned to your Catalyst wallet. Please verify your bank account details and try again.
  >
- **CTA**: `Update Bank Account →`

---

### DISPUTE-001: Dispute Opened (Both Parties + Admin)

- **Trigger**: Either party raises a dispute
- **Subject**: `⚖️ Dispute opened on contract "{job_title}" — Ref #{dispute_id}`
- **Body**:
  > A dispute has been raised on the contract "{job_title}". The ₦{amount} escrow vault has been frozen. Our team will review the contract details, chat history, and submitted work within 48–72 hours. Please avoid any external communication about this matter.
  >
- **CTA**: `View Dispute →`

---

### DISPUTE-002: Dispute Resolved (Both Parties)

- **Trigger**: Admin rules on dispute
- **Subject**: `⚖️ Dispute resolved — Contract "{job_title}" (Ref #{dispute_id})`
- **Body**:
  > Our team has reviewed the dispute for "{job_title}" and has reached a ruling. {ruling_summary}. The funds have been distributed accordingly. If you have questions, contact our support team.
  >
- **CTA**: `View Ruling →`

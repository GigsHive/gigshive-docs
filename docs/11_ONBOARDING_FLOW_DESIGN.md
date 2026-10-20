# 11. Onboarding Flow Design - Catalyst Platform

## 1. Overview

Onboarding is the first impression. Every step must be intentional, fast, and confidence-building. A user who does not complete onboarding is a lost user. Catalyst uses a **Progressive Onboarding Gate System** — users unlock platform access as they complete each required step.

---

## 2. Creator Onboarding Flow

### Step 1: Registration
- Input: First name, last name, email, password.
- OAuth option: Continue with Google.
- Account type selection: **"I want to work"** (Creator) / **"I want to hire"** (Client).
- Email verification link sent immediately.

### Step 2: Email Confirmation
- User clicks link in email → redirected to Step 3.
- If no email received: Resend button with 60-second cooldown.

### Step 3: Mandatory Identity Verification (BVN/NIN)
- **Why this is here**: Users cannot explore jobs without verification. Explained clearly with trust copy: *"We verify your identity to protect everyone on Catalyst."*
- Input fields: BVN or NIN number, Date of Birth.
- API call to Paystack/SmileID in real-time.
- Outcome A: Verified → Profile marked `VERIFIED`, proceed to Step 4.
- Outcome B: Name mismatch > 15% → Flag for Admin manual review. Account is readable but restricted with `PENDING_VERIFICATION` banner.
- Outcome C: Blacklisted BVN → Account suspended.

### Step 4: Profile Setup
- Upload profile photo.
- Professional title (e.g. "Brand Designer", "Laravel Developer").
- Short bio (max 300 characters — keeps it punchy).
- Select primary category & up to 5 subcategories.
- Add top 10 skills from tags.
- Location (Nigerian State — default: Lagos).
- Set hourly/project rate in NGN (optional at this stage).

### Step 5: Portfolio Upload (Optional at Signup)
- Upload up to 3 portfolio samples (images, PDFs, or links).
- Skippable but shown with nudge: *"Profiles with portfolios get 3× more invites."*

### Step 6: Subscription Plan Selection
- Show 3 plans: Starter ₦2,500/mo | Pro ₦5,500/mo | Agency ₦14,000/mo.
- Annual billing highlighted: *"Save 2 months — pay for 10, get 12."*
- User selects plan → Paystack checkout opens.
- On successful payment → Subscription active, Connects credited.
- Free skippable tier: 0 connects, profile visible but cannot submit proposals (nudge bar always visible).

### Step 7: Dashboard Welcome
- First-time dashboard with empty state:
  - "Browse open jobs in your category."
  - "Complete your profile (progress bar % shown)."
  - "You have X connects remaining."

---

## 3. Client (Company) Onboarding Flow

### Step 1: Registration
- Input: First name, last name, company name, work email, password.
- Account type: **"I want to hire"** selected.

### Step 2: Email Confirmation
- Same as Creator flow.

### Step 3: Company Verification
- Enter CAC Registration Number (optional for unregistered solo businesses).
- Without CAC: Account is active but tagged `UNVERIFIED CLIENT` — visible to creators but no verification badge.
- With CAC: Admin verifies CAC certificate → Company earns `VERIFIED BUSINESS` badge.
- Best practice: Encourage CAC verification via onboarding copy — creators trust verified clients more.

### Step 4: Company Profile Setup
- Company logo upload.
- Industry selection.
- Company size (Solo, 2-10, 11-50, 50+).
- Website URL (optional).
- Brief company description (max 500 characters).

### Step 5: Post First Job (Guided)
- After profile setup, prompt: *"Post your first job and start receiving proposals."*
- Guided job post form with inline tips on each field.
- Job saved as DRAFT until client is ready to publish.

### Step 6: Funding Walkthrough
- On first proposal acceptance → Trigger a brief escrow funding explainer modal:
  - *"Secure this contract by funding the escrow vault. The creator can't start until funds are locked."*
- Paystack checkout with full fee breakdown shown.

---

## 4. Onboarding Progress Bar Logic (UI States)

| Step | Creator Completion % | Gate Behavior |
| :--- | :---: | :--- |
| Email verified | 20% | Can browse jobs, cannot apply |
| Identity verified | 45% | Profile public, cannot apply without subscription |
| Profile complete | 65% | Can be discovered via search |
| Subscription active | 85% | Can submit proposals using connects |
| Portfolio added | 100% | Fully unlocked with priority search ranking |

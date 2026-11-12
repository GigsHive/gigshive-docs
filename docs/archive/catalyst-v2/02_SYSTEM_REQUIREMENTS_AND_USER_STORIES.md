# 02. System Requirements & User Stories - Catalyst Platform

## 1. User Roles & Access Hierarchy

Catalyst defines three primary user roles with strict verification gating:

1. **Creator (Freelancer / Individual / Agency)**
   - Registers and undergoes **immediate mandatory identity verification** (BVN / NIN lookup via Paystack/SmileID).
   - Unverified accounts are tagged with an **"UNVERIFIED"** status badge, hidden from search, and restricted from submitting proposals.
   - Subscribes to a Monthly or Annual plan (Starter ₦2,500/mo, Pro ₦5,500/mo, Agency ₦14,000/mo) to unlock proposal connects.
   - Executes work, communicates via **In-App Messaging System**, uploads deliverables, and tracks the 5-day review timer.
   - Withdraws 100% of earnings to Nigerian bank accounts with zero platform payout deductions.

2. **Company / Client (Employer / Organization)**
   - Registers and completes corporate identity check (CAC RC number validation for enterprise badge).
   - Unverified client profiles cannot publish active jobs.
   - Posts job listings (Fixed-Price or Milestone-Based). Option to pay for add-ons (Featured post ₦5,000, Extended review window ₦3,000).
   - Uses In-App Messaging to interview creators and agree on terms.
   - Funds Escrow Vault via Paystack/Flutterwave. Inspects deliverables, requests revisions (max 2 free rounds; extra rounds cost ₦2,500 each), or approves payout.

3. **Catalyst Platform Admin / Moderator**
   - Monitors platform analytics, escrow vaults, and revenue streams.
   - Oversees manual identity verification fallbacks and dispute arbitration.
   - Manages dispute resolution for contracts where revisions are exhausted or disputed.

---

## 2. Functional Requirements Breakdown

### Module 1: Immediate Mandatory Identity Verification (KYC)
- **FR-1.1**: Upon registration, user is redirected to mandatory verification flow (BVN/NIN lookup for creators, CAC RC lookup for companies).
- **FR-1.2**: Unverified profiles have status `UNVERIFIED_RESTRICTED`. They cannot be indexed in search, send proposals, or post jobs.
- **FR-1.3**: Automatic name matching: User registration name is compared against BVN bank record name using fuzzy string matching algorithm (>= 85% match required).

### Module 2: Tiered Subscription & Billing Engine
- **FR-2.1**: Plans available:
  - **Starter**: ₦2,500/month or ₦25,000/year (Save ₦5,000 - 2 Months Free) -> 20 Connects.
  - **Pro**: ₦5,500/month or ₦55,000/year (Save ₦11,000 - 2 Months Free) -> 50 Connects + Pro Badge.
  - **Agency**: ₦14,000/month or ₦140,000/year (Save ₦28,000 - 2 Months Free) -> 150 Connects + Team access.
- **FR-2.2**: Paystack card tokenization for automated monthly or annual recurring billing.
- **FR-2.3**: Hard restriction: Non-subscribed or expired accounts revert to `INACTIVE_SUBSCRIPTION` and cannot bid.

### Module 3: Escrow & Paid Feature Add-on System
- **FR-3.1**: Escrow Deposit Lock: 100% of job/milestone budget funded prior to work commencement.
- **FR-3.2**: Default 5-day (120-hour) review window upon deliverable submission.
- **FR-3.3**: Paid Feature Add-ons:
  - **Extended Review Window**: ₦3,000 fee for companies requiring 14 days inspection time.
  - **Extra Revision Round**: ₦2,500 fee per additional revision request beyond 2 standard rounds.
  - **Fast-Track Dispute Resolution**: ₦5,000 fee for 24-hour admin arbitration response guarantee.

### Module 4: Built-in In-App Messaging System
- **FR-4.1**: Direct messaging channel between Client and Creator once a proposal is submitted or contract initiated.
- **FR-4.2**: Rich text support, file attachment sharing (PDFs, images, zip files up to 25MB), and voice note/audio uploads.
- **FR-4.3**: Contract state integration: System status messages (Escrow funded, Work submitted, Revision requested) automatically injected into the chat timeline.
- **FR-4.4**: Security filter: Automated pattern detection flagging off-platform contact attempts (WhatsApp numbers, external emails) prior to escrow funding to prevent off-platform scamming.

### Module 5: Deliverable Submission & Automated 5-Day Review Timer
- **FR-5.1**: Creator submits deliverables (files, links, release notes).
- **FR-5.2**: System triggers 120-hour countdown visible on contract dashboard and chat interface.
- **FR-5.3**: Auto-Approval Action: At 00:00:00, if no client action is recorded, funds auto-release to Creator Available Wallet.

---

## 3. User Stories & Acceptance Criteria

### User Story 1: Immediate Account Verification
* **As a** newly registered Creator,
* **I want to** enter my BVN and Date of Birth right after signing up,
* **So that** my profile is verified, published, and granted access to subscribe and apply for jobs.
* **Acceptance Criteria**:
  - Unverified creators see a top banner: "Account Unverified - Your profile is private."
  - BVN inquiry confirms name match.
  - Profile badge updates instantly to "VERIFIED CREATOR". Profile becomes publicly viewable.

### User Story 2: In-App Messaging & Proposal Discussion
* **As a** Hiring Manager (Company),
* **I want to** message a creator directly on Catalyst after reviewing their proposal,
* **So that** we can align on project requirements before I fund escrow.
* **Acceptance Criteria**:
  - Clicking "Message Creator" opens a dedicated chat conversation.
  - System blocks attempts to post phone numbers/external links before escrow is locked.
  - Both parties receive real-time notifications of new chat messages.

### User Story 3: Paid Add-on for Extended Review
* **As an** Enterprise Client posting a complex software audit job,
* **I want to** purchase the ₦3,000 Extended Review Window add-on,
* **So that** our QA team has 14 days instead of 5 days to inspect the deliverable before escrow auto-releases.
* **Acceptance Criteria**:
  - Client selects "Extended 14-Day Review (₦3,000)" during job creation or contract setup.
  - Total escrow checkout includes job budget + ₦3,000 fee.
  - When creator submits work, review timer is initialized to 336 hours (14 days).

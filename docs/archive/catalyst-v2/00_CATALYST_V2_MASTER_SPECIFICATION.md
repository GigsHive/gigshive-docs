# 00. Catalyst V2 Master Architecture & Strategic Blueprint

> **DOCUMENT STATUS: CANONICAL NORTH STAR (ACTIVE)**  
> **Effective Date:** October 2026  
> **Scope:** Entire Catalyst Platform (Frontend Decoupling, Headless Backend, 4 Unified Tracks, Trust Engine)  
> **Authority:** This document is the primary source of truth for the architecture, business logic, user experience, and technical roadmap of Catalyst V2. **All other 23 documents in `docs/` (01 through 23) inherit from, align with, and must be updated according to the specifications established here.**

---

## 1. Executive Mandate & Strategic Positioning

### 1.1 The Challenge: Copycat Saturation & The Need for Defensibility
The online freelancing and creator marketplace space in Nigeria and across Africa is undergoing rapid commoditization. Superficial clones of standard Upwork/Fiverr scripts are emerging with identical value propositions and generic interfaces that fail to address the fundamental realities of the African economy.

To establish an impenetrable market moat and protect our first-mover advantage, **Catalyst V2 transcends the single-purpose "freelance script" paradigm.** 

### 1.2 The Core Strategic Pivot: The Unified 4-Pillar Economic Engine
Catalyst is not merely a freelance board. Catalyst is Nigeria’s first **Unified Multi-Track Economic Operating System**, seamlessly orchestrating four distinct economic relationships under one institutional-grade platform:

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                   CATALYST V2 UNIFIED PLATFORM                                  │
├───────────────────┬──────────────────────┬───────────────────────┬──────────────────────────────┤
│      TRACK 1      │       TRACK 2        │        TRACK 3        │           TRACK 4            │
│    CAREER HUB     │   REMOTE FREELANCE   │   SKILLED ARTISANS    │      CLIENTS & EMPLOYERS     │
├───────────────────┼──────────────────────┼───────────────────────┼──────────────────────────────┤
│ • Graduates &     │ • Digital creators   │ • Physical trades     │ • Companies, startups,       │
│   professionals   │ • 100% remote gigs   │ • Tailors, plumbers,  │   SMEs, & individuals        │
│ • Resume upload   │ • Single-pass payout │   carpenters, solar   │ • Post jobs, gigs, or RFQs   │
│   & auto-parse    │ • Escrow milestones  │ • RFQ + Itemized      │ • Manage applicants,         │
│ • Public search   │ • 0% commission on   │   quotes (materials   │   proposals, & quotations    │
│   (no auth req.)  │   subscriptions      │   + labor + time)     │ • Unified Escrow vault       │
│ • 1-Click apply   │ • Connects bidding   │ • Inspection escrow   │   (Paystack NGN rails)       │
└───────────────────┴──────────────────────┴───────────────────────┴──────────────────────────────┘
```

### 1.3 Architectural Split Mandate: Headless Backend + Decoupled Modern Frontend
To ensure unrivaled performance, enterprise-grade security, frictionless mobile accessibility, and visual supremacy, Catalyst V2 strictly decouples into two specialized layers:

1. **Headless Backend (API Core — Laravel 13):**
   - Pure headless RESTful & JSON API engine.
   - Core financial security: Atomic `DB::transaction()` escrow vault, automated 5-day review timer cron, Paystack HMAC-SHA512 webhook ingestion, instant NGN bank payout rails.
   - Verification & Trust: Mandatory BVN/NIN hashing (`hash_hmac('sha256', ...)`) with Paystack Identity / SmileID.
   - Resume Parsing & Matching Engine: Automated candidate CV extraction and multi-factor match score calculation.
   - Private storage: S3 / local private disk with signed temporary URLs.

2. **Decoupled Modern Frontend (Client Experience):**
   - High-performance, SEO-optimized, ultra-responsive client application (Vue 3 / Nuxt 3 or modern SPA architecture with Vite).
   - Aesthetic doctrine: **Modern, Powerful, Real, and Safe**. Deep obsidian dark tones, crisp emerald trust indicators, tactile micro-animations, real-time feedback, and zero placeholder content.
   - Public Discovery First: Public visitors can search, filter, and inspect open career jobs, creator profiles, and artisan portfolios without creating an account. Authentication modals only intercept when a user takes high-intent action (e.g., "1-Click Apply", "Send Proposal", "Request Quotation").

---

## 2. Competitive Benchmarking & Defensibility Analysis

| Competitor / Platform Archetype | Their Limitations | How Catalyst V2 Crushes Them |
| :--- | :--- | :--- |
| **Traditional Career Boards**<br>*(e.g., Jobberman, MyJobMag)* | • Cluttered, text-heavy 2010s UI.<br>• Slow manual application forms.<br>• No freelance gigs or artisan services.<br>• Zero escrow or verified payment guarantees. | **Otta-grade UI/UX:** Instant resume parsing, 0–100% skill match scoring, transparent NGN salary bands, public zero-friction browsing, and direct 1-click apply. |
| **Global Freelance Giants**<br>*(e.g., Upwork, Fiverr)* | • 10%–20% steep commission deductions.<br>• Extreme FX loss on USD→NGN conversion.<br>• Frequent arbitrary account suspensions for Nigerians.<br>• Unusable for local physical trades. | **0% Commission Retention:** Creators keep 100% of earnings on subscription. Instant NGN direct deposit into any commercial or microfinance bank (Kuda, OPay, Moniepoint). |
| **Local Handyman Apps**<br>*(e.g., Wrkman, CraftRanked, Worker.NG)* | • Simple directory or taxi-style dispatch only.<br>• No itemized quotation workflow.<br>• High dispute rates due to vague pricing.<br>• No enterprise/corporate procurement. | **Formal RFQ + Itemized Quotation Engine:** Transparent breakdown of Materials + Labor + Transport. Inspection-backed milestone escrow safeguards both homeowner and artisan. |
| **Modern Creator Networks**<br>*(e.g., Contra)* | • Beautiful UI, but foreign payment rails (Stripe/crypto).<br>• No physical artisan trades.<br>• No corporate career hiring engine. | **Contra-grade visual aesthetics tailored for the African continent:** Rich multimedia case studies, verifiable portfolio artifacts, and ironclad local escrow. |

---

## 3. The 4 Unified Ecosystem Tracks: In-Depth Specifications

### 3.1 Track 1: Career & Employment Hub (Graduates, Professionals, Job Seekers)

#### A. Target Audience & Personas
- **Recent Graduates & NYSC Members:** Looking for entry-level positions, internships, and graduate trainee programs.
- **Mid-to-Senior Professionals:** Software engineers, product managers, accountants, marketing directors, HR specialists seeking full-time or long-term contract roles.
- **Career Changers & Tech Talents:** Seeking remote or hybrid corporate positions with transparent remuneration.

#### B. Public Browsing & Zero-Barrier Discovery
- **No Registration Required to Browse:** Anyone can visit `/jobs`, search by keyword, filter by State/LGA (e.g., Lagos, Abuja, Port Harcourt), filter by Work Model (Remote, Hybrid, On-site), filter by Experience Level (Entry, Mid, Senior, Lead), and inspect full job descriptions, company profiles, and salary brackets.
- **SEO & Social Sharing:** Every job post generates a public canonical URL (`/jobs/{slug}`) with full OpenGraph meta tags, Twitter card previews, and Schema.org `JobPosting` structured JSON-LD data for Google Jobs indexing.

#### C. Smart Resume Upload & Parsing Engine
- **Supported Formats:** PDF, DOCX (Max 5MB).
- **Extraction Pipeline:**
  1. Candidate uploads resume via an interactive drag-and-drop zone with instant visual progress.
  2. The parser extracts: Full Name, Email, Phone, LinkedIn/GitHub URL, Key Skills array, Total Years of Experience, Past Work Roles, and Highest Educational Degree.
  3. Structured data is cached in `candidate_resumes` and pre-fills the candidate’s Catalyst Profile.
- **Match Score Algorithm (0% – 100%):**
  - Compares parsed skills against the job post's `skills_json` (40% weight).
  - Compares candidate experience level against job `experience_level` (30% weight).
  - Matches work model and location preferences (20% weight).
  - Educational/degree match (10% weight).
  - Displays a dynamic match indicator on job cards:  
    *e.g., "94% Match with your Resume — Strong Fit for Frontend Tech Stack"*.

#### D. Frictionless 1-Click Apply Flow
1. Guest user clicks **"Apply Now"** on any job detail screen.
2. If unauthenticated, a high-converting, lightweight modal opens:
   - "Continue with Google" or "Email & Password".
   - Seamless background creation of candidate account.
3. Candidate reviews pre-extracted profile & attached resume.
4. Optional 300-character custom pitch note.
5. Application submitted instantly. Candidate receives SMS + email confirmation, and employer receives immediate real-time dashboard notification.

---

### 3.2 Track 2: Digital Freelance Marketplace (Remote Creators & Independents)

#### A. Target Audience & Personas
- Freelance UI/UX Designers, Web & Mobile Developers, Copywriters, Technical Writers, SEO Specialists, Motion Designers, Video Editors, Digital Marketers.

#### B. Project Typologies & Payment Models
- **Single-Pass Projects ("Get it Done & Get Paid"):** Defined scope with a single deliverable. Client deposits 100% of contract amount into Escrow Vault. Freelancer delivers completed files. Client approves or 5-day inspection timer auto-releases 100% payout.
- **Milestone-Based Contracts:** Multi-phase projects with progressive escrow funding and release per milestone (e.g., Milestone 1: Wireframes 30%, Milestone 2: UI Design 40%, Milestone 3: Design System 30%).

#### C. Subscription & Connects Economics
- **0% Commission on All Payouts:** Freelancers retain 100% of their invoiced fees upon contract completion. No 10%–20% cuts.
- **Tiered Subscriptions (Starter: ₦2,500/mo, Pro: ₦5,500/mo, Agency: ₦14,000/mo):**
  - Connects allocated monthly for submitting proposals (e.g., 20, 50, 150 connects).
  - Additional connects purchasable in packs.
  - Pro & Agency tiers receive verified badges, priority search ranking, and direct client invitations.

#### D. Visual Portfolio & Proof of Work
- Contra-style project case studies: Embedded Figma frames, GitHub repo links, live URL previews, client testimonials, and verified contract badges.

---

### 3.3 Track 3: Skilled Artisans & Physical Trades (Craftsmen & Non-Technical Services)

#### A. Target Audience & Personas
- Bespoke Fashion Designers / Tailors (Aso-Ebi, Agbada, Corporate Suits).
- Carpenters & Furniture Makers (Living room sets, kitchen cabinets, office desks).
- Plumbers & Pipe Fitters (Sanitary installations, borehole systems, leak fixes).
- Electricians & Solar/Inverter Engineers (Conduit wiring, solar panel installation).
- Event Planners & Decorators, Auto Mechanics, Painters, Welders.

#### B. Request for Quote (RFQ) Workflow
1. Client posts an RFQ detailing:
   - Project specifications, dimensions, reference photos/drawings.
   - Exact location: State + Local Government Area (LGA) + Landmark.
   - Timeline requirements & whether physical site inspection is mandatory (`site_inspection_required = true`).
2. Verified local artisans within the geographic radius receive instant SMS and in-app alerts.

#### C. Formal Itemized Quotation System
Unlike vague bidding, artisans submit structured, professional quotations breaking down costs:
```
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                             ARTISAN ITEMIZED QUOTATION BREAKDOWN                                │
├────┬─────────────────────────────┬──────────┬──────────┬─────────────┬──────────────────────────┤
│ #  │ Component Category          │ Quantity │ Unit     │ Unit (NGN)  │ Total Amount (NGN)       │
├────┼─────────────────────────────┼──────────┼──────────┼─────────────┼──────────────────────────┤
│ 1  │ Materials: Marine Board     │ 8        │ Sheets   │ ₦24,000     │ ₦192,000.00              │
│ 2  │ Materials: Heavy-Duty Hinges│ 16       │ Pairs    │ ₦3,500      │ ₦56,000.00               │
│ 3  │ Logistics / Material Freight│ 1        │ Trip     │ ₦25,000     │ ₦25,000.00               │
│ 4  │ Skilled Labor & Joinery     │ 1        │ Lump     │ ₦120,000    │ ₦120,000.00              │
├────┴─────────────────────────────┴──────────┴──────────┴─────────────┼──────────────────────────┤
│                                                        TOTAL QUOTE:  │ ₦393,000.00              │
│                                                ESTIMATED COMPLETION: │ 12 Calendar Days         │
└──────────────────────────────────────────────────────────────────────┴──────────────────────────┘
```

#### D. Inspection-Backed Physical Escrow
1. Client accepts quotation and deposits total funds into the Catalyst Escrow Vault via Paystack.
2. **Material Mobilization:** For approved verified artisans, platform policy allows a structured 40% initial mobilization release specifically for purchasing materials, with 60% locked until final physical delivery.
3. **Physical Inspection & Handover:** Artisan delivers the custom furniture / completes plumbing installation. Client inspects work physically on-site.
4. **Release Gate:** Client confirms satisfaction or 5-day review countdown expires → remaining funds released instantly to artisan's wallet.

---

### 3.4 Track 4: Clients, Companies & Organizations (Unified Hiring & Procurement)

#### A. Target Audience & Personas
- Tech startups hiring full-time developers and remote contract designers.
- Corporate enterprises hiring marketing personnel and administrative staff.
- Small businesses & SMEs needing ongoing freelance graphic design and content.
- Homeowners, property managers, and individuals needing bespoke tailoring or home renovation.

#### B. The Unified Opportunity Creation Wizard
Clients never have to navigate multiple fragmented portals. Clicking **"Create New Opportunity"** presents an intuitive 3-way modal:
```
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                   WHAT DO YOU WANT TO ACCOMPLISH?                               │
├───────────────────────────────┬───────────────────────────────┬─────────────────────────────────┤
│    [1] HIRE FOR A JOB ROLE    │  [2] HIRE A REMOTE FREELANCER │   [3] REQUEST ARTISAN QUOTE     │
│   Full-Time / Part-Time /     │   One-off project or digital  │   Physical trade, fabrication,  │
│   Contract Career Position    │   gig delivered remotely      │   tailoring, or on-site work    │
│                               │                               │                                 │
│ • Upload job description      │ • Scope deliverable & budget  │ • Specify project & dimensions  │
│ • Set salary range in NGN     │ • Milestone / single-pass     │ • Set State & LGA location      │
│ • Receive & filter resumes    │ • Receive freelancer bids     │ • Compare itemized quotations   │
│ • Track candidates via ATS    │ • Lock funds in Escrow        │ • Physical inspection release   │
└───────────────────────────────┴───────────────────────────────┴─────────────────────────────────┘
```

#### C. Unified Management Workspace
- **Centralized Pipeline:** View all active Career Job Applicants, Freelance Proposals, and Artisan Quotations in one unified tabbed cockpit.
- **Unified Escrow & Wallet:** Fund all contracts through Paystack (Debit Card, Direct Bank Transfer, USSD, Apple Pay) with consolidated VAT-compliant receipts.
- **Contract & Milestone Oversight:** Real-time progress trackers showing active timers, deliverable submissions, and dispute options.

---

## 4. Frontend Visual Design & Trust Architecture

### 4.1 The Core Design Philosophy: "Modern, Powerful, Real, Feel Safe"
In the Nigerian digital ecosystem, **trust is the supreme conversion multiplier**. Users have been burned by fraudulent schemes, unresponsive platforms, and buggy software. 

The Catalyst frontend must immediately communicate institutional solidity, technological superiority, and absolute safety:
- **Never look like a flimsy prototype or generic template.**
- **No placeholder text, broken avatars, or unfinished screens.**
- **Instantaneous feedback:** Every interaction (clicking apply, uploading a resume, calculating quotation rows) triggers fluid, hardware-accelerated micro-animations.

### 4.2 Visual Design System & Palette

```
/* CATALYST V2 CORE DESIGN TOKENS */
:root {
  /* Surface & Background — Deep Obsidian & Dark Mode Luxury */
  --bg-primary: #090D16;        /* Deep midnight obsidian */
  --bg-surface: #0F172A;        /* Slate surface for cards and panels */
  --bg-surface-elevated: #1E293B;/* Elevated modal and popover surface */
  --bg-surface-glass: rgba(15, 23, 42, 0.75); /* Glassmorphic backdrop with blur(16px) */

  /* Text & Typography */
  --text-primary: #F8FAFC;      /* High-contrast crisp white */
  --text-secondary: #94A3B8;    /* Muted readable slate */
  --text-tertiary: #64748B;     /* Subdued helper text */

  /* Brand Accents */
  --brand-primary: #6366F1;     /* Electric Indigo — Innovation & Tech */
  --brand-primary-hover: #4F46E5;
  --brand-gradient: linear-gradient(135deg, #6366F1 0%, #8B5CF6 50%, #EC4899 100%);

  /* Trust & Verification Accents */
  --trust-emerald: #10B981;     /* Verification Green — Safe, Confirmed, Funded */
  --trust-emerald-glow: rgba(16, 185, 129, 0.25);
  --trust-emerald-dark: #064E3B;

  /* Alert & Financial Accents */
  --status-warning: #F59E0B;     /* Amber — Pending Review, Countdown Active */
  --status-danger: #EF4444;      /* Red — Disputed, Failed */
  --status-info: #0EA5E9;        /* Sky Blue — New Proposal, In Progress */

  /* Borders & Dividers */
  --border-subtle: rgba(255, 255, 255, 0.08);
  --border-focus: rgba(99, 102, 241, 0.5);
  --border-trust: rgba(16, 185, 129, 0.4);
}
```

### 4.3 High-Trust UX Elements & Safety Cues
1. **BVN/NIN Shield Badge:** Appears next to verified creators and artisans. Hovering reveals: *"Identity Verified via Official Regulatory Rails • NDPR Data Protected"*.
2. **Real-Time Bank Resolution Preview:** In the wallet and checkout flows, typing an account number instantly calls the Paystack verification API to display the real registered account holder's name (e.g., `OLUWASEUN ADEKUNLE BAKARE • GTBANK`) before any withdrawal or transfer is confirmed.
3. **Escrow Vault Security Badges:** Prominently featured on all job cards and contract pages:  
   *`🔒 ₦150,000.00 Held in Catalyst Escrow Vault • 100% Release Protection`*.
4. **Live Review Countdown Widget:** An interactive timer bar on active submissions showing days, hours, and minutes remaining until auto-release, with quick buttons for "Approve & Release Funds" or "Request Revisions".

---

## 5. Technical Architecture: Decoupled System Structure

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  DECOUPLED SYSTEM ARCHITECTURE                                  │
├─────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                 │
│   CLIENT-SIDE PRESENTATION LAYER (Vue 3 / Nuxt 3 / SPA + Tailwind CSS + Lucide + Motion)       │
│   ├── Public Discovery Engine (Jobs, Creators, Artisans, Portfolio Showcases)                   │
│   ├── Career Candidate Hub (Resume Upload Dropzone, Match Visualizer, 1-Click Apply)           │
│   ├── Freelance Creator Studio (Proposal Vesting, Milestone Workspace, Chat)                   │
│   ├── Artisan Trade Hub (Interactive Quotation Builder, Physical Proof Uploader)               │
│   ├── Client Enterprise Cockpit (Multi-Track Creator Wizard, Escrow Vault Controller)           │
│   └── Trust & Safety Center (BVN/NIN Status, Bank Resolution, Live Transaction Audit)           │
│                                                                                                 │
│                                           ▲  REST API / JSON:API                                │
│                                           │  Bearer Token (Sanctum)                             │
│                                           ▼                                                     │
│                                                                                                 │
│   HEADLESS BACKEND ENGINE (Laravel 13 PHP 8.3+)                                                │
│   ├── API Gateway & Middlewares (Auth, EnsureVerifiedProfile, FunnelProgress, Throttle)         │
│   ├── Escrow & Financial Ledger Service (Atomic DB::transaction, 0% Commission Wallet)         │
│   ├── Identity & KYC Service (HMAC-SHA256 BVN/NIN Hashing, Paystack Identity API)              │
│   ├── Resume Parsing & Match Algorithm Service (Text extraction, Vector skill scoring)         │
│   ├── Job & Proposal Service (Career jobs, Digital gigs, Artisan RFQs & Itemized Quotes)       │
│   ├── Review Countdown & Auto-Release Daemon (cPanel cron: `catalyst:check-review-timers`)     │
│   ├── Notification & Dispatch Engine (Termii SMS, Transactional Mail, Real-time In-App)        │
│   └── Paystack Webhook Handler (HMAC-SHA512 verification, Idempotent event processing)          │
│                                                                                                 │
│                                           ▲  PDO / Eloquent                                     │
│                                           ▼                                                     │
│                                                                                                 │
│   PERSISTENCE & STORAGE LAYER                                                                   │
│   ├── MySQL 8.0 / MariaDB (FULLTEXT Indexed, InnoDB strict transactions, 194/194 tests green)   │
│   ├── Private File Storage (storage/app/private/deliverables, resumes, signed temporary URLs)   │
│   └── Redis / Cache & Session Management                                                        │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Data Architecture Extensions: V2 Schema Additions

To support the 4 unified tracks without breaking any existing hardened features, the database schema introduces targeted enhancements:

### 6.1 Enhancing `job_posts` Table
```sql
ALTER TABLE `job_posts` 
ADD COLUMN `track_type` ENUM('CAREER_JOB', 'DIGITAL_GIG', 'ARTISAN_RFQ') NOT NULL DEFAULT 'DIGITAL_GIG' AFTER `subcategory_id`,
ADD COLUMN `employment_type` ENUM('FULL_TIME', 'PART_TIME', 'CONTRACT', 'INTERNSHIP', 'ONE_OFF_GIG') DEFAULT 'ONE_OFF_GIG' AFTER `job_type`,
ADD COLUMN `salary_min_ngn` DECIMAL(14,2) NULL AFTER `budget_ngn`,
ADD COLUMN `salary_max_ngn` DECIMAL(14,2) NULL AFTER `salary_min_ngn`,
ADD COLUMN `salary_period` ENUM('MONTHLY', 'ANNUAL', 'PROJECT_FLAT') DEFAULT 'PROJECT_FLAT' AFTER `salary_max_ngn`,
ADD COLUMN `benefits_json` JSON NULL AFTER `deliverables`,
ADD INDEX `idx_track_status` (`track_type`, `status`);
```

### 6.2 New Table: `candidate_resumes`
Stores parsed resume artifacts for Career Hub candidates:
```sql
CREATE TABLE `candidate_resumes` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `user_id` BIGINT UNSIGNED NOT NULL,
  `file_path` VARCHAR(255) NOT NULL,
  `file_name` VARCHAR(255) NOT NULL,
  `file_size_bytes` INT UNSIGNED NOT NULL,
  `mime_type` VARCHAR(100) NOT NULL,
  `raw_text` LONGTEXT NULL,
  `parsed_data_json` JSON NOT NULL,
  `skills_json` JSON NULL,
  `years_experience` DECIMAL(4,1) NULL,
  `highest_education` VARCHAR(100) NULL,
  `created_at` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 6.3 New Table: `job_applications`
Tracks career job submissions independently from freelancer proposals:
```sql
CREATE TABLE `job_applications` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `job_post_id` BIGINT UNSIGNED NOT NULL,
  `candidate_id` BIGINT UNSIGNED NOT NULL,
  `resume_id` BIGINT UNSIGNED NOT NULL,
  `match_score` TINYINT UNSIGNED NOT NULL DEFAULT 0, -- 0 to 100%
  `cover_pitch` TEXT NULL,
  `portfolio_links_json` JSON NULL,
  `status` ENUM('APPLIED', 'SHORTLISTED', 'INTERVIEWING', 'OFFERED', 'HIRED', 'REJECTED') NOT NULL DEFAULT 'APPLIED',
  `employer_feedback` TEXT NULL,
  `created_at` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY `unique_job_candidate` (`job_post_id`, `candidate_id`),
  FOREIGN KEY (`job_post_id`) REFERENCES `job_posts`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`candidate_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`resume_id`) REFERENCES `candidate_resumes`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 6.4 New Table: `quotation_items`
Supports itemized artisan quotes (materials + labor + logistics):
```sql
CREATE TABLE `quotation_items` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `proposal_id` BIGINT UNSIGNED NOT NULL,
  `item_type` ENUM('MATERIAL', 'LABOR', 'LOGISTICS', 'EQUIPMENT', 'OTHER') NOT NULL DEFAULT 'MATERIAL',
  `description` VARCHAR(255) NOT NULL,
  `quantity` DECIMAL(8,2) NOT NULL DEFAULT 1.00,
  `unit_name` VARCHAR(50) NOT NULL DEFAULT 'units', -- e.g. bags, meters, sheets, hours
  `unit_price_ngn` DECIMAL(14,2) NOT NULL,
  `total_price_ngn` DECIMAL(14,2) NOT NULL,
  `created_at` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (`proposal_id`) REFERENCES `proposals`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 7. Headless REST API Endpoints: V2 Inventory

All endpoints adhere to REST conventions, authenticate via Laravel Sanctum Bearer tokens, and enforce standard error envelopes (`{ "success": boolean, "message": string, "data": ... }`).

### 7.1 Public Discovery Endpoints (Zero Auth Required)
- `GET /api/v1/public/jobs` — Browse & search open jobs across all 3 tracks with filters (track_type, category, state, lga, work_model, salary range).
- `GET /api/v1/public/jobs/{slug}` — Inspect complete job details, company profile, and requirements.
- `GET /api/v1/public/creators` — Search verified digital creators & portfolios.
- `GET /api/v1/public/creators/{username}` — Public creator showcase page.
- `GET /api/v1/public/artisans` — Search skilled trades & craftsmen by location (State + LGA).
- `GET /api/v1/public/categories` — List all 12 core categories & subcategories.

### 7.2 Track 1: Career Hub Endpoints
- `POST /api/v1/resumes/parse` — Upload PDF/DOCX resume; returns extracted skills, work history, and temporary parsing ID.
- `POST /api/v1/jobs/{slug}/apply` — 1-Click apply for career job (attaches parsed resume, generates match score).
- `GET /api/v1/candidate/applications` — List candidate's submitted job applications with real-time status.
- `GET /api/v1/employer/jobs/{id}/applications` — Employer ATS pipeline view (filter by match score, change status).

### 7.3 Track 2: Digital Freelance Endpoints
- `POST /api/v1/jobs/{id}/proposals` — Submit freelance proposal with Connects deduction.
- `POST /api/v1/contracts/{id}/milestones/{milestoneId}/deliver` — Upload deliverable files to private storage.
- `POST /api/v1/submissions/{id}/approve` — Client approves deliverable; triggers immediate 100% escrow release.
- `POST /api/v1/submissions/{id}/revision` — Request contract revision.

### 7.4 Track 3: Artisan & RFQ Endpoints
- `POST /api/v1/rfq` — Client posts Request for Quote with project specs and LGA location.
- `POST /api/v1/rfq/{id}/quotations` — Artisan submits itemized quotation (`quotation_items` array).
- `POST /api/v1/contracts/{id}/inspection-confirm` — Client confirms physical site/product inspection.

### 7.5 Financial & Escrow Endpoints
- `POST /api/v1/contracts/{id}/initialize-escrow` — Generate Paystack transaction for escrow vault deposit.
- `POST /api/v1/webhooks/paystack` — HMAC-SHA512 verified webhook processor for funding and payout confirmations.
- `POST /api/v1/wallet/resolve-bank` — Live bank account number verification (returns verified account name).
- `POST /api/v1/wallet/payout` — Initiate instant bank transfer withdrawal to verified Nigerian account.

---

## 8. Documentation Hierarchy & Cascading Update Matrix

This Master Specification is the architectural parent. The table below mandates how each of the 23 existing documentation files in `docs/` is influenced, updated, and extended by Catalyst V2:

| Doc # | Document Title | Current Document Scope | V2 Master Update Directive |
| :--- | :--- | :--- | :--- |
| **01** | [Executive Summary & Vision](./01_EXECUTIVE_SUMMARY_AND_VISION.md) | Freelance marketplace focus. | Expand to encompass the **4-Pillar Model** (Career Hub, Digital Freelancers, Skilled Artisans, Employers). |
| **02** | [System Requirements & User Stories](./02_SYSTEM_REQUIREMENTS_AND_USER_STORIES.md) | Creator & Client user stories. | Add User Stories for **Job Seekers** (Resume parse, 1-click apply) and **Corporate Employers** (ATS pipeline). |
| **03** | [Tech Stack & Architecture](./03_TECH_STACK_AND_CPANEL_ARCHITECTURE.md) | Monolithic Laravel+Vue Inertia. | Document the **Headless Backend (API) + Decoupled Modern Frontend** structure and API contracts. |
| **04** | [Escrow & Payment System](./04_ESCROW_AND_PAYMENT_SYSTEM.md) | Freelance escrow & reviews. | Add specifications for **Artisan Material Mobilization (40/60)** and Career listing featured fees. |
| **05** | [Database Schema & Data Model](./05_DATABASE_SCHEMA_AND_DATA_MODEL.md) | 14 core database tables. | Add schemas for `candidate_resumes`, `job_applications`, `quotation_items`, and `job_posts.track_type`. |
| **06** | [API Specification & Workflows](./06_API_SPECIFICATION_AND_WORKFLOWS.md) | Web routes & controllers. | Define the **v1 REST API endpoints**, JSON request/response formats, and Bearer token auth. |
| **07** | [Security & Compliance](./07_SECURITY_COMPLIANCE_AND_VERIFICATION.md) | BVN hashing & private storage. | Add NDPR compliance for **Candidate Resumes & PII storage**, plus JWT/Sanctum token security. |
| **08** | [Deployment & cPanel Guide](./08_DEPLOYMENT_AND_CPANEL_SETUP_GUIDE.md) | Monolith deployment. | Provide dual deployment configuration: Laravel Headless API backend + Node/Static Frontend on cPanel. |
| **09** | [Brand Identity & Design System](./09_BRAND_IDENTITY_AND_DESIGN_SYSTEM.md) | Basic color tokens. | Integrate the **"Modern, Powerful, Real, Safe" Design Tokens** (Obsidian dark, Emerald trust, glassmorphism). |
| **10** | [Categories & Skills Taxonomy](./10_CATEGORIES_AND_SKILLS_TAXONOMY.md) | 12 Freelance/Artisan categories. | Add **Career Job Corporate Taxonomies** (Engineering, Finance, HR, Operations, Healthcare). |
| **11** | [Onboarding Flow Design](./11_ONBOARDING_FLOW_DESIGN.md) | Creator & Client onboarding. | Add **Frictionless Candidate 1-Click Onboarding** triggered from job application modals. |
| **12** | [Admin Dashboard & Moderation](./12_ADMIN_DASHBOARD_AND_MODERATION.md) | KYC & Dispute moderation. | Add **Resume Parsing Moderation, Corporate Job Approval**, and Trade Quotation Dispute tabs. |
| **13** | [Notification System Plan](./13_NOTIFICATION_SYSTEM_PLAN.md) | Freelance notifications. | Add Career triggers: *Application Received, Shortlisted, Interview Requested, Resume Parsed*. |
| **14** | [MVP Scope & Roadmap](./14_MVP_SCOPE_AND_PHASE2_ROADMAP.md) | Phase 1 & 2 roadmap. | Realign Phase 1 to ship the **Decoupled Frontend with all 4 Tracks supported in discovery**. |
| **15** | [Creator Profile & Portfolio](./15_CREATOR_PROFILE_AND_PORTFOLIO.md) | Digital portfolio. | Support dual profile modes: **Creative Portfolio (Contra-style)** and **Structured Career Resume (ATS-style)**. |
| **16** | [UI Screen Inventory](./16_UI_SCREEN_INVENTORY_AND_ROUTE_MAP.md) | 61 screens. | Add screens for **Career Hub Job Search, Resume Upload Modal, ATS Candidate Pipeline, Quotation Builder**. |
| **17** | [Job Post Form Specification](./17_JOB_POST_FORM_SPECIFICATION.md) | Single job post form. | Specify the **3-Way Unified Opportunity Creation Wizard** (Career Role vs Remote Gig vs Artisan RFQ). |
| **18** | [Email Template Inventory](./18_EMAIL_TEMPLATE_INVENTORY.md) | 20 transactional emails. | Add email templates for **Candidate Application Confirmations & Employer Candidate Shortlists**. |
| **19** | [Search & Discovery Algorithm](./19_SEARCH_AND_DISCOVERY_ALGORITHM.md) | Creator & Freelance ranking. | Add **Resume-to-Job Match Scoring Algorithm (0–100%)** and LGA Geolocation radius search. |
| **20** | [Legal & Community Guidelines](./20_LEGAL_AND_COMMUNITY_GUIDELINES.md) | Freelance terms. | Add **Recruitment/Employment Policies, Non-Discrimination, and Physical Trade Safety Guidelines**. |
| **21** | [Financial Reconciliation Plan](./21_FINANCIAL_RECONCILIATION_PLAN.md) | Escrow ledger balancing. | Include **Corporate Job Posting Fees, Add-ons, and Artisan Material Mobilization Tranches**. |
| **22** | [Testing Strategy & QA Checklist](./22_TESTING_STRATEGY_AND_QA_CHECKLIST.md) | 194 unit/feature tests. | Add test suites for **Resume Parser Service, Match Score Calculator, and Quotation Itemizer**. |
| **23** | [Error States & Edge Cases](./23_ERROR_STATES_AND_EDGE_CASES.md) | Financial failure modes. | Add edge cases for **Corrupt Resume File Uploads, Artisan Material Price Inflation, and Duplicate Applications**. |

---

## 9. Immediate Implementation Directives

1. **Maintain Inviolable Financial Rules:**
   - All financial operations remain strictly atomic inside `DB::transaction()`.
   - 0% commission on earnings for subscribed creators and artisans.
   - All escrow deposits are held safely in Nigerian Naira (NGN) and released only upon client approval or expiry of the 5-day review countdown (excluding active disputes).
   - Paystack HMAC-SHA512 webhook signature verification is strictly enforced.

2. **Frontend Decoupling Execution:**
   - Develop the decoupled frontend interface focusing heavily on the **4 Unified Tracks**.
   - Ensure the public job search allows frictionless guest browsing without requiring an account.
   - Implement the high-trust design system (Obsidian, Emerald verification, live bank resolution preview, tactile micro-animations).

3. **Backend Headless Support:**
   - Keep current backend test baseline intact (194/194 GREEN).
   - Wire the REST API endpoints in `routes/api.php` matching the V2 specifications.
   - Implement the `ResumeParserService` and `JobMatchService`.

*(End of Master Specification — All subsequent implementations must cite and comply with this document).*

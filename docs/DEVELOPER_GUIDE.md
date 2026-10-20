# Catalyst Platform — Developer Guide & Documentation Index

> **MASTER BLUEPRINT NOTICE (V2 CANONICAL UPDATE):**  
> All development on Catalyst is governed by **[00. Catalyst V2 Master Architecture & Strategic Blueprint](./00_CATALYST_V2_MASTER_SPECIFICATION.md)**.  
> It defines the **Frontend Decoupling Architecture**, the **Unified 4-Pillar Ecosystem** (Career Hub, Digital Freelancers, Skilled Artisans, Employers), and establishes the cascading update roadmap for all underlying documentation (01–23).

---

## 📌 Platform Quick Summary (V2 Unified Paradigm)

**Catalyst** is Nigeria’s first **Unified Multi-Track Economic Operating System**, connecting companies, organizations, and individuals with:
1. **Career Candidates (Graduates & Professionals)** — Smart resume parsing, 0–100% skill match scoring, public discovery without registration, and 1-click apply.
2. **Digital Freelancers (Remote Creators & Tech Talent)** — 100% remote gigs, single-pass/milestone contracts, 0% commission on subscriptions, and Connects bidding.
3. **Skilled Artisans & Physical Trades (Craftsmen & Non-Technical Services)** — Fashion designers/tailors, furniture makers, plumbers, electricians via RFQ + Itemized Quotations (materials + labor) and inspection-backed escrow.
4. **Clients & Employers** — Unified dashboard to post career jobs, hire freelancers, or commission artisans with centralized escrow funding via Paystack.

- **Architecture**: Headless Backend (Laravel 13 API) + Decoupled Modern Frontend (Vue 3 / Nuxt 3 / SPA + Tailwind CSS)
- **Database**: MySQL 8.0 / MariaDB 10.6+ (194/194 Tests Green)
- **Payments**: Paystack (Primary Escrow & Payout Rails) + Flutterwave (Fallback)
- **SMS & Identity**: Termii Nigeria API + Paystack Identity (BVN/NIN SHA256 hashed)
- **Hosting**: cPanel (Shared/VPS) with cron job daemon

Core value loop:
```
Browse / Discover Publicly (No Auth Required)
  → 1-Click Apply (Career) OR Submit Proposal / Itemized Quote (Freelance / Artisan)
  → Client Funds Escrow Vault via Paystack
  → Work Execution / Milestone / Delivery
  → 5-Day Review Countdown (or Physical Site Inspection)
  → Funds Released to Wallet (100% Payout Retention) → Instant NGN Bank Withdrawal
```

---

## 🗂️ Full Documentation Index (Master Blueprint + 23 Sub-Specs)

### Master Blueprint (Canonical Reference)
| # | Document | What it answers |
|:--|:--|:--|
| **00** | **[Catalyst V2 Master Architecture & Strategic Blueprint](./00_CATALYST_V2_MASTER_SPECIFICATION.md)** | **The single North Star: 4-Pillar Model, Frontend Decoupling, Trust System, and Cascading Update Matrix.** |

---

### Group 1 — Business & Product Vision
| # | Document | What it answers |
|:--|:--|:--|
| 01 | [Executive Summary & Vision](./01_EXECUTIVE_SUMMARY_AND_VISION.md) | Business model, tiered subscriptions, market opportunity *(updated via Doc 00)* |
| 02 | [System Requirements & User Stories](./02_SYSTEM_REQUIREMENTS_AND_USER_STORIES.md) | User stories for Candidates, Creators, Artisans, and Employers *(updated via Doc 00)* |
| 14 | [MVP Scope & Phase 2 Roadmap](./14_MVP_SCOPE_AND_PHASE2_ROADMAP.md) | Scope and release phases across all 4 tracks *(updated via Doc 00)* |

---

### Group 2 — Architecture & Infrastructure
| # | Document | What it answers |
|:--|:--|:--|
| 03 | [Tech Stack & Architecture](./03_TECH_STACK_AND_CPANEL_ARCHITECTURE.md) | Headless API + Decoupled Frontend architecture on cPanel *(updated via Doc 00)* |
| 05 | [Database Schema & Data Model](./05_DATABASE_SCHEMA_AND_DATA_MODEL.md) | Tables, columns, relationships, and V2 extensions *(updated via Doc 00)* |
| 06 | [API Specification & Workflows](./06_API_SPECIFICATION_AND_WORKFLOWS.md) | REST API endpoints, request/response formats, token auth *(updated via Doc 00)* |
| 08 | [Deployment & cPanel Setup Guide](./08_DEPLOYMENT_AND_CPANEL_SETUP_GUIDE.md) | Deploying decoupled frontend and Laravel API backend *(updated via Doc 00)* |

---

### Group 3 — Core Feature Specifications
| # | Document | What it answers |
|:--|:--|:--|
| 04 | [Escrow & Payment System](./04_ESCROW_AND_PAYMENT_SYSTEM.md) | How does escrow work? Paystack integration? Payout flow? |
| 10 | [Categories & Skills Taxonomy](./10_CATEGORIES_AND_SKILLS_TAXONOMY.md) | What are the 12 categories (Digital + Physical Trades like Fashion/Furniture/Plumbing)? |
| 11 | [Onboarding Flow Design](./11_ONBOARDING_FLOW_DESIGN.md) | Step-by-step Creator and Client signup flows |
| 15 | [Creator Profile & Portfolio Design](./15_CREATOR_PROFILE_AND_PORTFOLIO.md) | What makes a complete creator/artisan profile? Scoring logic? |
| 17 | [Job Post Form Specification](./17_JOB_POST_FORM_SPECIFICATION.md) | Job post & RFQ fields, itemized quotations (materials + labor), location |
| 19 | [Search & Discovery Algorithm](./19_SEARCH_AND_DISCOVERY_ALGORITHM.md) | How are jobs, trades, and creators ranked? Filters? MySQL FULLTEXT? |

---

### Group 4 — Admin, Security & Operations
| # | Document | What it answers |
|:--|:--|:--|
| 07 | [Security & Compliance](./07_SECURITY_COMPLIANCE_AND_VERIFICATION.md) | NDPR, BVN hashing, cPanel hardening, file upload security |
| 12 | [Admin Dashboard & Moderation](./12_ADMIN_DASHBOARD_AND_MODERATION.md) | Admin roles, KYC queue, dispute panel, platform settings |
| 20 | [Legal & Community Guidelines](./20_LEGAL_AND_COMMUNITY_GUIDELINES.md) | Terms of service, banned jobs, refund policy, NDPR |
| 21 | [Financial Reconciliation Plan](./21_FINANCIAL_RECONCILIATION_PLAN.md) | Ledger integrity, daily reconciliation cron, discrepancy alerts |

---

### Group 5 — UX, Notifications & Communication
| # | Document | What it answers |
|:--|:--|:--|
| 16 | [UI Screen Inventory & Route Map](./16_UI_SCREEN_INVENTORY_AND_ROUTE_MAP.md) | All 61 screens, URLs, guards, and component breakdowns |
| 13 | [Notification System Plan](./13_NOTIFICATION_SYSTEM_PLAN.md) | Every notification trigger — in-app, email, SMS (Termii) |
| 18 | [Email Template Inventory](./18_EMAIL_TEMPLATE_INVENTORY.md) | Subject lines, body copy, CTAs for all 20+ transactional emails |

---

### Group 6 — Quality Assurance & Resilience
| # | Document | What it answers |
|:--|:--|:--|
| 22 | [Testing Strategy & QA Checklist](./22_TESTING_STRATEGY_AND_QA_CHECKLIST.md) | Unit tests, feature tests, Paystack sandbox checklist, pre-launch QA |
| 23 | [Error States & Edge Cases](./23_ERROR_STATES_AND_EDGE_CASES.md) | What happens when things go wrong? Every failure mode mapped |

---

### Group 7 — Brand & Design
| # | Document | What it answers |
|:--|:--|:--|
| 09 | [Brand Identity & Design System](./09_BRAND_IDENTITY_AND_DESIGN_SYSTEM.md) | Color tokens, typography, SVG logo assets, icon inventory |

---

## 🎯 Feature → Documentation Lookup Table

| Feature / Module | Primary Docs | Secondary Docs |
| :--- | :--- | :--- |
| **V2 Master Architecture & Decoupling** | **00** | 03, 05, 06, 14 |
| **Career Hub (Jobs, Resumes, 1-Click Apply)** | **00, 02** | 05, 06, 11, 19 |
| **Resume Parsing & Skill Match Scoring** | **00, 19** | 05, 06, 22 |
| **Public Zero-Barrier Job Discovery** | **00, 19** | 16, 06 |
| **Physical Trades & Itemized Quotes (Materials+Labor)** | **00, 10, 17** | 04, 05, 06 |
| **Artisan Inspection-Backed Escrow (40/60)** | **00, 04** | 05, 06, 21 |
| **Decoupled Frontend API Client** | **00, 03** | 06, 16 |
| **Authentication (Login/Register)** | 02, 11 | 07, 16 |
| **BVN/NIN Identity Verification (KYC)** | 07, 02, 11 | 12, 23 |
| **Subscription Plans & Billing** | 01, 02, 04 | 13, 18, 23 |
| **Job Post / RFQ Creation Form** | 17, 10 | 02, 16, 23 |
| **Proposal Submission & Connects** | 02, 06, 17 | 13, 18, 23 |
| **Contract Creation** | 04, 05, 06 | 02, 23 |
| **Escrow Funding (Paystack Checkout)** | 04, 06 | 21, 23, 13, 18 |
| **Paystack Webhook Handler** | 04, 06 | 07, 23 |
| **Deliverable Submission** | 02, 04, 06 | 17, 13, 18, 23 |
| **5-Day Review Timer (Cron)** | 04, 03 | 22, 23 |
| **Dispute System** | 02, 04, 06 | 12, 20, 23 |
| **Creator Wallet & NGN Payouts** | 04, 05 | 13, 18, 23 |
| **In-App Messaging / Chat** | 02, 03, 05 | 16, 13, 23 |
| **Creator Profile Pages** | 15, 05 | 10, 16, 09 |
| **Job Search & Discovery** | 19, 10 | 16, 06 |
| **Creator Directory Search** | 19, 15 | 16, 06 |
| **Onboarding Flow (All Steps)** | 11, 02 | 07, 13, 16 |
| **Admin KYC Queue** | 12, 07 | 13, 23 |
| **Admin Dispute Arbitration** | 12, 04 | 20, 23 |
| **Admin Platform Settings** | 12, 05 | 21 |
| **Notification System (All Channels)** | 13, 03 | 18, 23 |
| **Email Templates (Blade)** | 18, 13 | 09 |
| **Financial Reconciliation Cron** | 21, 04 | 22, 23 |
| **Unit & Feature Tests** | 22 | 04, 07, 23 |
| **cPanel Deployment** | 08, 03 | 07 |

# 12. Admin Dashboard & Moderation Plan - Catalyst Platform

## 1. Overview

The Catalyst Admin Panel is a separate, privileged web interface accessible only to internal Catalyst team members. It is built into the same Laravel app under a guarded `/admin` route group with role-based access control (RBAC).

**Admin URL**: `https://catalyst.ng/admin`

---

## 2. Admin Role Levels

| Role | Access Scope |
| :--- | :--- |
| **Super Admin** | Full platform access — financials, config, user management, dispute rulings. |
| **Moderator** | KYC review queue, dispute management, content moderation, job reviews. |
| **Finance Manager** | Escrow vault balances, payout processing, subscription revenue reports. |
| **Support Agent** | Read-only access to user profiles and contract timelines for support queries. |

---

## 3. Admin Panel Module Inventory

### Module 1: Platform Overview Dashboard
- **KPIs displayed**:
  - Total active creators (verified vs unverified).
  - Total companies (CAC verified vs unverified).
  - Active jobs posted today / this week / this month.
  - Escrow vault total: NGN held, NGN released, NGN disputed.
  - Monthly subscription revenue (MRR) by plan tier.
  - Pending KYC verifications count.
  - Open dispute count.

### Module 2: User Management
- Searchable user table (Creator / Client / Admin).
- View any user's full profile, subscription status, connect balance, wallet balance.
- Actions:
  - `Suspend Account` — blocks login and hides profile.
  - `Force Verify` — manually approves KYC after reviewing uploaded documents.
  - `Reject KYC` — marks account as `KYC_REJECTED` with reason.
  - `Reset Password` — sends forced password reset link.
  - `Assign Connects` — manually credit connects for support issues.

### Module 3: KYC Verification Queue (Moderator)
- Lists all accounts in `PENDING_VERIFICATION` state.
- Shows: Registered Name vs BVN Name match score, BVN hash (masked), Date of Birth, submitted date.
- Moderator actions:
  - `Approve Verification` → sets `kyc_status = VERIFIED`, triggers welcome email.
  - `Reject Verification` → sets `kyc_status = REJECTED`, sends rejection email with reason.
  - Flag for Super Admin review.

### Module 4: Escrow & Financial Ledger
- Table of all active escrow vaults:
  - Contract ID, Client Name, Creator Name, Locked Amount (NGN), Status, Submission Date, Review Deadline.
- Finance Manager actions:
  - `Override Auto-Release` — extends review deadline by N hours.
  - `Manual Release` — force releases funds to creator (used in resolved disputes).
  - `Manual Refund` — force refunds to client.
  - `Export CSV` — full financial ledger export for accountants.
- Subscription Revenue Report: MRR by plan, churn rate, annual vs monthly ratio.

### Module 5: Dispute Arbitration Panel (Moderator / Super Admin)
- Dispute queue sorted by date opened and escalation level.
- For each dispute, admin can view:
  - Full in-app chat thread between client and creator.
  - Original job brief and accepted proposal.
  - All submitted deliverable files and links.
  - Client revision request notes.
  - Timeline of all contract state changes.
- Admin ruling actions:
  - `Full Release to Creator` — creator wins dispute.
  - `Full Refund to Client` — client wins dispute.
  - `Split Escrow` — enter % split (e.g. 60% to creator, 40% to client).
  - `Request More Evidence` — send structured message to both parties requesting specific evidence.
- Auto-notifies both parties of ruling via email and in-app notification.

### Module 6: Job Post & Content Moderation
- Review newly published job posts flagged by automated spam/content filters.
- Admin actions: `Approve`, `Remove`, `Edit`, `Warn Client Account`.
- Keyword blacklist management (block scam keywords like "WhatsApp only", "pay outside Catalyst").

### Module 7: Platform Configuration (Super Admin Only)
- **Configurable Parameters**:
  - Default review window hours (currently 120).
  - Maximum free revision rounds (currently 2).
  - Subscription plan pricing and connects allocation.
  - Gateway fee percentage cap.
  - KYC threshold (minimum payout without BVN currently ₦50,000).
  - Featured job listing price (currently ₦5,000).
- Changes are saved to `platform_settings` table and cached.

---

## 4. Admin Panel Database Tables

```sql
CREATE TABLE `admin_users` (
  `id` INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `name` VARCHAR(100) NOT NULL,
  `email` VARCHAR(191) NOT NULL UNIQUE,
  `password` VARCHAR(255) NOT NULL,
  `role` ENUM('SUPER_ADMIN', 'MODERATOR', 'FINANCE_MANAGER', 'SUPPORT_AGENT') NOT NULL,
  `last_login_at` TIMESTAMP NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `platform_settings` (
  `key` VARCHAR(100) NOT NULL PRIMARY KEY,
  `value` TEXT NOT NULL,
  `updated_by` INT UNSIGNED NULL,
  `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (`updated_by`) REFERENCES `admin_users`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `platform_settings` (`key`, `value`) VALUES
('review_window_default_hours', '120'),
('max_free_revisions', '2'),
('kyc_free_payout_threshold_ngn', '50000'),
('featured_job_fee_ngn', '5000'),
('extended_review_fee_ngn', '3000'),
('extra_revision_fee_ngn', '2500');

CREATE TABLE `admin_audit_log` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `admin_id` INT UNSIGNED NOT NULL,
  `action` VARCHAR(100) NOT NULL,
  `target_type` VARCHAR(50) NOT NULL,
  `target_id` BIGINT UNSIGNED NOT NULL,
  `notes` TEXT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`admin_id`) REFERENCES `admin_users`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

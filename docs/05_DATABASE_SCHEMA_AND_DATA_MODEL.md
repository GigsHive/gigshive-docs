# 05. Database Schema & Data Model - Catalyst Platform

## 1. Relational Database Overview (MySQL 8.0 / MariaDB 10.6+)

The Catalyst database schema supports both **Digital Creators** and **Non-Technical Trades & Artisans** (Fashion, Furniture, Plumbing, Electrical, Events), featuring an **Itemized Quotation Workflow** alongside traditional Fixed Price and Milestone contracts.

---

## 2. SQL Data Definition Language (DDL) Schema

```sql
-- -------------------------------------------------------------
-- 1. USERS, PROFILES & MANDATORY KYC
-- -------------------------------------------------------------
CREATE TABLE `users` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `first_name` VARCHAR(100) NOT NULL,
  `last_name` VARCHAR(100) NOT NULL,
  `email` VARCHAR(191) NOT NULL UNIQUE,
  `password` VARCHAR(255) NOT NULL,
  `phone_number` VARCHAR(20) NULL,
  `role` ENUM('CLIENT', 'CREATOR', 'ADMIN') NOT NULL DEFAULT 'CREATOR',
  `active_profile` ENUM('CLIENT', 'CREATOR') NOT NULL DEFAULT 'CREATOR',
  `email_verified_at` TIMESTAMP NULL,
  `kyc_status` ENUM('UNVERIFIED', 'PENDING', 'VERIFIED', 'REJECTED') DEFAULT 'UNVERIFIED',
  `bvn_hash` VARCHAR(255) NULL,
  `is_publicly_visible` BOOLEAN DEFAULT FALSE, -- Flips to TRUE only after KYC verification
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX `idx_users_email` (`email`),
  INDEX `idx_users_kyc` (`kyc_status`, `is_publicly_visible`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `profiles` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `user_id` BIGINT UNSIGNED NOT NULL UNIQUE,
  `title` VARCHAR(150) NULL, -- e.g. "Master Carpenter & Interior Woodworker" or "Laravel Developer"
  `bio` TEXT NULL,
  `location_state` VARCHAR(100) DEFAULT 'Lagos',
  `location_lga` VARCHAR(100) NULL, -- e.g. "Ikeja", "Eti-Osa"
  `country` VARCHAR(50) DEFAULT 'Nigeria',
  `hourly_rate_ngn` DECIMAL(10,2) NULL,
  `skills_json` JSON NULL,
  `company_name` VARCHAR(150) NULL,
  `cac_rc_number` VARCHAR(50) NULL,
  `avatar_path` VARCHAR(255) NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- -------------------------------------------------------------
-- 2. CATEGORIES & TAXONOMY (DIGITAL & PHYSICAL TRADES)
-- -------------------------------------------------------------
CREATE TABLE `categories` (
  `id` INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `name` VARCHAR(100) NOT NULL,
  `slug` VARCHAR(100) NOT NULL UNIQUE,
  `category_type` ENUM('DIGITAL', 'PHYSICAL_TRADE') DEFAULT 'DIGITAL',
  `icon_svg_name` VARCHAR(100) NOT NULL,
  `is_active` BOOLEAN DEFAULT TRUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- -------------------------------------------------------------
-- 3. SUBSCRIPTION PLANS (MONTHLY & ANNUAL WITH 2 MONTHS FREE)
-- -------------------------------------------------------------
CREATE TABLE `subscription_plans` (
  `id` INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `name` VARCHAR(50) NOT NULL, -- Starter, Pro, Agency
  `slug` VARCHAR(50) NOT NULL UNIQUE,
  `price_monthly_ngn` DECIMAL(10,2) NOT NULL,
  `price_annual_ngn` DECIMAL(10,2) NOT NULL, -- Pay for 10 months (2 Months Free)
  `connects_per_month` INT UNSIGNED NOT NULL,
  `badge_type` VARCHAR(50) DEFAULT 'STARTER',
  `is_featured_in_search` BOOLEAN DEFAULT FALSE,
  `is_active` BOOLEAN DEFAULT TRUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `subscription_plans` (`name`, `slug`, `price_monthly_ngn`, `price_annual_ngn`, `connects_per_month`, `badge_type`, `is_featured_in_search`) VALUES
('Starter (Basic)', 'starter', 2500.00, 25000.00, 20, 'STANDARD', 0),
('Pro (Popular)', 'pro', 5500.00, 55000.00, 50, 'VERIFIED_PRO', 1),
('Agency (Enterprise)', 'agency', 14000.00, 140000.00, 150, 'AGENCY_BADGE', 1);

CREATE TABLE `user_subscriptions` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `user_id` BIGINT UNSIGNED NOT NULL,
  `plan_id` INT UNSIGNED NOT NULL,
  `billing_cycle` ENUM('MONTHLY', 'ANNUAL') NOT NULL DEFAULT 'MONTHLY',
  `paystack_authorization_code` VARCHAR(255) NULL,
  `connects_remaining` INT UNSIGNED DEFAULT 0,
  `status` ENUM('ACTIVE', 'PAST_DUE', 'CANCELLED') DEFAULT 'ACTIVE',
  `renews_at` TIMESTAMP NOT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`plan_id`) REFERENCES `subscription_plans`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- -------------------------------------------------------------
-- 4. JOBS & PROPOSALS / ITEMIZED QUOTATIONS
-- -------------------------------------------------------------
CREATE TABLE `jobs` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `client_id` BIGINT UNSIGNED NOT NULL,
  `category_id` INT UNSIGNED NOT NULL,
  `subcategory_id` INT UNSIGNED NOT NULL,
  `title` VARCHAR(255) NOT NULL,
  `slug` VARCHAR(255) NOT NULL UNIQUE,
  `description` LONGTEXT NOT NULL,
  `job_type` ENUM('FIXED_PRICE', 'MILESTONE_BASED', 'REQUEST_FOR_QUOTE') NOT NULL DEFAULT 'FIXED_PRICE',
  `budget_ngn` DECIMAL(12,2) NULL,
  `location_state` VARCHAR(100) DEFAULT 'Lagos',
  `location_lga` VARCHAR(100) NULL,
  `site_inspection_required` BOOLEAN DEFAULT FALSE,
  `experience_level` ENUM('ENTRY', 'INTERMEDIATE', 'EXPERT') DEFAULT 'INTERMEDIATE',
  `review_period_days` INT UNSIGNED DEFAULT 5, -- Default 5-day review timer
  `status` ENUM('DRAFT', 'OPEN', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED') DEFAULT 'OPEN',
  `is_featured` BOOLEAN DEFAULT FALSE,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`client_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`category_id`) REFERENCES `categories`(`id`),
  INDEX `idx_jobs_status` (`status`),
  INDEX `idx_jobs_location` (`location_state`, `location_lga`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `proposals` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `job_id` BIGINT UNSIGNED NOT NULL,
  `creator_id` BIGINT UNSIGNED NOT NULL,
  `cover_letter` TEXT NOT NULL,
  `bid_amount_ngn` DECIMAL(12,2) NOT NULL,
  `estimated_days` INT UNSIGNED NOT NULL,
  `quotation_json` JSON NULL, -- Itemized quotation breakdown (materials, labor, transport, line items)
  `status` ENUM('SUBMITTED', 'SHORTLISTED', 'ACCEPTED', 'REJECTED') DEFAULT 'SUBMITTED',
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`job_id`) REFERENCES `jobs`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`creator_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  UNIQUE KEY `uniq_job_creator` (`job_id`, `creator_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- -------------------------------------------------------------
-- 5. IN-APP MESSAGING SYSTEM
-- -------------------------------------------------------------
CREATE TABLE `conversations` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `job_id` BIGINT UNSIGNED NULL,
  `contract_id` BIGINT UNSIGNED NULL,
  `client_id` BIGINT UNSIGNED NOT NULL,
  `creator_id` BIGINT UNSIGNED NOT NULL,
  `last_message_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`client_id`) REFERENCES `users`(`id`),
  FOREIGN KEY (`creator_id`) REFERENCES `users`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `messages` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `conversation_id` BIGINT UNSIGNED NOT NULL,
  `sender_id` BIGINT UNSIGNED NOT NULL,
  `message_body` TEXT NOT NULL,
  `is_system_event` BOOLEAN DEFAULT FALSE,
  `is_read` BOOLEAN DEFAULT FALSE,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`conversation_id`) REFERENCES `conversations`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`sender_id`) REFERENCES `users`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- -------------------------------------------------------------
-- 6. CONTRACTS, ADD-ONS & SUBMISSIONS
-- -------------------------------------------------------------
CREATE TABLE `contracts` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `job_id` BIGINT UNSIGNED NOT NULL,
  `proposal_id` BIGINT UNSIGNED NOT NULL,
  `client_id` BIGINT UNSIGNED NOT NULL,
  `creator_id` BIGINT UNSIGNED NOT NULL,
  `job_budget_ngn` DECIMAL(12,2) NOT NULL,
  `total_addons_fee_ngn` DECIMAL(10,2) DEFAULT 0.00,
  `total_escrow_amount_ngn` DECIMAL(12,2) NOT NULL,
  `escrow_status` ENUM('AWAITING_FUNDING', 'FUNDED_LOCKED', 'SUBMITTED_UNDER_REVIEW', 'FUNDS_RELEASED', 'DISPUTED') DEFAULT 'AWAITING_FUNDING',
  `review_window_hours` INT UNSIGNED DEFAULT 120, -- Default 5 Days
  `max_revisions_allowed` INT UNSIGNED DEFAULT 2,
  `revisions_used` INT UNSIGNED DEFAULT 0,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`job_id`) REFERENCES `jobs`(`id`),
  FOREIGN KEY (`proposal_id`) REFERENCES `proposals`(`id`),
  FOREIGN KEY (`client_id`) REFERENCES `users`(`id`),
  FOREIGN KEY (`creator_id`) REFERENCES `users`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `contract_addons` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `contract_id` BIGINT UNSIGNED NOT NULL,
  `addon_type` ENUM('EXTENDED_REVIEW_WINDOW', 'EXTRA_REVISION_ROUND', 'FEATURED_JOB', 'URGENT_DISPUTE_ARBITRATION') NOT NULL,
  `fee_ngn` DECIMAL(10,2) NOT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`contract_id`) REFERENCES `contracts`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `submissions` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `contract_id` BIGINT UNSIGNED NOT NULL,
  `creator_notes` TEXT NOT NULL,
  `deliverable_urls_json` JSON NOT NULL,
  `submitted_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  `review_deadline` TIMESTAMP NOT NULL,
  `status` ENUM('UNDER_REVIEW', 'REVISION_REQUESTED', 'APPROVED', 'AUTO_APPROVED', 'DISPUTED') DEFAULT 'UNDER_REVIEW',
  FOREIGN KEY (`contract_id`) REFERENCES `contracts`(`id`),
  INDEX `idx_review_deadline` (`status`, `review_deadline`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- -------------------------------------------------------------
-- 7. ESCROW & WALLET LEDGER
-- -------------------------------------------------------------
CREATE TABLE `wallets` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `user_id` BIGINT UNSIGNED NOT NULL UNIQUE,
  `available_balance_ngn` DECIMAL(14,2) DEFAULT 0.00,
  `pending_escrow_ngn` DECIMAL(14,2) DEFAULT 0.00,
  `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `escrow_transactions` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `contract_id` BIGINT UNSIGNED NOT NULL,
  `reference` VARCHAR(100) NOT NULL UNIQUE,
  `amount_ngn` DECIMAL(14,2) NOT NULL,
  `gateway_fee_ngn` DECIMAL(10,2) DEFAULT 0.00,
  `transaction_type` ENUM('DEPOSIT_LOCK', 'RELEASE_CREATOR', 'REFUND_CLIENT', 'DISPUTE_SPLIT') NOT NULL,
  `payment_gateway` ENUM('PAYSTACK', 'FLUTTERWAVE', 'WALLET_INTERNAL') DEFAULT 'PAYSTACK',
  `gateway_response_json` JSON NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`contract_id`) REFERENCES `contracts`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `payout_requests` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `user_id` BIGINT UNSIGNED NOT NULL,
  `amount_ngn` DECIMAL(14,2) NOT NULL,
  `bank_name` VARCHAR(100) NOT NULL,
  `account_number` VARCHAR(15) NOT NULL,
  `account_name` VARCHAR(150) NOT NULL,
  `paystack_transfer_code` VARCHAR(100) NULL,
  `status` ENUM('PENDING', 'SUCCESSFUL', 'FAILED') DEFAULT 'PENDING',
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

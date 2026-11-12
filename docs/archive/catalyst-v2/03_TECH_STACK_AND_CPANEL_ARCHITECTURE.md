# 03. Tech Stack & cPanel Architecture - Catalyst Platform

## 1. Core Stack Choice: **Laravel 13 + Vue 3 / Inertia.js & Tailwind CSS**

For deploying Catalyst to a cPanel hosting environment with maximum performance, security, and developer productivity, the core stack is **Laravel 13 (PHP 8.3+) with Vue 3 via Inertia.js**.

```
+------------------------------------------------------------------------------------+
|                                  cPanel Server                                     |
|                                                                                    |
|  +-----------------------------------+      +-----------------------------------+  |
|  |     Apache / LiteSpeed Web        |      |         MySQL / MariaDB           |  |
|  |    (public_html / SSL / HTTPS)    |      |      (Catalyst Relational DB)     |  |
|  +-----------------+-----------------+      +-----------------+-----------------+  |
|                    |                                          |                    |
|                    v                                          v                    |
|  +-----------------------------------------------------------------------------+  |
|  |                       Laravel 13 + Vue 3 (Inertia.js)                       |  |
|  |                                                                             |  |
|  |  [Vue 3 SPA Pages & In-App Chat]  <--Inertia Bridge--> [Laravel Controllers] |  |
|  |                                                                             |  |
|  |  [Escrow State Engine]  [BVN KYC Service]  [Paystack Webhooks & Transfers]  |  |
|  +-----------------------------------------------------------------------------+  |
|                                                                                    |
|  +-----------------------------------------------------------------------------+  |
|  |                         cPanel Cron Job (Every 1 Min)                       |  |
|  |                   * * * * * php /home/user/catalyst/artisan schedule:run      |  |
|  +-----------------------------------------------------------------------------+  |
+------------------------------------------------------------------------------------+
```

---

## 2. In-App Messaging System Architecture on cPanel

To provide a smooth messaging experience on cPanel without requiring complex WebSocket daemons (like Node.js socket servers or Supervisor processes), Catalyst implements an **Optimized Inertia/Vue 3 Polling & Notification Engine**:

### Architectural Components:
1. **Frontend UI**: Vue 3 Reactive Chat Interface (`ChatWindow.vue`, `MessageBubble.vue`, `AttachmentPreview.vue`).
2. **Backend Storage**: Relational tables `conversations`, `messages`, and `message_attachments` in MySQL.
3. **Polling Strategy**: Vue 3 active chat window uses intelligent background polling (every 3 to 5 seconds when chat tab is open, stopping when tab is unfocused).
4. **Notification System**: Unread message badges updated via Inertia page props.

---

## 3. Project Directory Structure

```
catalyst/
├── app/
│   ├── Console/
│   │   └── Commands/
│   │       ├── CheckReviewTimers.php       # Processes 5-day review auto-approvals
│   │       └── ProcessSubscriptions.php    # Handles monthly & annual renewals
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/
│   │   │   │   └── KycVerificationController.php # Mandatory immediate BVN check
│   │   │   ├── ChatController.php          # In-App Messaging System
│   │   │   ├── JobController.php
│   │   │   ├── ProposalController.php
│   │   │   ├── EscrowController.php
│   │   │   ├── SubmissionController.php
│   │   │   ├── SubscriptionController.php  # Monthly & Annual plans
│   │   │   └── WalletController.php
│   │   └── Middleware/
│   │       ├── EnsureProfileIsVerified.php  # Blocks unverified profiles
│   │       └── CheckActiveSubscription.php # Restricts non-subscribed creators
│   ├── Models/
│   │   ├── User.php
│   │   ├── Conversation.php
│   │   ├── Message.php
│   │   ├── SubscriptionPlan.php
│   │   ├── Contract.php
│   │   ├── Submission.php
│   │   └── EscrowTransaction.php
│   └── Services/
│       ├── KycService.php                 # Paystack/SmileID BVN resolution
│       ├── EscrowService.php               # Atomic escrow locks & add-on fee calculations
│       └── PaystackService.php
├── resources/
│   ├── js/                                 # Vue 3 Components
│   │   ├── Components/
│   │   │   ├── Chat/                       # In-App Messaging Components
│   │   │   │   ├── ChatThread.vue
│   │   │   │   └── MessageInput.vue
│   │   │   └── VerificationBanner.vue
│   │   ├── Pages/
│   │   │   ├── Auth/VerifyKyc.vue          # Immediate mandatory verification page
│   │   │   ├── Jobs/
│   │   │   ├── Chat/Index.vue
│   │   │   ├── Subscriptions/PlanSelection.vue
│   │   │   └── Escrow/
│   │   └── app.js
│   └── views/
│       └── app.blade.php
```

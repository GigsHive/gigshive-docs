# 13. Notification System Plan - Catalyst Platform

## 1. Overview

Catalyst's Notification System is a multi-channel engine that keeps both Creators and Clients informed at every stage of the job lifecycle. It operates across three delivery channels:

1. **In-App Notifications** — Real-time bell/badge counter inside the platform.
2. **Email Notifications** — SMTP transactional emails via Catalyst mail server or Resend/Mailersend API.
3. **SMS Notifications** — Nigeria-optimized SMS via [Termii](https://termii.com) API (supports NGN, DND-compliant).

---

## 2. Notification Event Trigger Map

### Authentication & KYC

| Event | Recipient | In-App | Email | SMS |
| :--- | :--- | :---: | :---: | :---: |
| Welcome / Account created | New User | ✅ | ✅ | ✅ |
| Email verification link sent | New User | — | ✅ | — |
| BVN/NIN verification approved | Creator | ✅ | ✅ | ✅ |
| BVN/NIN verification rejected | Creator | ✅ | ✅ | — |
| KYC pending Admin manual review | Creator | ✅ | ✅ | — |
| Password reset link sent | User | — | ✅ | — |

---

### Subscriptions & Connects

| Event | Recipient | In-App | Email | SMS |
| :--- | :--- | :---: | :---: | :---: |
| Subscription activated | Creator | ✅ | ✅ | ✅ |
| Connects credited to account | Creator | ✅ | — | — |
| Subscription renewal successful | Creator | ✅ | ✅ | — |
| Subscription renewal failed (1st attempt) | Creator | ✅ | ✅ | ✅ |
| Subscription expired / deactivated | Creator | ✅ | ✅ | ✅ |
| Connects running low (< 5 remaining) | Creator | ✅ | ✅ | — |

---

### Job Posting & Proposals

| Event | Recipient | In-App | Email | SMS |
| :--- | :--- | :---: | :---: | :---: |
| Job post published | Client | ✅ | ✅ | — |
| New proposal received | Client | ✅ | ✅ | ✅ |
| Creator invited to apply | Creator | ✅ | ✅ | ✅ |
| Proposal shortlisted | Creator | ✅ | ✅ | — |
| Proposal accepted (Contract created) | Creator | ✅ | ✅ | ✅ |
| Proposal rejected | Creator | ✅ | ✅ | — |

---

### Escrow & Contracts

| Event | Recipient | In-App | Email | SMS |
| :--- | :--- | :---: | :---: | :---: |
| Contract created, awaiting funding | Client | ✅ | ✅ | ✅ |
| Escrow funded successfully | Creator | ✅ | ✅ | ✅ |
| Escrow payment failed | Client | ✅ | ✅ | ✅ |
| Work submitted by creator | Client | ✅ | ✅ | ✅ |
| Review timer started (5 days countdown) | Client | ✅ | ✅ | — |
| Review timer reminder — 24 hours left | Client | ✅ | ✅ | ✅ |
| Work approved by client | Creator | ✅ | ✅ | ✅ |
| Funds auto-released (timer expired) | Creator + Client | ✅ | ✅ | ✅ |
| Revision requested | Creator | ✅ | ✅ | ✅ |
| Dispute raised | Creator + Client + Admin | ✅ | ✅ | ✅ |
| Dispute resolved by Admin | Creator + Client | ✅ | ✅ | ✅ |

---

### Wallet & Payouts

| Event | Recipient | In-App | Email | SMS |
| :--- | :--- | :---: | :---: | :---: |
| Funds credited to wallet | Creator | ✅ | ✅ | ✅ |
| Payout request submitted | Creator | ✅ | ✅ | — |
| Payout successful (bank transfer) | Creator | ✅ | ✅ | ✅ |
| Payout failed / returned | Creator | ✅ | ✅ | ✅ |

---

### In-App Messaging

| Event | Recipient | In-App | Email | SMS |
| :--- | :--- | :---: | :---: | :---: |
| New message received (user offline) | Recipient | ✅ | ✅ | — |
| Message with attachment received | Recipient | ✅ | ✅ | — |
| System event in chat (e.g. escrow funded) | Both | ✅ | — | — |

---

## 3. Notification Stack Architecture on cPanel

### Implementation using Laravel's Notification System:
```php
// Example: Escrow Funded Notification
php artisan make:notification EscrowFundedNotification

// Dispatches via queue (async) to all channels
Notification::send($creator, new EscrowFundedNotification($contract));
```

### Laravel Notification Channels:
- **Database (In-App)**: `->via('database')` → stored in `notifications` table, read by Vue 3 polling.
- **Mail**: `->via('mail')` → uses Laravel Mailable with Blade email templates.
- **SMS via Termii**: Custom `TermiiChannel::class` driver using Termii Nigeria API.

### Termii SMS Integration (Nigeria):
```php
// config/termii.php
return [
    'api_key' => env('TERMII_API_KEY'),
    'sender_id' => 'Catalyst',  // Registered sender ID in Nigeria
    'base_url' => 'https://api.ng.termii.com/api/sms/send',
];
```

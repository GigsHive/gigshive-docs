# 23. Error States & Edge Case Handling - Catalyst Platform

## 1. Overview

A platform handling real money must have defined behavior for every failure scenario. This document maps every known failure mode to its recovery action, UI state, user communication, and fallback.

---

## 2. Payment Gateway Failures

### Case: Paystack Webhook Not Delivered
**Scenario**: Client pays successfully but the `charge.success` webhook fails to arrive (network blip, downtime).

| Step | Action |
| :--- | :--- |
| **Detection** | `catalyst:verify-pending-transfers` cron runs every 15 min, finds contracts stuck in `AWAITING_FUNDING` for > 30 min with a payment reference |
| **Recovery** | Command calls `GET /transaction/verify/{reference}` on Paystack API to confirm payment status |
| **If Confirmed** | Manually replay escrow lock logic, notify creator, update contract state |
| **If Unconfirmed** | Leave in `AWAITING_FUNDING`, email client with payment status check link |

---

### Case: Paystack Is Completely Down
**Scenario**: Paystack API returns 5xx errors or is unreachable.

| Layer | Response |
| :--- | :--- |
| **Checkout Attempt** | Show user: *"Our payment processor is temporarily unavailable. Please try again in a few minutes."* |
| **Webhook Receipt** | Webhook queue is MySQL-backed — messages received when gateway recovers are processed sequentially |
| **Payout Attempt** | Show user: *"Transfers are temporarily delayed. Your funds are safe and will be processed shortly."* |
| **Admin Alert** | Finance manager receives automatic email alert when Paystack API returns consecutive 5xx errors |

---

### Case: Payout Transfer Fails / Bank Account Closed
**Scenario**: Creator requests withdrawal to an account that is closed or has issues.

| Step | Action |
| :--- | :--- |
| **Detection** | Paystack transfer webhook returns `transfer.failed` event |
| **Recovery** | Immediately re-credit withdrawn amount back to creator's `available_balance_ngn` in wallet |
| **User Notification** | Email + in-app: *"Your withdrawal of ₦X failed. Funds have been returned to your wallet. Reason: {gateway_reason}. Please verify your bank account details."* |
| **Retry** | Creator updates bank details and submits a new withdrawal request |

---

## 3. Review Timer & Contract Edge Cases

### Case: Creator Deletes Account During Active Contract
**Scenario**: A creator in an active `FUNDED_LOCKED` or `SUBMITTED_UNDER_REVIEW` contract tries to delete their account.

| Step | Action |
| :--- | :--- |
| **Prevention** | Account deletion request is blocked if creator has active contracts (`FUNDED_LOCKED`, `SUBMITTED_UNDER_REVIEW`, `DISPUTED`). Show: *"You cannot delete your account while you have active contracts."* |
| **Wallet Balance** | If creator has Available Wallet balance, they must withdraw it before deletion is allowed |

---

### Case: Client Disappears After Escrow Is Funded
**Scenario**: Client funds escrow, creator submits work, but client never responds to the review window and also does not check the auto-release.

| Step | Action |
| :--- | :--- |
| **Timer Running** | 24-hour reminder email + SMS sent to client |
| **Timer Expires** | `CheckReviewTimers` cron auto-approves. Funds released to creator. Both parties emailed. Contract status → `AUTO_APPROVED`. |
| **This is by design** — creators are protected. |

---

### Case: Creator Submits Work But No Files Included
**Scenario**: Creator marks submission as complete but did not actually attach any deliverable files or links.

| Step | Action |
| :--- | :--- |
| **Validation** | Backend `StoreSubmissionRequest` requires at least one of: file attachments OR at least one URL in `deliverable_urls_json` |
| **UI** | Form submit button disabled until requirement met. Inline validation message shown. |

---

### Case: Review Timer Extended by Admin During Dispute
**Scenario**: A dispute is raised 2 hours before the auto-release timer fires.

| Step | Action |
| :--- | :--- |
| **Dispute Action** | `DisputeService::raise()` immediately sets contract to `DISPUTED` status and **disables** the review timer auto-release check for this contract |
| **Cron Guard** | `CheckReviewTimers` command skips any contract with `escrow_status = DISPUTED` |
| **Resolution** | Timer only matters again if Admin closes dispute without a ruling (returns to review state) |

---

## 4. Authentication & Account Edge Cases

### Case: BVN Already Used by Another Account
**Scenario**: A person tries to register a second account using a BVN that's already verified on another account (duplicate identity).

| Step | Action |
| :--- | :--- |
| **Detection** | On BVN submission, hash the input BVN and check against all `bvn_hash` values in the `users` table |
| **Result** | If hash matches an existing account: Reject with message: *"This identity document is already linked to a Catalyst account. If you believe this is an error, contact support@catalyst.ng."* |
| **Admin Alert** | Log the attempt with timestamp and user ID for Admin security review |

---

### Case: Email Verification Link Expired
**Scenario**: User registers, clicks verification link 2 hours later (link expires in 60 min).

| Step | Action |
| :--- | :--- |
| **Detection** | Laravel's signed URL verification detects expired link |
| **UI** | Redirect to: *"Your verification link has expired. Click below to request a new one."* |
| **Action** | Resend button triggers a new signed verification email |

---

## 5. In-App Messaging Edge Cases

### Case: Off-Platform Contact Detected in Chat
**Scenario**: A user posts a phone number or WhatsApp link in the chat before escrow is funded.

| Step | Action |
| :--- | :--- |
| **Detection** | Message content scanned server-side with regex patterns for: Nigerian phone formats (`080x`, `090x`, `070x`), WhatsApp URLs, Telegram links, personal email patterns before contract is in `FUNDED_LOCKED` state |
| **Action** | Message is saved but the contact information is masked: `"I can be reached at *** (contact sharing restricted before escrow is funded)"` |
| **Warning** | Sender receives in-app warning: *"Contact sharing is restricted before your contract escrow is funded to protect both parties."* |
| **Three Violations** | Account flagged for Admin moderation review |

---

## 6. File Upload Edge Cases

### Case: Malicious File Upload Attempt
**Scenario**: User attempts to upload a `.php` or `.exe` file disguised with a `.pdf` extension.

| Step | Action |
| :--- | :--- |
| **Detection** | Laravel validation checks both `mimes:` (extension) AND `mimetypes:` (actual MIME type from file header) |
| **Action** | Upload rejected with error: *"This file type is not allowed."* |
| **Storage Safety** | All uploads stored in `storage/app/private/` (never in `public/`) and served only via temporary signed URLs |

---

## 7. Summary Error Response Format

All API error responses follow a consistent JSON envelope:
```json
{
  "success": false,
  "message": "Human-readable error description shown to user",
  "errors": {
    "field_name": ["Specific validation error for this field"]
  },
  "error_code": "ESCROW_ALREADY_RELEASED"
}
```

### Platform Error Code Registry:
| Code | Meaning |
| :--- | :--- |
| `ESCROW_ALREADY_RELEASED` | Attempt to release already-released escrow |
| `DISPUTE_WINDOW_CLOSED` | Dispute raised after timer expired |
| `INSUFFICIENT_CONNECTS` | Not enough connects to submit proposal |
| `SUBSCRIPTION_INACTIVE` | Creator's subscription is expired |
| `KYC_REQUIRED` | Action blocked — identity not verified |
| `DUPLICATE_BVN` | BVN already linked to another account |
| `PAYOUT_FAILED` | Paystack transfer rejection |
| `WEBHOOK_SIGNATURE_INVALID` | Webhook request failed signature check |

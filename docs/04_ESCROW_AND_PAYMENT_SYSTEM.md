# 04. Escrow & Payment System Architecture - Catalyst Platform

## 1. Escrow Overview & Financial Ledger Mechanics

The Escrow system is the trust engine of Catalyst. It holds money safely in a designated platform escrow bank account (managed via Paystack/Flutterwave merchant balance) while work is in progress.

### Financial Guarantees:
1. **Zero Double-Spending**: Escrow operations are wrapped in SQL atomic database transactions (`DB::beginTransaction()`).
2. **Immutable Audit Ledger**: Every money movement generates an entry in `escrow_transactions` with a cryptographically verified payload.
3. **0% Creator Deduction**: When ₦100,000 is placed in escrow for an approved milestone, **exactly ₦100,000** is credited to the Creator's Available Wallet upon approval.

---

## 2. Complete Escrow State Machine

```
               +----------------------+
               |   AWAITING_FUNDING   |  <-- Proposal Accepted by Company
               +----------+-----------+
                          |
                          | Company deposits funds via Paystack (Cards/Transfer/USSD)
                          v
               +----------------------+
               |    FUNDED_LOCKED     |  <-- Work begins, Creator works on project
               +----------+-----------+
                          |
                          | Creator submits work deliverables
                          v
               +----------------------+
               | SUBMITTED_IN_REVIEW  |  <-- 5-Day Review Timer Initiated (120 Hours)
               +----+-------------+---+
                    |             |
     +--------------+             +---------------+
     |                                            |
     | Company Approves OR Timer Expires          | Company Requests Revision
     v                                            v
+----+-----------------+                  +-------+--------------+
|   FUNDS_RELEASED     |                  |   REVISION_REQUESTED |
+----+-----------------+                  +-------+--------------+
     |                                            |
     v                                            | Creator resubmits work
[Credited to Creator Wallet]                      v
                                          +-------+--------------+
                                          | SUBMITTED_IN_REVIEW  |
                                          +-------+--------------+
                                                  |
                                                  | If unresolved / disputed
                                                  v
                                          +-------+--------------+
                                          |       DISPUTED       |  <-- Escrow Frozen
                                          +-------+--------------+
                                                  |
                                                  | Admin Arbitrates Contract
                                                  v
                                      +-----------+-----------+
                                      |                       |
                                      v                       v
                          +-----------+----------+  +---------+------------+
                          |  PARTIAL/FULL REFUND |  |  FULL/PARTIAL RELEASE|
                          +----------------------+  +----------------------+
```

---

## 3. Nigerian Payment Gateway Integration (Paystack & Flutterwave)

Catalyst integrates **Paystack** (primary) and **Flutterwave** (secondary fallback) to process payments in Nigerian Naira (NGN).

### A. Escrow Funding Channels for Companies
1. **Debit / Credit Cards**: Mastercard, Visa, Verve issued by Nigerian banks.
2. **Instant Bank Transfer (Dedicated Virtual Account)**: Paystack generates a dynamic 10-digit NGN account number (e.g., Wema Bank / Sterling / Providus). Company transfers money via their bank app; Webhook automatically confirms funding in seconds.
3. **USSD Code**: (*737#, *919#, *894#, etc.) for quick mobile phone approvals.

### B. Gateway Payment Flow Code Concept (Paystack Service)

```php
// Paystack Initialization for Escrow Funding
public function initializeEscrowDeposit(Contract $contract, User $company): array
{
    $gatewayFee = ceil(($contract->amount * 0.015) + 100);
    if ($gatewayFee > 2000) $gatewayFee = 2000; // Paystack cap

    $totalCharge = $contract->amount + $gatewayFee;

    $response = Http::withToken(config('paystack.secret_key'))
        ->post('https://api.paystack.co/transaction/initialize', [
            'amount' => $totalCharge * 100, // Amount in kobo
            'email' => $company->email,
            'reference' => 'CAT_ESCROW_' . $contract->id . '_' . time(),
            'callback_url' => route('escrow.verify'),
            'metadata' => [
                'contract_id' => $contract->id,
                'type' => 'ESCROW_DEPOSIT',
                'company_id' => $company->id,
            ]
        ]);

    return $response->json();
}
```

---

## 4. Webhook Processing & Security

Webhooks are critical for receiving real-time bank transfer notifications.

### Webhook Verification Middleware:
```php
public function handle(Request $request, Closure $next)
{
    $signature = $request->header('x-paystack-signature');
    $secret = config('paystack.secret_key');

    if (!$signature || $signature !== hash_hmac('sha512', $request->getContent(), $secret)) {
        return response()->json(['message' => 'Invalid webhook signature'], 401);
    }

    return $next($request);
}
```

### Webhook Handler Actions:
- `charge.success`: Validate reference prefix. If `CAT_ESCROW_*`, update contract escrow status to `FUNDED_LOCKED`. Notify creator.
- `subscription.create` / `invoice.update`: Renew creator subscription and grant 50 proposal connects.

---

## 5. Automated Review Window & Timer Execution

When a creator submits work, the 5-day review timer is established:

```php
// Command: app/Console/Commands/CheckReviewTimers.php
public function handle()
{
    $expiredSubmissions = Submission::where('status', 'UNDER_REVIEW')
        ->where('review_deadline', '<=', now())
        ->get();

    foreach ($expiredSubmissions as $submission) {
        DB::transaction(function () use ($submission) {
            $contract = $submission->contract;

            // Release escrow to creator wallet
            $this->escrowService->releaseFundsToCreator(
                $contract, 
                'AUTO_APPROVED_EXPIRED_TIMER'
            );

            $submission->update(['status' => 'AUTO_APPROVED']);
            
            // Notify both parties
            Notification::send([$contract->client, $contract->creator], new ReviewTimerExpiredNotification($contract));
        });
    }
}
```

---

## 6. Creator Subscriptions & Paystack Recurring Billing

Creators subscribe to monthly tiers (Basic, Pro, Agency) to keep 100% of their project earnings.

### Billing Lifecycle:
1. **First Checkout**: Creator selects tier (e.g. Pro Plan @ ₦5,000/month).
2. **Card Tokenization**: Paystack generates an authorization code (`AUTH_xxxxxxxxx`).
3. **Monthly Cron Billing**:
   ```php
   // Execute charge on tokenized card
   $response = Http::withToken(config('paystack.secret_key'))
       ->post('https://api.paystack.co/transaction/charge_token', [
           'authorization_code' => $subscription->card_token,
           'email' => $creator->email,
           'amount' => 500000, // ₦5,000 in kobo
       ]);
   ```
4. **Subscription Status Lock**: If recurring charge fails after 3 retries over 48 hours, subscription reverts to `INACTIVE`. Creator profile is restricted from placing new proposals until reactivated.

---

## 7. Nigerian Direct Bank Transfers (Creator Payouts)

When a Creator requests payout of their Available Wallet balance:

### 1. Bank Account Name Inquiry:
Creator enters Account Number & Selects Bank (e.g., Kuda, GTB, Zenith, OPay).
```http
GET https://api.paystack.co/bank/resolve?account_number=3000123456&bank_code=50211
```
Returns: `account_name: "CHUKWUEMEKA ADEBAYO"` (Guarantees money reaches the exact person).

### 2. Transfer Recipient Creation:
```php
$recipient = Paystack::createTransferRecipient([
    'type' => 'nuban',
    'name' => $creator->bank_account_name,
    'account_number' => $creator->bank_account_number,
    'bank_code' => $creator->bank_code,
    'currency' => 'NGN'
]);
```

### 3. Instant Transfer Execution:
```php
$transfer = Paystack::initiateTransfer([
    'source' => 'balance',
    'amount' => $amountInKobo,
    'recipient' => $recipient['recipient_code'],
    'reason' => 'Catalyst Creator Payout - Contract #' . $contractId
]);
```
Funds land in the Creator's local bank account within 10–60 seconds.

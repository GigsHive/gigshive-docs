# 21. Financial Reconciliation Plan - Catalyst Platform

## 1. Overview

Catalyst holds real money in escrow. Financial integrity requires that the platform's internal database ledger always matches what is physically held in the Paystack merchant account balance. This document defines how reconciliation works.

---

## 2. The Two Ledgers That Must Always Match

### Ledger A: Catalyst Internal Database
- `escrow_transactions` table records every deposit, release, and refund.
- `wallets` table tracks every creator's available and pending balance.
- Sum of all `FUNDED_LOCKED` escrow amounts = Total NGN currently held in escrow.

### Ledger B: Paystack Merchant Balance
- The actual NGN sitting in the Catalyst Paystack merchant account.
- Accessible via Paystack API: `GET /balance` endpoint.

### The Golden Rule:
```
Paystack Merchant Balance 
  = Sum of all FUNDED_LOCKED escrow amounts
  + Sum of all creator Available Wallet balances
  + Platform revenue retained (gateway fees, add-on fees)
```

---

## 3. Daily Reconciliation Cron Job

Every night at **02:00 WAT**, the `catalyst:reconcile-ledger` command runs:

```php
// app/Console/Commands/ReconcileLedger.php
public function handle()
{
    // 1. Fetch current Paystack merchant balance (in kobo)
    $paystackBalance = $this->paystack->getBalance();
    $paystackNGN = $paystackBalance / 100;

    // 2. Calculate expected balance from internal DB
    $lockedEscrow = Contract::where('escrow_status', 'FUNDED_LOCKED')
        ->sum('total_escrow_amount_ngn');
    
    $creatorWallets = Wallet::sum('available_balance_ngn');
    
    $disputedEscrow = Contract::where('escrow_status', 'DISPUTED')
        ->sum('total_escrow_amount_ngn');

    $expectedBalance = $lockedEscrow + $creatorWallets + $disputedEscrow;

    // 3. Calculate discrepancy
    $discrepancy = $paystackNGN - $expectedBalance;

    // 4. Log reconciliation report
    ReconciliationLog::create([
        'paystack_balance_ngn'  => $paystackNGN,
        'expected_balance_ngn'  => $expectedBalance,
        'discrepancy_ngn'       => $discrepancy,
        'locked_escrow_ngn'     => $lockedEscrow,
        'creator_wallets_ngn'   => $creatorWallets,
        'disputed_escrow_ngn'   => $disputedEscrow,
        'status'                => abs($discrepancy) < 100 ? 'BALANCED' : 'DISCREPANCY_DETECTED',
        'reconciled_at'         => now(),
    ]);

    // 5. Alert finance team if discrepancy > ₦100
    if (abs($discrepancy) >= 100) {
        Notification::route('mail', config('catalyst.finance_email'))
            ->notify(new LedgerDiscrepancyAlert($discrepancy, $paystackNGN, $expectedBalance));
    }
}
```

---

## 4. Reconciliation Database Table

```sql
CREATE TABLE `reconciliation_logs` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `paystack_balance_ngn` DECIMAL(16,2) NOT NULL,
  `expected_balance_ngn` DECIMAL(16,2) NOT NULL,
  `discrepancy_ngn` DECIMAL(16,2) NOT NULL,
  `locked_escrow_ngn` DECIMAL(16,2) NOT NULL,
  `creator_wallets_ngn` DECIMAL(16,2) NOT NULL,
  `disputed_escrow_ngn` DECIMAL(16,2) NOT NULL,
  `status` ENUM('BALANCED', 'DISCREPANCY_DETECTED') NOT NULL,
  `reviewed_by_admin` BOOLEAN DEFAULT FALSE,
  `notes` TEXT NULL,
  `reconciled_at` TIMESTAMP NOT NULL,
  INDEX `idx_reconcile_status` (`status`, `reconciled_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

---

## 5. Webhook Replay & Gap Detection

Paystack webhooks can occasionally fail to deliver. The `catalyst:verify-pending-transfers` command (runs every 15 minutes) handles gap detection:

```php
// Check contracts stuck in AWAITING_FUNDING for > 30 minutes
// This catches cases where payment was made but webhook didn't arrive
$stuckContracts = Contract::where('escrow_status', 'AWAITING_FUNDING')
    ->where('updated_at', '<', now()->subMinutes(30))
    ->get();

foreach ($stuckContracts as $contract) {
    // Manually verify payment reference against Paystack API
    $verification = $this->paystack->verifyTransaction($contract->payment_reference);
    
    if ($verification['data']['status'] === 'success') {
        // Replay the webhook handler manually
        $this->escrowService->lockEscrow($contract);
    }
}
```

---

## 6. Monthly Financial Report (Admin Export)

Finance Manager generates monthly report from Admin Panel including:
- Total MRR (Monthly Recurring Revenue from subscriptions) by plan tier.
- Total escrow processed (deposits, releases, refunds) in NGN.
- Gateway fees collected (Paystack 1.5% cap).
- Add-on revenue (Extended Review, Extra Revisions, Featured Jobs).
- Platform net earnings = Add-on revenue + Subscription revenue.
- Outstanding wallet balances owed to creators.
- Reconciliation log: Number of BALANCED days vs DISCREPANCY_DETECTED days.

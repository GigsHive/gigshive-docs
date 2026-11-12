# 22. Testing Strategy & QA Checklist - Catalyst Platform

## 1. Testing Stack

| Layer                     | Tool                  | Purpose                                             |
| :------------------------ | :-------------------- | :-------------------------------------------------- |
| **Unit Tests**      | Pest PHP (Laravel)    | Test individual service classes and logic           |
| **Feature Tests**   | Pest PHP (HTTP Tests) | Test full request-response cycles, auth, validation |
| **Payment Sandbox** | Paystack Test Mode    | Test all payment flows without real money           |
| **Manual QA**       | Browser + Admin Panel | Final pre-launch checks on real staging server      |

---

## 2. Unit Test Targets (Services & Business Logic)

### `EscrowServiceTest`

```php
it('locks escrow on funded contract', function () { ... });
it('releases funds to creator wallet atomically', function () { ... });
it('prevents double-release on same contract', function () { ... });
it('freezes escrow immediately on dispute', function () { ... });
it('handles split escrow ruling correctly', function () { ... });
```

### `KycServiceTest`

```php
it('approves verified BVN with matching name', function () { ... });
it('rejects BVN with < 85% name match score', function () { ... });
it('hashes BVN and never stores plaintext', function () { ... });
it('blocks blacklisted BVN', function () { ... });
```

### `SubscriptionServiceTest`

```php
it('credits correct connects on plan activation', function () { ... });
it('deducts connects on proposal submission', function () { ... });
it('blocks proposal when connects are zero', function () { ... });
it('renews subscription on billing date', function () { ... });
it('reverts to inactive on failed renewal', function () { ... });
```

### `ReviewTimerCommandTest`

```php
it('auto-releases escrow when review deadline passes', function () { ... });
it('does not release escrow still within review window', function () { ... });
it('does not double-release already released contracts', function () { ... });
it('sends notification to both parties on auto-release', function () { ... });
```

### `ProfileCompletionServiceTest`

```php
it('calculates 100% for fully complete profile', function () { ... });
it('returns 45% for verified but unsubscribed profile', function () { ... });
```

---

## 3. Feature Test Targets (HTTP / Request Lifecycle)

### Authentication

```php
it('registers a new creator with valid data');
it('blocks registration with duplicate email');
it('verifies email via signed URL');
it('rejects login with wrong password');
it('rate limits login after 5 failed attempts');
```

### Job & Proposals

```php
it('client can create a job post after KYC verification');
it('unverified client cannot publish a job');
it('creator can submit proposal and deducts connects');
it('creator cannot submit two proposals for the same job');
it('client can accept a proposal creating a contract');
```

### Escrow & Contracts

```php
it('paystack webhook funds the escrow correctly');
it('rejects webhook with invalid signature');
it('creator can submit deliverables on funded contract');
it('client can approve and release funds manually');
it('client can request revision if under max rounds');
it('client cannot request revision beyond max rounds');
it('dispute freezes escrow and notifies admin');
```

### Wallet & Payouts

```php
it('creator can withdraw available wallet balance');
it('creator cannot withdraw more than available balance');
it('payout request verifies bank account name before transfer');
it('failed payout returns funds to creator wallet');
```

---

## 4. Paystack Sandbox Testing Checklist

Use Paystack **Test Mode** API keys (`pk_test_*` and `sk_test_*`) on the staging server.

| Test Case                    | Paystack Test Card / Method       | Expected Result                                   |
| :--------------------------- | :-------------------------------- | :------------------------------------------------ |
| Successful card payment      | `4084 0840 8408 4081`           | Webhook`charge.success` fires, escrow funded    |
| Declined card                | `4084 0840 8408 0084`           | Payment fails, escrow remains`AWAITING_FUNDING` |
| Successful bank transfer     | Use Paystack test virtual account | Webhook`charge.success` fires                   |
| Successful payout transfer   | Test transfer recipient API       | Transfer succeeds, wallet debited                 |
| Failed payout transfer       | Invalid bank code                 | Transfer fails, wallet re-credited                |
| Subscription renewal charge  | Test authorization code           | Charge succeeds, connects refilled                |
| Subscription renewal failure | Test expired auth code            | Subscription reverts to`PAST_DUE`               |

---

## 5. Manual Pre-Launch QA Checklist

### Auth & KYC

- [ ] Register as Creator → email verification link received → link works
- [ ] BVN/NIN verification form loads → correct name returned → account verified
- [ ] BVN mismatch → account stays `PENDING_VERIFICATION`
- [ ] Register as Client → company profile setup completes

### Job & Proposal Flow

- [ ] Client posts a job → job visible in browse page
- [ ] Creator applies with proposal (connects deducted)
- [ ] Client reviews proposal → accepts → contract created
- [ ] Duplicate proposal blocked (same creator, same job)

### Escrow Flow

- [ ] Client receives contract → clicks Fund Escrow → Paystack modal opens
- [ ] Payment completes → webhook fires → contract goes `FUNDED_LOCKED`
- [ ] Creator receives email + SMS → "Escrow funded, begin work"

### Review & Payout

- [ ] Creator submits deliverables → review timer starts
- [ ] Timer shows on both dashboards, counts down in real-time
- [ ] Client approves → funds appear in creator wallet instantly
- [ ] Auto-release fires after timer expires (test in sandbox with 5-minute timer)
- [ ] Creator withdraws → bank account name confirmed → transfer sent

### Notification Check

- [ ] All critical emails land in inbox (not spam) with correct branding
- [ ] SMS arrives for financial events (escrow funded, payout sent)
- [ ] In-app bell shows unread count correctly

### Admin Panel

- [ ] KYC queue shows pending users → approve → user notified
- [ ] Dispute raised → shows in queue → admin rules → both parties notified
- [ ] Platform settings page saves and affects behavior (test review window change)
- [ ] Reconciliation log shows `BALANCED` after test transactions

### Security

- [ ] `/admin` routes return 403 for non-admin users
- [ ] Unverified creator cannot access proposal form
- [ ] Webhook endpoint rejects requests without valid Paystack signature
- [ ] File uploads reject `.php`, `.exe`, `.sh` extensions

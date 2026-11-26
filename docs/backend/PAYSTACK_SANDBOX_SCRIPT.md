# Paystack sandbox test script (GH-062, checklist section B)

Closes the Paystack facts that tests could not confirm. Run against staging with the Paystack **test** key. `$API` is `https://<staging host>/api/v1`; `$CLIENT` and `$WORKER` are bearer tokens from `POST $API/auth/login`; `$STAFF` is a Finance staff token (`POST $API/staff/auth/login` then `/verify`). Record each result in the checklist.

```bash
H='-H Accept:application/json -H Content-Type:application/json'
auth() { echo "-H Authorization:Bearer\ $1"; }
```

## B1. Our signature check accepts a correctly signed event and refuses a wrong one

No Paystack involved: signs a harmless event with the staging secret.

```bash
BODY='{"event":"charge.success","data":{"reference":"sandbox-check-1"}}'
SIG=$(printf '%s' "$BODY" | openssl dgst -sha512 -hmac "$PAYSTACK_SECRET_KEY" | sed 's/^.* //')
curl -s -o /dev/null -w "%{http_code}\n" -X POST $API/webhooks/paystack -H "X-Paystack-Signature: $SIG" -H 'Content-Type: application/json' -d "$BODY"   # expect 200
curl -s -o /dev/null -w "%{http_code}\n" -X POST $API/webhooks/paystack -H "X-Paystack-Signature: bad"   -H 'Content-Type: application/json' -d "$BODY"   # expect 401
curl -s -o /dev/null -w "%{http_code}\n" -X POST $API/webhooks/fake -H 'X-Fake-Signature: fake-signature' -H 'Content-Type: application/json' -d '{"type":"charge.success"}'   # expect 404
```

Then `GET $API/admin/webhook-events?status=FAILED` (Finance token): the harmless event has no matching payment, so it should finish without failing or settling anything. Note the final status.

## B2. A real card payment arrives with the real header (D-062)

1. As `$CLIENT`, hire a worker so a contract exists in PENDING_FUNDING; call `POST $API/contracts/{id}/fund` with an `Idempotency-Key`; open `authorization_url`.
2. Pay with Paystack's test card for success. Within a minute: `GET $API/contracts/{id}` shows `ACTIVE`.
3. `GET $API/admin/webhook-events` shows a `charge.success` event with status PROCESSED. **Record:** the header name Paystack really sent (check the Paystack dashboard's event log), and whether our check accepted it without any change.
4. Repeat with Paystack's declined test card, and once by closing the payment page; note statuses and events.
5. In the Paystack dashboard, **resend** the successful event: the webhook list must show the same event once, and the contract and ledger must not change.

## B3. Transfer results (D-072)

1. Give the worker money (finish a contract), add a bank account for Paystack's test bank account and request a payout under the auto-approve limit.
2. `payouts:process` (or wait a minute) sends it. In the Paystack test dashboard the transfer should succeed (test mode may need transfers finalised by the OTP-disabled setting). **Record:** event names received for success, failure and reversal and the payload fields (`reference`, `recipient`, `reason`), and whether `GET $API/admin/payouts` shows PAID, FAILED or REVERSED correctly.
3. Force a failed transfer (Paystack's failing test recipient or amount) and a reversal if the dashboard allows. The failed payout must return the money to the wallet exactly once: `GET $API/wallet` before and after.

## B4. Refund (D-097)

Cancel a funded contract before delivery (`POST $API/contracts/{id}/cancel`, with an `Idempotency-Key`). **Record:** whether the refund ends COMPLETED via webhook or only on the immediate answer, any state that stays "pending", and the refund event names. `GET $API/admin/refunds` and the reconciliation report must agree.

## B5. Bank name lookup (D-061)

`POST $API/bank-accounts/resolve` for Paystack's test bank and account number. **Record:** the format of the returned name (upper case, order of names) and what the legal-name match needs to tolerate.

## B6. Case of references

In the webhook payloads from B2 and B3, note whether the `reference` arrives in the same case we sent; the adapter lowercases and payouts match case-insensitively. Record any mismatch.

## After the script

`GET $API/admin/reconciliation` must be `healthy: true`, `php artisan wallet:verify-ledger` must exit 0, and the failed-webhook count must be 0. Any answer that differs from the decisions D-061, D-062, D-072 and D-097 becomes a logged decision or a bug.

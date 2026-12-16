# Task 3, Part B - Testing `POST /api/v1/payments` (written analysis)

## 3.1 Highest-risk scenarios

What makes this different from CRUD: a 201 is not the product, the ledger entry is. Every scenario below is
chosen because it can either move money twice, move it once without recording it, record it without moving
it, or move an amount the customer did not authorise.

**The amount object**

- `value` as a JSON number versus a string. If the API accepts a float, test the values that break binary
  floats: `0.1`, `0.07`, `1500.75`, `1.005`, and a value with 15 significant digits. Then test `1e3`, `+5`,
  `"1500.75"` as a string, `null`, and `0`. The API must have one documented representation, not "whatever
  parses".
- Precision and rounding. SAR has 2 minor units, JPY has 0, KWD has 3. Test `1500.755` (must be rejected,
  not silently rounded to 1500.76 or 1500.75), `1500.7` (must be accepted as 1500.70), and a JPY payment of
  `1500.5` (must be rejected). Whoever rounds must be named in the contract, because rounding the amount
  and rounding the fee produce a debit that does not equal the sum the customer was shown.
- Zero, negative and negative zero. `0`, `-1`, `-0.01`, `-0`. A negative amount on a payment endpoint is a
  credit instruction if anything downstream is careless with it. All four must be a 400.
- Very large values. One above the per-transaction limit (expect 422), and one above the column or language
  maximum (expect a clean 400, not a 500 or a truncated debit).
- `currency`. Not the source account's currency and no `fxQuoteId` (must fail), an unsupported code such as
  `XYZ`, lowercase `sar`, a two letter code, a currency that exists but the account does not hold, and a
  currency whose minor units differ from the one the fee is calculated in.
- `fxQuoteId`. Required when the currencies differ, and rejected when they are the same and it is sent
  anyway unless the contract says otherwise. Then the interesting ones: an expired quote (quotes must have
  a TTL), a quote issued for 1500 while the body says 1600 (the rate must not be applied to a different
  amount), a quote belonging to another customer, and a quote whose rate has moved beyond the tolerance the
  product promised. The 201 must show the rate and the amount actually used, so the customer can compare.
- The total the customer is debited: amount plus fee, in the right currency, with the fee exposed in the
  response. Assert the arithmetic, not just the presence of the fields.

**Limits**

- Boundary: exactly at the per-transaction limit (accepted), one minor unit above (422). Same for the daily
  limit, using two payments that together land exactly on the limit and a third that exceeds it by 0.01.
- Aggregation: does a payment sent with `X-Channel: MOBILE` count against the same daily total as one sent
  with `X-Channel: BRANCH`? If channels have different limits, test that a lower-limit channel cannot be
  bypassed by setting the channel header to something else.
- Concurrency: two payments of 9,000.00 sent in parallel against a 10,000.00 daily limit. Exactly one must
  succeed. This is the scenario that finds a limit check implemented as a read followed by a write.
- Currency: a daily limit of 20,000 in what? Test a limit expressed in the account currency against a
  payment in another currency, and assert which side of the FX conversion the check uses.
- Reset: the daily window boundary in the bank's timezone, including a payment that lands across midnight.
- Whether a `PENDING` payment consumes the limit or only a `COMPLETED` one. Both are defensible; the
  contract has to say which, and the test asserts it, because the difference lets a customer exceed the
  limit by starting several payments and never finishing them.

**Insufficient funds (402) and the funds check itself**

- Amount greater than available balance but less than ledger balance, with a hold in place. The check must
  use available funds.
- Amount equal to the available balance exactly (accepted), and available balance minus 0.01 (402).
- Fee included in the check: an amount that fits but amount plus fee does not, which must be a 402 rather
  than a debit that pushes the account negative.
- The check and the debit in the same database transaction with a lock on the account row. Two concurrent
  payments each for the full available balance: one succeeds, one gets 402, and the balance never goes
  negative.
- 402 leaves no trace of a payment: no payment record in a state that blocks a later retry, no limit
  consumed, no fee posted.
- 402 and 422 must be distinguishable and must name the reason. A client that shows "insufficient funds"
  for a limit breach sends the customer to the wrong screen.

**Contract, ownership and status**

- `sourceAccountId` must belong to the authenticated customer, and `beneficiaryId` must belong to the same
  customer. A token for customer A with customer B's account id must be refused before any money logic
  runs. This is functional authorisation logic, not a penetration test.
- Missing or invalid `Authorization` returns 401 with no side effect. `Idempotency-Key` and `X-Channel`
  missing or empty: 400 for the key, and a defined default or a 400 for the channel.
- `purposeCode` must come from the allowed list (it feeds regulatory reporting), `note` needs a length and
  character limit, unknown fields should be rejected rather than ignored, and every missing required field
  returns a field level 400.
- The response contract: `paymentId` stable across a replay, `reference` unique and the same value that
  appears in the statement and in the reconciliation extract, `fee` with its own currency, `valueDate` with
  a timezone and a business day rule, and `status` moving from `PENDING` to `COMPLETED` with the terminal
  state persisted.
- `409 Conflict`: the contract has to say what conflicts. Then test each one, and test that a conflict
  creates nothing.
- `503`: the outcome is unknown. The critical assertion is that a 503 never leaves a payment that exists
  with no way to resolve it, and that the client's retry cannot create a second one (see 3.2).

## 3.2 The Idempotency-Key

**What it is for.** A payment request can be delivered more than once without the client knowing: the
client times out but the server processed it, a mobile network retries a POST, a load balancer retries, or
the customer taps the button twice. The `Idempotency-Key` is the client's statement that "this is the same
instruction I already sent". The server stores the key with the result of the first execution and, on a
repeat, returns the stored result instead of executing again. The guarantee being bought is at most one
debit per key, with the same response returned each time.

**What the server needs to do for it to be worth anything.** Scope the key per client and per endpoint, tie
it to a hash of the request body, keep it long enough to cover a realistic retry window (24 hours is the
common choice), and make the insert of the key and the payment happen in one transaction, otherwise two
simultaneous requests can both find "no key" and both execute. It must also return the original response,
including the original `paymentId` and `reference`, not a fresh one.

**How I would test it.**

1. Same key, identical body, sent twice, sequentially. Assert one payment, one debit, one statement line,
   identical response body both times including `paymentId`, and the same status code both times (201 both
   times, or 200 on the replay if the contract says so; the contract has to pick one and I assert the one
   it picks).
2. Same key, identical body, sent twice **concurrently** with two parallel clients. Exactly one payment.
   This is the case a sequential test never catches.
3. Same key, different body (amount 1500 then 1600). Must not execute the second. Either 409 or 422 with a
   message saying the key was already used for a different payload. The assertion is on the money, not on
   the status code: one payment only, at the original amount.
4. Different key, identical body. Two payments. This proves the server is not deduplicating on payload,
   which would be a different and wrong guarantee.
5. Missing key, empty key, key of the wrong shape or length, and a key reused across two different
   endpoints. Each must be defined, and none may execute twice.
6. Key reuse after the retention window expires, if the environment allows a configurable TTL. Document the
   behaviour: after the window, the same key is a new instruction.
7. Key replay from a different customer (same key value, another customer's token). Must not return the
   first customer's payment. This is where an idempotency cache keyed only on the header value leaks one
   customer's payment data to another.

**Retry after a network timeout.** The client does not know whether the request arrived, so it must retry
with the same key, the same body, and a backoff. If the first request reached the server, the retry returns
the original result and nothing moves twice. If it never arrived, the retry is the first execution. The
dangerous client behaviour, and the one I would write a test for, is a client that generates a new key on
every retry: that turns a network blip into a duplicate payment, and the API cannot save it. So there is a
test that asserts the documented client behaviour, and the app has to show "pending, do not retry" with the
reference while it resolves.

**Retry after a 503.** A 503 means the request may or may not have been processed, so the retry must use
the same key and the client must not fall back to a new one. Three outcomes to pin down:

- The payment was created before the failure: the retry returns the stored result, ideally with the
  original `PENDING` status, and the client polls for status rather than resending.
- The payment was not created: the retry executes once, normally.
- The payment is stuck in an unknown state: there must be a way to resolve it, a status lookup by
  idempotency key or by reference. If there is not, it is a reconciliation problem rather than a client
  problem, and I would refuse to sign off an endpoint that answers 503 without giving the client a way to
  ask "did my payment happen".

Also worth pinning: the retry must be safe after a 500 as well, and a retried request must never answer
with a different amount, a different beneficiary or a different `paymentId` than the original.

## 3.3 How I would verify the money actually moved

A 201 proves the API accepted the instruction. It does not prove a debit, a credit, or that the two agree.
I verify at the ledger, in this order:

1. **Source side.** Balance before minus balance after equals `amount + fee` in the account currency. One
   debit entry, not two, not zero, carrying the same `reference` the API returned, the correct value date,
   and the fee as its own entry if the contract says fees are separate.
2. **Destination side.** The beneficiary's account in our own ledger for an internal transfer, or the
   outbound clearing message for an external one. For an external payment I check the message we sent (its
   reference and end-to-end id) and the acknowledgement we got, and confirm the amount, currency and
   beneficiary account match the request. For an internal one I check the credit entry exists with the same
   reference.
3. **The invariant.** Sum of debits equals sum of credits plus fees for the batch under test, with zero
   variance. That one check catches the orphan debit and the double credit at once, and it belongs in a
   nightly job rather than a single test case.
4. **No orphans.** A debit with no matching credit (money sitting in suspense), a credit with no debit, or a
   payment record with neither. Query the ledger for entries without a counterpart, not only the ones I
   created.
5. **The customer-visible record.** The payment appears in account activity and on the statement with the
   same reference, the right amount and the right fee, and the available balance reflects the hold or the
   debit as the contract says. This is the record the customer will quote on the phone.
6. **Status and audit.** The payment record shows the status transition with timestamps, who or what
   authorised it, and the idempotency key it executed under, so a duplicate can be traced to its original.
   If the status is still `PENDING` at the end of the test, that is a finding, not a pass.
7. **The reconciliation report.** For a batch of test payments, the reconciliation output must show zero
   unmatched items. That is the artefact the bank's operations team will use in production, and it is the
   only check that proves the system as a whole agrees with itself.

How I would actually do it in a test environment: an API call for the payment, then a direct read of the
ledger tables in the test database for both accounts, then the statement endpoint, then the reconciliation
report for the run window, then the clearing simulator's outbound queue. The API response is the start of
the verification, never the end of it. Where a database read is not possible, I would ask for a
reconciliation extract endpoint rather than accept "the API said 201".

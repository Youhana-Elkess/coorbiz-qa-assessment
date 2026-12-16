# Task 1 - Test Design and Risk Coverage: Local Fund Transfer

Feature: retail mobile banking app, transfer to an already registered beneficiary.
Requirement source: the BA's one-paragraph story plus AC1 to AC6, as received. No wireframes, no error
catalogue, no fee table, no limit configuration, no non-functional requirements.

Everything below is written against that requirement as it stands. Where the requirement is silent I say
so and state the assumption I would test against, because an untested assumption is where the money bugs
live.

---

## 1.1 Questions I would raise before testing begins

I would ask these in one session with the BA and the PO, and get the answers written into the story. The
order is deliberate: questions 1 to 6 change the test design, the rest change the test data and the exit
criteria.

**Q1. Which currency are the AC4 limits in, and what happens on a cross-currency transfer?**
Why: "20,000" and "10,000" have no currency. If the customer holds a USD account and the beneficiary is
in EGP, a limit applied to the wrong side of the FX conversion is a limit bypass.
If unanswered: both limits apply to the debit amount in the source account's currency, after FX and
including the fee. I would test both sides of the conversion to prove which one the system uses.

**Q2. What exactly is "a daily transfer limit"?**
Why: per customer or per account; calendar day or rolling 24 hours; which timezone the day boundary sits
in; whether the fee counts towards it; whether ATM, card and bill-pay debits share it; whether failed,
reversed or pending transfers consume it. Each answer changes the expected result of my boundary cases.
If unanswered: per customer, calendar day in the bank's local timezone, fee excluded from the limit but
included in the funds check, and only completed transfers count.

**Q3. How is the fee configured, who owns it, and is it inside or outside the limits?**
Why: AC3 says "according to the bank's fee configuration" and nothing else. I need to know if it is flat,
a percentage, per beneficiary bank, capped, or zero for internal transfers, and whether the fee pushes the
total debit over the per-transaction limit.
If unanswered: the fee is a flat amount from a configuration table I can change in the test environment,
it is added on top of the amount, and it does not count towards the limits.

**Q4. Is the customer shown the total debit, including the fee, before they authenticate?**
Why: this is a disclosure requirement in most retail banking regimes, and it is also the only place the
customer can notice a wrong fee before the money leaves. It changes whether "fee shown on the confirmation
screen" is a P1 case or a nice-to-have.
If unanswered: yes, the confirm screen shows amount, fee and total debit before the OTP is requested.

**Q5. What are the OTP rules, and is the OTP bound to the transfer it authorises?**
Why: channel, length, validity window, number of attempts, resend policy, lockout behaviour after repeated
failures. Most important: if the OTP is bound only to the session and not to amount plus beneficiary, a
customer (or anyone who can read the SMS) can authorise a different transfer with a code issued for another.
If unanswered: 6 digits, SMS, 3 minutes, 3 attempts, resend allowed twice, and the code is bound to the
amount, the source account and the beneficiary.

**Q6. Are limits and funds checked before or after the OTP is requested?**
Why: if the OTP comes first, the customer burns a code and a minute of their life on a transfer that was
always going to fail, and the failure is reported after authentication, which reads as "the bank took my
code and then refused". It also changes the expected result of every negative case.
If unanswered: all validations run before the OTP is requested, so a doomed transfer never reaches AC2.

**Q7. What should happen when the SMS in AC5 fails after the money has moved?**
Why: AC5 makes the confirmation SMS part of the success path. If SMS failure rolls the transfer back, a
notification outage stops all payments. If it does not, we need a queue, a retry and an alert, and the
confirmation screen must not tell the customer to try again.
If unanswered: the transfer stays completed, the debit stands, the SMS is queued and retried, and SMS
failure never changes the transfer status.

**Q8. What is the error taxonomy for AC6, and is there an "unknown" outcome?**
Why: AC6 asks for "an error message". One generic message for insufficient funds, limit exceeded, closed
beneficiary, OTP failure and provider timeout is unusable for the customer and undiagnosable for support.
The dangerous case is a client timeout after submit: the money may have moved, so the app must show
"pending, do not retry" rather than "failed", or customers will transfer twice.
If unanswered: distinct, coded messages for each known failure, and a separate pending state with a
reference number for unknown outcomes.

**Q9. How is a duplicate submit prevented?**
Why: double tap on Confirm, a retry after a timeout, an app restart mid-flow, or a background retry at the
network layer can all send the same instruction twice. I need to know if there is an idempotency key, what
it is derived from, and how long it is honoured.
If unanswered: the confirm request carries a client-generated idempotency key reused on retry, and the
server returns the original result for a repeat inside 24 hours.

**Q10. What is the state of a beneficiary that is no longer valid?**
Why: "already registered" does not mean "still valid". A closed account, a blocked beneficiary, a
beneficiary whose bank has changed its routing, or a beneficiary deleted from another device all change
what the customer sees. I need to know whether beneficiary validation happens before the OTP.
If unanswered: the beneficiary is revalidated server-side at submit, and an invalid one blocks the transfer
before the OTP with its own message.

**Q11. Do we check available balance or ledger balance, and are holds included?**
Why: the two differ whenever there is a pending card authorisation or a cheque hold. Checking the ledger
balance lets the customer spend money that is not there; checking available balance without telling them
produces "I have the money, why was it refused" complaints. The screen must show the same number the
check uses.
If unanswered: the check uses available balance, and the screen shows available balance next to the amount.

**Q12. What is the transaction reference number, and what is it for?**
Why: AC5 generates one but does not say what it identifies. If it is not the same identifier that appears
in the statement, the ledger and the reconciliation file, support cannot trace a customer's call and
reconciliation becomes manual. I need the format, the uniqueness guarantee and where it surfaces.
If unanswered: it is the bank's transaction id, unique per transfer, shown on the confirmation screen, the
receipt, the statement and the reconciliation extract.

**Q13. What happens when the debit succeeds and the credit fails, and what is the reversal SLA?**
Why: this is the failure that costs the bank the most trust. I need the suspense account, the automatic
reversal window, who is alerted, and what the customer sees in the meantime.
If unanswered: an automatic reversal within 30 minutes, a pending status in the app with the reference, and
an alert to operations.

**Q14. What are the purpose note rules, and what test environment will we get?**
Why: length, character set (Arabic and English, right-to-left, emoji), whether some corridors require a
purpose code, and whether the note reaches the statement or a regulatory report. On the environment side:
can we set per-customer limits, change the fee table, get a beneficiary in another bank, and get an SMS
provider test number. Without those, half of my cases become "tested by inspection".
If unanswered: 140 characters, Arabic and English allowed, no emoji, note appears on the statement, and we
get a configurable test environment before the first test cycle.

**Q15. Is there a cut-off time and a value date?**
Why: "on success the source account is debited" says nothing about when the beneficiary is credited. If
there is a cut-off, a transfer at 16:59 and one at 17:01 have different customer expectations, and the
confirmation screen has to say which.
If unanswered: no cut-off for internal transfers, next working day for external, and the confirmation
screen states the expected credit date.

---

## 1.2 Risk assessment

I rank by expected money at risk times how hard it is for anyone to notice. A wrong error message is
annoying; a wrong balance is a regulatory event.

| # | Risk area | What could go wrong | Customer impact | Bank impact | Impact on us as delivery partner | Cases |
|---|-----------|---------------------|-----------------|-------------|----------------------------------|-------|
| R1 | Exactly-once execution | A retry, double tap or reconnect sends the instruction twice, or the debit is applied twice | Money taken twice, days to recover, complaint and possibly a regulator complaint | Direct loss, refund cost, reconciliation break | Highest. The defect is invisible in a happy-path demo and looks like our engineering | TC-08, TC-10 |
| R2 | Limits | Daily or per-transaction limit not enforced, enforced on the wrong currency, or evaluated before a concurrent transfer so two requests both pass | Customer moves more than allowed, fraud exposure | Policy breach, AML/limit breach, audit finding | Reputational with the compliance stakeholder, not just the PO | TC-03, TC-04 |
| R3 | Debit without credit | Source debited, credit to the beneficiary fails, no automatic reversal | Money disappears with no explanation | Suspense account grows, manual reconciliation, compensation | Very visible in production, hard to defend in a post incident review | TC-10 (partial, the reversal SLA itself is a question in 1.1 Q13) |
| R4 | OTP | OTP not bound to the payload, reusable, bypassable, or not invalidated after use | Unauthorised transfer from the customer's account | Fraud loss, dispute, regulatory reporting | Security finding attributed to the delivery team | TC-06, TC-07 |
| R5 | Balance and amount arithmetic | Available balance checked as ledger balance, negative or zero amounts accepted, rounding on 2dp or on FX, amount held as float | Overdraft the customer did not ask for, or a refused transfer when the money is there | Ledger imbalance, interest and fee errors | Shows as "QA missed the money maths" | TC-05, TC-11 |
| R6 | Fees | Fee calculated wrong, not disclosed before OTP, charged on a failed transfer, or pushing the total over a limit | Customer charged an amount they did not see | Fee income wrong, refunds, disclosure breach | P1 in review because it is a revenue and compliance line at once | TC-02 |
| R7 | Beneficiary integrity | Stale beneficiary accepted, account closed, funds sent to a wrong or blocked account | Money sent to the wrong person, recovery is slow or impossible | Loss and complaint, possible fraud report | Root cause often "the app did not revalidate", which is our side | TC-09 |
| R8 | Notification | SMS not sent or sent twice, or sent with the wrong amount after a reversal | Customer believes the transfer failed and repeats it, or panics about a wrong amount | Duplicate transfers, call centre load | Looks like a product defect even when the payment is fine | TC-12 |
| R9 | Concurrency | Two transfers started in parallel each read the same balance or limit and both pass | Customer ends up overdrawn or over limit | Limit breach, loss | Only found if someone deliberately tests it, so it reads as a gap in our design | TC-04, TC-08 |
| R10 | Traceability | Reference number not unique, not in the statement, not in the reconciliation extract, missing audit record | Support cannot answer "where is my money" | Audit finding, regulatory reporting risk | Blocks the client's audit sign-off, which lands on us | TC-01, TC-10 |

**Where I would spend the first hour of testing.** R1, R2, R3 and R4, in that order, because each one
moves money or lets money move without the customer's intent, and each one is cheap to test early: a
replayed confirm request, a boundary amount, a forced provider failure, and an OTP used for a different
amount. They also fail loudly and early, which is what you want before the happy path is polished.

**What I am explicitly not treating as high risk.** Visual layout of the confirmation screen, the wording
of the success message, and the animation between steps. They matter for the release but they cannot cost
anyone money, so they sit behind the ten areas above in the same sprint.

---

## 1.3 Test cases (12)

Template: ID, title, priority, covers, preconditions, steps, expected result. Twelve is the cap, so I
chose cases that each cover a distinct failure mode rather than several variations of the happy path.
"Assumption" notes flag where an answer to 1.1 would change the expected result.

### TC-01 Successful transfer to a registered beneficiary, fee applied, all AC5 evidence produced
- **Covers:** AC1, AC2, AC3, AC5. **Priority:** P1
- **Preconditions:** Customer with a funded source account. Registered beneficiary in the same bank. Fee
  configuration set to a known flat fee. SMS test number attached to the customer.
- **Steps:** 1. Select source account, select beneficiary, enter amount 1,000.00, enter a purpose note.
  2. Continue to confirmation. 3. Check the amounts on the confirmation screen. 4. Request and enter the
  OTP. 5. Confirm.
- **Expected:** Confirmation screen shows amount, fee and total debit before the OTP. Source account
  debited by amount plus fee. Fee posted as its own line. A unique reference number is displayed and is
  the same one in the statement and in the ledger extract. Confirmation screen shows the transfer details.
  One SMS arrives with amount, beneficiary and reference. No duplicate debit and no second SMS.
- **Verified in:** app, statement, ledger query, SMS inbox on the test handset.

### TC-02 Fee disclosed and calculated correctly before authentication
- **Covers:** AC3. **Priority:** P1
- **Preconditions:** Fee table has two rules (internal beneficiary, external beneficiary) and a minimum and
  maximum cap. Customer has both beneficiary types registered.
- **Steps:** 1. Enter an amount below the fee minimum. 2. Note the fee on the confirmation screen. 3. Repeat
  with an amount that hits the cap. 4. Repeat with the external beneficiary. 5. Abandon at the OTP step.
- **Expected:** Fee matches the configuration in all three runs, is shown before the OTP is requested, and
  the total debit equals amount plus fee. Abandoning before the OTP debits nothing and produces no fee.
  **Assumption:** fee is outside the limits (Q3); if it is inside, TC-03 and TC-04 amounts change.

### TC-03 Per-transaction limit boundary
- **Covers:** AC4. **Priority:** P1
- **Preconditions:** Per-transaction limit 10,000. Daily limit not yet consumed. Source account funded well
  above the limit.
- **Steps:** 1. Transfer 10,000.00. 2. Transfer 10,000.01. 3. Transfer 9,999.99.
- **Expected:** Step 1 succeeds. Step 2 is rejected before the OTP with a limit message that names the
  per-transaction limit, and no debit, no fee, no SMS. Step 3 succeeds. **Assumption:** the boundary is
  inclusive (10,000.00 is allowed) and the limit check runs before the OTP (Q6).

### TC-04 Daily limit accumulation and reset
- **Covers:** AC4. **Priority:** P1
- **Preconditions:** Daily limit 20,000. Per-transaction limit 10,000. Fresh day, no transfers yet.
- **Steps:** 1. Transfer 10,000.00. 2. Transfer 10,000.00. 3. Transfer 0.01. 4. Note the message. 5. Repeat
  step 3 after the day boundary in the bank's timezone.
- **Expected:** Steps 1 and 2 succeed. Step 3 is rejected before the OTP with the remaining limit stated.
  Step 5 succeeds once the day has rolled over. **Assumption:** the day boundary is calendar day in bank
  local time (Q2). If it is rolling 24 hours, step 5 moves to 24 hours after step 1.

### TC-05 Insufficient funds, including the case where available balance is below ledger balance
- **Covers:** AC6. **Priority:** P1
- **Preconditions:** Source account with a ledger balance of 5,000.00 and a 1,500.00 hold, so available
  balance is 3,500.00. Beneficiary registered.
- **Steps:** 1. Transfer 3,600.00. 2. Check the message and the balances. 3. Transfer 3,400.00.
- **Expected:** Step 1 is rejected with an insufficient funds message and the available balance shown. No
  debit, no fee, no OTP requested. Step 3 succeeds. **Assumption:** the check uses available balance and
  the screen shows the same number (Q11).

### TC-06 OTP negative paths
- **Covers:** AC2, AC6. **Priority:** P1
- **Preconditions:** Transfer prepared to the confirmation step.
- **Steps:** 1. Enter a wrong OTP three times. 2. Note the message and whether a transfer happened. 3. Start
  again and let the OTP expire, then enter the correct code. 4. Start again, request a resend twice, then
  enter the latest code.
- **Expected:** Three wrong attempts lock the flow with a clear message and no debit. An expired code is
  rejected with "expired", not "invalid", and the transfer is not executed. The resent code works and only
  the most recent code is valid. In every case no debit, no fee, no SMS confirmation.

### TC-07 OTP is bound to the amount and the beneficiary
- **Covers:** AC2. **Priority:** P1
- **Preconditions:** Transfer of 500.00 prepared, OTP requested and received.
- **Steps:** 1. Do not submit. 2. Change the amount to 5,000.00 (or change the beneficiary) and resubmit
  with the code already received. 3. Then resubmit the original 500.00 with the same code.
- **Expected:** The changed transfer is rejected and a new OTP is required. The original transfer either
  succeeds once with the original code or requires a new code; it must never execute the changed amount.
  **Assumption:** the code is bound to amount, source account and beneficiary (Q5).

### TC-08 Duplicate submit produces exactly one transfer
- **Covers:** AC5. **Priority:** P1
- **Preconditions:** Transfer at the confirmation step with a valid OTP entered.
- **Steps:** 1. Tap Confirm twice quickly. 2. Capture the confirm request in a proxy and replay it
  identically. 3. Replay it with the same idempotency key after 60 seconds. 4. Check the account, the
  statement and the SMS inbox.
- **Expected:** Exactly one debit, one reference number, one statement line, one SMS. The replay returns the
  original result rather than creating a second transfer. **Assumption:** a client idempotency key exists
  and is honoured for at least the session (Q9).

### TC-09 Invalid or stale beneficiary is blocked before authentication
- **Covers:** AC1, AC6. **Priority:** P2
- **Preconditions:** Beneficiary registered earlier, then closed or blocked in the core banking test data.
- **Steps:** 1. Select the beneficiary. 2. Enter an amount and continue. 3. Check whether the OTP is
  requested. 4. Check balances.
- **Expected:** The transfer is blocked with a beneficiary specific message, before the OTP, with no debit.
  The customer is offered the beneficiary management screen to fix or remove it. **Assumption:** server
  side revalidation at submit (Q10).

### TC-10 Client timeout after submit shows pending, not failed, and reconciles
- **Covers:** AC5, AC6. **Priority:** P1
- **Preconditions:** Proxy in front of the app that can drop the response after the request is forwarded.
- **Steps:** 1. Submit a valid transfer. 2. Drop the response so the app times out. 3. Observe the app.
  4. Check the account, the statement and the ledger. 5. Let the reversal window pass if the credit failed.
- **Expected:** The app shows a pending or unknown outcome with the reference number and tells the customer
  not to retry. The transfer is either completed once or reversed once, never both and never neither. The
  statement and the ledger agree. No duplicate on retry from the pending screen.

### TC-11 Amount edge values
- **Covers:** AC1, AC4, AC6. **Priority:** P1
- **Preconditions:** Funded account, registered beneficiary, limits set as in TC-03.
- **Steps:** 1. Submit 0. 2. Submit a negative amount. 3. Submit 100.005. 4. Submit 1e3. 5. Submit a
  non-numeric string. 6. Submit an amount with a thousands separator and a trailing space. 7. Submit a very
  large amount (for example 999999999999).
- **Expected:** Every case is rejected at the field with a clear message and no debit: zero and negative are
  not transfer amounts, more than two decimals is rejected rather than silently rounded, exponent and
  non-numeric input are rejected, and the large amount is rejected by the limit check. Nothing reaches the
  OTP step. This is the case I would run first on any build, because it is the cheapest way to find a
  server that trusts the client.

### TC-12 SMS failure after a successful transfer does not change the transfer
- **Covers:** AC5. **Priority:** P2
- **Preconditions:** SMS provider test configuration that returns a failure for the customer's number.
- **Steps:** 1. Complete a valid transfer. 2. Observe the app, the balances and the provider log. 3. Restore
  the provider and wait for the retry window.
- **Expected:** The transfer completes, the debit stands, the confirmation screen still shows success with
  the reference, the SMS is queued and retried, and an alert is raised for the failed notification. No
  reversal and no duplicate transfer. **Assumption:** SMS is not transactional (Q7).

---

## 1.4 Coverage decisions

### What I deliberately did not cover, and why

- **Cross-currency transfer and FX.** Not in the requirement. It is a different feature with its own quote,
  rate and rounding risks, and testing it here would double the case count without covering the stated
  story. If the product intends to allow it, it needs its own story and its own risk assessment.
- **Beneficiary registration, editing and deletion.** Separate story, separate ACs. I test only the effect
  of a stale or invalid beneficiary on the transfer (TC-09).
- **Visual design, copy, localisation and right-to-left layout.** Real work, but it cannot move money, and
  the design system owns it. I would run it as a separate UI review with the designer, not inside this
  suite.
- **Accessibility.** Same reasoning, with one exception: the OTP screen and the confirmation screen get a
  focused accessibility pass because a customer who cannot read the amount before authorising is a
  disclosure problem, not a polish problem.
- **Performance, load and soak.** A transfer endpoint under load is a real risk (concurrency on the same
  balance, limit check under contention), but it needs a dedicated environment and a different skill set.
  I would raise it as a separate workstream with one specific case: 200 concurrent transfers from the same
  account must not produce a negative balance.
- **Security and penetration testing.** Owned by a separate team and out of scope for this assessment. The
  OTP cases above are functional, not security, tests.
- **Regulatory reporting, sanctions screening and statement rendering.** Downstream systems with their own
  owners. I would verify only that the reference number and the purpose note reach them.
- **Reversal, cancellation and dispute flows.** Not in the requirement, but I would not sign off a release
  without at least the reversal path, so I flagged it as a question (Q13) rather than a test case here.
- **Non-functional states I could not cover with 12 cases:** offline mode, low battery, app killed mid
  flow, OS level notification handling, and 2G latency. TC-10 covers the important half of that (unknown
  outcome) at the API level.

### Which cases belong in automated regression, and which stay manual

Automated, on every build, at API level where possible and through the UI only where the UI is the thing
under test:

- TC-03, TC-04, TC-05, TC-11: pure business rules with exact expected values. Cheap to automate, fast, and
  they are exactly the rules that regress silently when someone touches the fee or limit code.
- TC-08 and TC-07: replay and payload binding. These need a scripted client that can send the same request
  twice, which a UI test cannot do reliably. API level only.
- TC-01 as a smoke test, asserting the reference format, the ledger effect and the fee line rather than
  pixels.
- TC-06 partially: the lockout and expiry rules can be driven through the API with a test OTP provider.

Manual, every release, with a documented charter:

- TC-02: I want a human to look at the confirm screen and judge whether the fee and total are readable and
  in the right place, because that is a disclosure, not just a number.
- TC-09 and TC-12: they depend on test data and third-party provider state that changes, and the useful
  signal is what a person sees when it goes wrong.
- TC-10: the timeout and pending experience is judgement heavy and needs a proxy, a real device and someone
  watching the app. Worth automating later; not worth automating first.

Rule I apply: automate the assertion, not the journey. Anything with an exact expected value and no human
judgement goes to the suite. Anything where the expected result is "does this read correctly to a customer"
stays manual and gets a charter instead of a script.

### How I would know the feature is safe to release

Not "all tests passed". These are the exit criteria I would put in writing and hold the release to:

1. Every P1 case in this set is green on the release candidate, and the run is against the same build that
   will be deployed, not a build from three days earlier.
2. Zero open critical or high defects in the transfer, fee, limit or OTP paths. Anything open below that has
   a written acceptance from the PO with the customer impact stated.
3. A reconciliation of a batch of at least 50 test transfers across the case set: sum of debits equals sum
   of credits plus fees, with zero variance, run against the ledger rather than the app.
4. The fee table and the limit configuration in the release environment match the values the bank signed
   off, checked field by field with the PO, because configuration is the most common cause of a "QA passed,
   production is wrong" release.
5. Duplicate protection proven by a replay test in the release environment (TC-08), not just in a unit test.
6. SMS delivery proven with a real handset on the bank's provider, and the provider failure path exercised
   once.
7. Monitoring and alerting live before go live: failed transfers, reversal queue depth, SMS failure rate,
   and a dashboard the support team has seen.
8. A kill switch or feature flag that can disable the transfer journey without a deployment, tested once.
9. The known issues list signed by the PO, and the reversal and dispute procedure written down and given to
   the call centre, because the first production incident will arrive as a phone call, not a ticket.

If items 1 to 5 are not all true, my recommendation is not to release, regardless of how the rest of the
suite looks.

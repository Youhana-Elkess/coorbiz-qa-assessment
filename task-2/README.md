# Task 2 - Exploratory Testing and Bug Reporting: ParaBank

Site tested: https://parabank.parasoft.com/parabank/index.htm (the primary site in the pack; the backup
site was not needed).
Session date: 15 December 2026. One fresh customer registered for the session (`yrefat_qa_dec15`), two
accounts, all activity inside that customer's own data.
Scope: functional testing only. No security, penetration or load testing was performed, and no request was
sent outside the application's own UI endpoints.

## 2.1 Defects reported

| ID | Title | Severity | Priority | Report |
|---|---|---|---|---|
| PB-001 | Transfer Funds completes a transfer larger than the available balance and drives the source account negative | Critical | P1 | [bug-1-transfer-beyond-available-balance.md](bug-1-transfer-beyond-available-balance.md) |
| PB-002 | Update Contact Info accepts a non-numeric ZIP code and a non-numeric phone number, reports success and saves both | Major | P2 | [bug-2-profile-accepts-invalid-contact-data.md](bug-2-profile-accepts-invalid-contact-data.md) |

Two defects, two different root causes: a missing funds control in the money movement path, and missing
field validation in the customer data path. Neither is a symptom of the other and neither fix would close
the other. All screenshots and raw API responses are in `evidence/`.

## 2.2 Approach

**What I looked at first, and why.** Money outranks data, and data outranks display. I registered a
customer and went straight to the two places in this app where money leaves an account: Transfer Funds and
Bill Pay. Before touching either form I read the account balances on Accounts Overview, because every
money bug needs a before and after figure to be provable, and I wanted the starting numbers written down
before I changed anything.

**What I did, area by area.**

- *Accounts Overview.* Read it first and after every action. It is the app's own statement of what it
  believes, so it is the cheapest oracle available and it is what a customer would quote in a complaint.
- *Open New Account.* Used it to create the second account I needed for a transfer, which also gave me one
  free observation: the flow enforces the $100 minimum deposit. That told me balance rules exist elsewhere
  in the product, which is why I treated the missing check in Transfer Funds as a defect and not a design
  choice.
- *Transfer Funds.* Tried the amount field as an attacker would: above the available balance, negative,
  zero, non-numeric, more than two decimals. Then the same values through the endpoint the page calls, to
  separate what the UI enforces from what the server enforces. That split is where PB-001 came from: the
  UI enforces nothing, and the server accepts the amount and posts the debit.
- *Bill Pay.* Same money question, different entry point, to find out whether the missing check was a
  transfer screen problem or a shared funds control problem. It is shared, so I reported one defect with
  two entry points instead of two defects.
- *Update Contact Info.* Second priority because the phone number is the bank's alert channel. I looked for
  the difference between what the form validates and what the server accepts, which is what PB-002 is. The
  form already blocks an empty First Name, so the missing phone and ZIP checks are an inconsistency inside
  the same form rather than a policy.
- *Find Transactions and Request Loan.* Started, not finished. See the next section.

**How I judged what to report.** A finding had to be reproducible from my own written steps by someone who
has never opened the app, have a before and after I could show, and have an expectation I could point at
something for: the app's own behaviour elsewhere, the requirement, or a banking rule. Cosmetic issues were
noted and dropped. I also dropped anything I could not reproduce twice.

**If I had two more hours on this application, in this order.**

1. *Find Transactions.* The date range and amount filters are the classic weak spot in this kind of app:
   invalid dates, reversed ranges, and filters that silently return everything or nothing. It is also the
   only screen where a customer verifies what the bank says happened, so a wrong result there is a trust
   problem, not a search problem.
2. *Request Loan.* A decision engine with a down payment and an approved or denied outcome is where a
   boundary bug is most expensive, and it is the one place in this app that makes a credit decision.
3. *Concurrency on the money paths.* Two tabs, both with a transfer prepared, submitted within the same
   second. The missing funds check makes me expect the balance to go negative twice over, but the more
   interesting question is whether the ledger stays internally consistent.
4. *Open New Account boundaries.* Exactly $100, $99.99, and opening an account when the funding account
   cannot cover the minimum.
5. *Session and state.* What a logged out session does to a half completed transfer, and whether the
   "Forgot login info" path leaks whether an account exists (functional, not security testing).

## Additional observations from the session, not raised as one of the two defects

These are real and reproducible, but the pack asks for two defects with distinct root causes, so I kept
them out of the reports above rather than pad the count. I would log them as separate tickets on the same
day.

- **The amount field accepts a negative amount and moves money the other way.** Transferring `-100.00`
  from the savings account to the checking account returns HTTP 200 with
  `Successfully transferred $-100.00 from account #14676 to account #14565`, and the balances move in the
  opposite direction to the one the customer selected. Raw response:
  `evidence/exploration-01-negative-amount-accepted.txt`. This is the same code path as PB-001 but a
  different rule: PB-001 is a missing funds check, this is a missing sign check on the amount. One ticket
  each, same handler.
- **A zero amount is accepted** with `Successfully transferred $0 from account #14676 to account #14565`,
  which produces a statement line and a reference number for no money.
- **A non-numeric amount is rejected by the server with an implementation message.** `amount=abc` returns
  HTTP 400 `{"title":"Bad Request","status":400,"detail":"Failed to convert 'amount' with value: 'abc'"}`.
  The rejection is correct, the message is a framework message rather than something a customer or a
  support agent can act on, and the UI has no path to display it.
- **Update Contact Info accepts empty ZIP and empty phone** as well as the malformed values in PB-002.

## Notes on the environment

- The public demo is shared and its data changes. Account numbers and balances in my reports are from my
  own run on 15 December 2026; the steps are written so they work from a fresh registration.
- Two API calls made with a plain HTTP client were answered by a Cloudflare challenge page instead of the
  application, so the evidence for both defects comes from the browser and from calls made with the same
  session cookie. The reproduction steps in both reports are UI only and do not depend on that.

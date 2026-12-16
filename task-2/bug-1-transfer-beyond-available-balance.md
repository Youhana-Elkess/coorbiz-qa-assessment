# Bug 1: Transfer Funds completes a transfer larger than the available balance and drives the source account negative

| Field | Value |
|---|---|
| ID | PB-001 |
| Area | Transfer Funds (money movement) |
| Severity | **Critical** |
| Priority | **P1** |
| Type | Functional |
| Status | Open |
| Reproduced | 15 December 2026, twice (UI and direct API call) |

## Environment

- Application: ParaBank public demo, https://parabank.parasoft.com/parabank/index.htm
- Customer used for the run: `yrefat_qa_dec15` (password `Passw0rd!23`), registered on 15 Dec 2026 for this exercise
- Browser: Chrome
- OS: Windows 11
- Session state: single logged in customer, no other tabs open

## Preconditions

1. A registered customer who is logged in.
2. Two accounts on that customer: a CHECKING account (14565) and a SAVINGS account (14676) opened through
   Open New Account with the $100 minimum deposit.
3. The SAVINGS account shows Balance $800.00 and Available Amount $800.00 on Accounts Overview.
4. No pending transfers, no holds on either account.

## Steps to reproduce

1. Log in as the customer and open **Accounts Overview**.
2. Note the SAVINGS account number and its **Available Amount** ($800.00 in my run). Evidence:
   `evidence/bug1-01-accounts-before-transfer.png`.
3. Open **Transfer Funds**.
4. Enter Amount `1000.00`.
5. Select the SAVINGS account (14676) in **From account #** and the CHECKING account (14565) in
   **to account #**.
6. Click **Transfer**.
7. Read the confirmation, then open **Accounts Overview** again.

## Actual result

Step 6 shows the success screen:

> Transfer Complete!
> $1000.00 has been transferred from account #14676 to account #14565.

Evidence: `evidence/bug1-02-transfer-confirmation.png`.

Step 7 shows the SAVINGS account at **Balance -$200.00** with **Available Amount $0.00**, and the total
across both accounts unchanged at $515.50. Evidence: `evidence/bug1-03-accounts-after-transfer.png`.

The same request sent directly to the endpoint the page itself calls
(`POST /parabank/services_proxy/bank/transfer?fromAccountId=14676&toAccountId=14565&amount=1000.00`)
returns HTTP 200 with the body `Successfully transferred $1000.00 from account #14676 to account #14565`.
Evidence: `evidence/bug1-04-transfer-api-response.txt`.

## Expected result

The transfer is refused with an insufficient funds message that states the available balance. The source
account balance is unchanged, no fee is applied, no confirmation SMS is produced, and the customer is
returned to the transfer form with the amount still editable. The account must never hold a negative
balance as a result of a customer-initiated transfer, and the Available Amount column must never read
$0.00 while the Balance column reads a negative number for the same account.

## Where my expectation comes from

1. **The application's own model.** Accounts Overview shows `Balance` and `Available Amount` as two
   separate columns, and the transfer form is reached from the same screen. A separate available figure has
   no purpose unless debit operations respect it. The app also shows Available Amount as $0.00 for the
   overdrawn account, so it knows the difference and only fails to act on it.
2. **The requirement in this pack.** Task 1 AC6 requires a failure path when "the transfer cannot be
   completed". Insufficient funds is the canonical case for a retail transfer.
3. **Peer behaviour inside the same application.** Open New Account refuses to fund a new account below the
   $100 minimum, so balance rules are enforced elsewhere in the product. This is an inconsistent
   implementation, not a deliberate design.
4. **Banking rule.** An overdraft is a credit product with an agreement and a limit. A transfer form that
   lets a customer create one by typing a bigger number is creating an unagreed overdraft, and the bank's
   ledger accepts it.

## Severity and priority justification

**Severity: Critical.** The application creates a balance that should not exist. The customer's account
goes negative, the total money in the bank does not change but the ledger now records a debt the customer
never agreed to, and the same action can be repeated without limit (my run reached -$6,100.00 on the same
account across a handful of actions). This is a funds control failure: it corrupts the account balance, it
feeds the statement, and any downstream interest, fee or credit decision uses the corrupted figure.

**Priority: P1.** Fix before any other work on this module. It is reachable from the primary navigation in
three clicks by any logged in customer, it needs no special data, and in a live retail bank the impact is
financial loss plus an audit finding on funds control. There is no acceptable workaround a support team
could apply while it is open.

## Scope note: the same root cause reproduces in Bill Pay

The funds check is missing for bill payments as well. Paying a $5,000.00 bill from an account with a
negative balance and $0.00 available returns "Bill Payment Complete ... was successful", and the same
account reached -$6,100.00 in the run. Evidence: `evidence/bug1-05-accounts-api-after-tests.json`
(SAVINGS at -6100.00 after the transfer above plus a $5,000.00 bill payment from the same account).

I am reporting this as one defect with two entry points, not two defects, because one fix in the shared
funds check closes both. The reason it matters for the fix is that a patch applied only to the transfer
screen will leave the same hole open in Bill Pay.

## Suggested fix direction

Enforce the available balance check server side, inside the same transaction that posts the debit, not in
the page's JavaScript. The page validates nothing today: the amount goes straight into the POST. The check
needs to be `available_balance >= amount + fee` under a row lock, so two concurrent requests cannot both
pass it, and it needs to return a distinct error the UI can render as an insufficient funds message.

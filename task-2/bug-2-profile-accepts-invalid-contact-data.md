# Bug 2: Update Contact Info accepts a non-numeric ZIP code and a non-numeric phone number, reports success and saves both

| Field | Value |
|---|---|
| ID | PB-002 |
| Area | Update Contact Info (customer profile data) |
| Severity | **Major** |
| Priority | **P2** |
| Type | Functional (data validation) |
| Status | Open |
| Reproduced | 15 December 2026, twice (UI and direct API call) |

## Environment

- Application: ParaBank public demo, https://parabank.parasoft.com/parabank/index.htm
- Customer used for the run: `yrefat_qa_dec15` (password `Passw0rd!23`), registered on 15 Dec 2026
- Browser: Chrome
- OS: Windows 11
- Customer record id: 13433

## Preconditions

1. Logged in as the customer.
2. The profile currently holds a valid phone number (`01012345678`) and ZIP (`41511`).

## Steps to reproduce

1. Open **Update Contact Info**.
2. In **First Name** enter `Youssef`.
3. In **Zip Code** enter `ABCDE`.
4. In **Phone #** enter `abc`.
5. Click **Update Profile**.
6. Read the confirmation, then reload **Update Contact Info** and look at the values in the form.
7. Open `https://parabank.parasoft.com/parabank/services_proxy/bank/customers/13433` in the same session to
   read the stored record.

## Actual result

Step 5 shows:

> Profile Updated
> Your updated address and phone number have been added to the system.

Evidence: `evidence/bug2-03-profile-updated.png`.

Step 6 reloads the form with `Zip Code: ABCDE` and `Phone #: abc` still in the fields, so the values were
persisted, not just echoed. Step 7 returns:

```
{"id":13433,"firstName":"Youssef","lastName":"Tester","address":{"street":"12 Nile Street",
"city":"Cairo","state":"Cairo","zipCode":"ABCDE"},"phoneNumber":"abc","ssn":"123-45-6789"}
```

Evidence: `evidence/bug2-04-profile-api-after-update.json` and the raw response in
`evidence/bug2-05-profile-update-api-response.txt`.

The same endpoint also accepts an empty ZIP code and an empty phone number and stores both as empty
strings, so the customer can remove their only contact number by clearing the field. Evidence:
`evidence/bug2-06-empty-zip-and-phone-accepted.txt`.

## Expected result

The form rejects the update with a field level error on each invalid field, in the same place and style the
form already uses for a missing First Name, and nothing is saved. A saved phone number must be a dialable
number in a known format, and a saved ZIP must match the postal code format for the customer's country. A
customer should not be able to remove their only contact number by typing letters into it.

## Where my expectation comes from

1. **The same form already validates one field.** Submitting with an empty First Name is blocked with the
   inline message "First name is required." Evidence: `evidence/bug2-02-first-name-required.png`. So
   field level validation is an existing behaviour of this form and this endpoint, which makes the missing
   checks on ZIP and phone an inconsistency rather than a design choice.
2. **The phone number is a functional channel in this application.** It is the number the bank uses for
   the customer's security and transaction alerts. A stored value of `abc` cannot receive anything, so the
   record is unusable for its purpose while the system reports it as updated.
3. **Postal code format.** A ZIP code is a numeric code in the customer's country format. `ABCDE` cannot be
   used for address verification or statement mail, and if the address fails verification later the bank
   has no valid fallback contact.
4. **The success message is a false statement.** "Your updated address and phone number have been added to
   the system" is shown for data the system should not accept. The customer is told their contact details
   are current when they are not.

## Severity and priority justification

**Severity: Major.** No money moves directly, so it is not Critical. But the customer's contact record is
the bank's only route to them for fraud alerts, OTP delivery and statements. A record that silently holds
an unusable phone number removes a fraud control without anyone noticing, and it is the kind of data
quality gap that surfaces in a KYC review or after a dispute, months later.

**Priority: P2.** It should be fixed in the same release as the validation work on this form, but it does
not block other testing or the release of the transfer journey the way Bug 1 does. I would raise it to P1
if the phone number stored here is the same field used to deliver OTPs in the target system, because then
the customer can lock themselves out of their own security channel.

## Suggested fix direction

Server side validation on the update endpoint with explicit rules per field (required, length, character
set, phone in E.164 or the local national format, ZIP per country), returning per-field errors the form can
render. Client side validation is worth having for the user experience but it is not the fix, because the
endpoint is callable directly, as shown above.

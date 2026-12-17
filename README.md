# Coorbiz QA Technical Assessment

Quality Engineering assessment, Senior level. Tasks 1, 2, 3 and 4 are included, plus Task 5 as the optional
bonus. Task 4 is a design document, written from the written description in the pack.

- Author: Youhana Refat
- Submitted: 17 December 2026
- Level: Senior (Tasks 1, 2, 3 and 4 required, Task 5 optional bonus)

## Repository layout

```
.
├── README.md                     this file
├── ai-usage.md                   AI tools used, prompts, what was kept and rejected and why
├── task-1/                       test design and risk coverage, Local Fund Transfer
│   └── README.md                 1.1 questions, 1.2 risk assessment, 1.3 the 12 cases, 1.4 coverage decisions
├── task-2/                       exploratory testing on ParaBank
│   ├── README.md                 2.1 the two defects, 2.2 approach, plus observations I did not report
│   ├── bug-1-transfer-beyond-available-balance.md
│   ├── bug-2-profile-accepts-invalid-contact-data.md
│   └── evidence/                 screenshots and raw API responses for both defects
├── task-3/                       API testing
│   ├── README.md                 the short note on what the assertions verify and why
│   ├── part-b.md                 3.1, 3.2, 3.3, written analysis of the payments endpoint
│   ├── collection/fx-rates.postman_collection.json
│   ├── environment/fx-rates-demo.postman_environment.json
│   ├── data/base-currencies.json
│   └── run-logs/                 CLI output and a trimmed JSON summary of the last run
├── task-4/                       automation design for the Bank Operations Console (design only, no code)
│   └── README.md                 structure, locators, dynamic DOM, test data, scalability, tooling
└── task-5/                       quality strategy and release judgement
    └── README.md                 the memo
```

## How to run the Task 3 collection

```
cd task-3
newman run collection/fx-rates.postman_collection.json -e environment/fx-rates-demo.postman_environment.json -d data/base-currencies.json
```

Last run: 5 iterations, 25 requests, 140 assertions, 0 failed. Newman 6.2.3, 15 December 2026.
It can also be imported into Postman and run with the Collection Runner, choosing the environment and the
data file in the runner UI.

## Time spent

Recorded as I worked, including reading the pack.

| Task | Pack suggests | Time | Notes |
|---|---|---|---|
| Task 1 - Test design and risk coverage | 40 min | 45 min | Most of it on the question list and on cutting it down to 12 cases |
| Task 2 - Exploratory testing and bug reporting | 25 min | 25 min | Registered a customer, opened a second account, then wrote both reports |
| Task 3 - API testing | 30 min | 30 min | Collection, data file, one run, and the Part B write-up |
| Task 4 - Automation design | 35 min | 40 min | Written from the written description in the pack |
| Task 5 - Quality strategy and release judgement | 30 min | 32 min | Cut down from a longer draft to fit one and a half pages |
| Packaging: repository, evidence, README, ai-usage | 20-30 min | 26 min | |
| **Total** | **2 h 40 min plus packaging** | **3 h 18 min** | |

The pack's per-task times add to 2 h 40 before packaging, which is why this total sits above the 2 to 2.5 hour
Senior band. I took the per-task numbers as the guide and Task 5 as the bonus it is at Senior level.

## Assumptions I made, and why

These are the assumptions that shaped the work across tasks. Task-specific ones are stated in the task where
they apply, and Task 1 section 1.1 lists the ones I would want answered before testing starts.

1. **The Task 1 requirement is deliberately incomplete and the gaps are part of the assessment.** I answered
   it as a tester would in the first week, not as if the answers were known: every gap becomes a question
   with a stated fallback assumption, so the design can be tested either way once the BA answers.
2. **Money first, then data, then display.** Where I had to choose what to test, I ranked by money at risk and
   by how hard the failure is to detect, not by how easy the check is to write. That ordering is visible in
   the 12 cases, in the two reported defects, and in the Task 5 recommendation.
3. **The two ParaBank defects must have different root causes.** I could have reported three or four findings
   from the same session; I kept the two that represent different failure classes (a missing funds control and
   missing field validation) and recorded the rest as observations. Two symptoms of one root cause would not
   have been two defects.
4. **Evidence has to survive someone else's attempt to reproduce it.** Both bug reports are written so a
   reader who has never opened the application can follow the steps, and each step is backed by a screenshot
   or a raw response in `task-2/evidence/`.
5. **The FX rate provider in Task 3 is treated as a third party whose behaviour I document rather than
   assume.** The assertions describe what the API actually does, including the parts I would not design that
   way, and the note says what a banking client would need instead.
6. **Task 5 is answered as a recommendation, not as a description.** The delivery manager asked for a
   confirmation that QA is green; the honest answer is that I cannot give it, so the memo gives the
   conditions under which I could.
7. **No security, penetration or load testing was performed on the public demo sites**, per the pack's notes.
   The only requests I sent were the ones the application's own pages send, from a customer I registered
   myself.
8. **Task 4 is written against the description in the pack.** Where the description was ambiguous I chose the
   conservative reading and said so in the design: a descriptive attribute if one exists, the visible label if
   not, and never the generated slot identifier.

## Questions I would have asked a BA or PO

The full list, with why each matters and the assumption I would test against, is in
[task-1/README.md](task-1/README.md), section 1.1. The ones that would change the test design most:

- Which currency the transfer limits are in, and whether the check is on the pre or post conversion amount.
- What "daily" means: per customer or per account, calendar day or rolling, which timezone, whether fees and
  other channels count, and whether a pending or failed transfer consumes the limit.
- Whether the fee is shown before the OTP, and whether it sits inside or outside the limits.
- Whether the OTP is bound to the amount, the source account and the beneficiary, and the order of the
  validations relative to the OTP.
- What the failure taxonomy is, and specifically whether there is a "pending / unknown outcome" state, because
  a client timeout after submit is not the same as a failure.
- How duplicate submission is prevented, and what the idempotency key is derived from.
- Whether the balance check uses available or ledger balance.
- What the transaction reference identifies, and where it appears downstream.
- What test environment and data we get: configurable fee table and limits, a beneficiary in another bank,
  and an SMS provider test number.

## What I deliberately left out, and why

- **Task 4 is a design, not a framework.** The pack asks for design only and says a working framework earns no
  extra credit, so there is no code, no page objects and no configuration in `task-4/`. The snippets there are
  illustrative.
- **Cross-currency transfers in Task 1.** Not in the requirement, and it deserves its own story, quote rules
  and rounding rules.
- **Performance, load, soak and security testing on ParaBank.** Out of scope by the pack's own notes, and the
  OTP cases in Task 1 are functional tests, not security tests.
- **Cosmetic findings from the exploratory session.** The pack says they do not count. I noted them and
  dropped them.
- **A third and fourth ParaBank defect.** I found at least two more (a negative amount is accepted and moves
  money the other way, and a zero amount is accepted). They are recorded in
  [task-2/README.md](task-2/README.md) with evidence, because the pack asked for two defects with distinct
  root causes, not a list.
- **The backup FX provider in Task 3.** A different contract and a different currency set. If a fallback is
  ever needed it is a second collection, and a second code path to test.
- **A full 1MB Newman JSON export.** Replaced with a trimmed summary of every assertion result, so the
  evidence is readable and the repository stays small.

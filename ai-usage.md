# AI usage

The pack says AI tools are allowed and asks for the prompts, what I kept and what I rejected. This is that
record, written plainly. It is also the honest answer to the question your leads will ask me first.

## The tools I actually use

- **Claude** for long thinking and first drafts of prose. This is where most of the drafting here happened.
- **Antigravity** and **Codex** for hands-on work: running commands, reading files back, fixing something
  that failed.
- **opencode** when I want a second opinion on the same problem without leaving the terminal.
- **Prompt Cowboy** for the prompt itself. I dump my ideas into it in whatever state they are in, it turns
  them into a proper professional prompt, and that prompt is what I use to direct the agent I am working
  with. Most of the prompts below started life there.

My pattern is the same in all of them: I dump the problem in, badly and in my own words, along with
whatever I already know and whatever I have already tried. I ask for a draft. Then I read it as a reviewer
rather than as an author, keep what I can defend out loud, and throw away the rest. When a tool tells me
something about a system, I treat it as a hypothesis until I have checked it against the system.

## How the work was actually done

I directed the session and made the decisions about what to test and what to report. A coding assistant
drove the browser, the terminal and the file edits under that direction: it registered the ParaBank
customer, ran the Postman collection, captured the screenshots and wrote the first drafts. I go through
every finding against its evidence, cut what I cannot stand behind, and reword the prose into my own voice.
That is what I am doing now, with the repository open in front of me.

So the useful distinction is not "AI wrote it" or "I wrote it". It is: every claim in this repository was
checked against the live application, the live API or a real run before it went in, and the judgement
about what was worth reporting is mine.

## How to read the prompts

Each entry has two parts: the rough prompt I typed, in my own words, and the prompt Prompt Cowboy made of
it. Two are shown in full because the difference is the point. The rest are cut to the rough prompt plus
the line that shows what the tool added, so the file stays readable.

The rough prompts are the ones I recorded during the session. I ran them back through Prompt Cowboy while
writing this file, so the before and after is visible rather than remembered.

## The prompts

### Task 1, the transfer questions, risks, cases and coverage

Rough:

> write me the questions i should ask the BA before testing a mobile banking fund transfer feature, with
> why each matters and an assumption to test against. then a risk assessment by area, then max 12 test
> cases, then coverage decisions

What Prompt Cowboy gave me back:

> You are a senior QA lead with deep experience testing mobile banking applications, particularly
> money-movement features such as fund transfers. I'm about to start testing a mobile banking fund transfer
> feature and need a test-prep pack from you, delivered as one document with four parts in this order:
>
> Questions for the Business Analyst. The questions I should ask the BA before I start testing. For each
> question, give (a) why it matters, meaning what goes wrong in testing or in production if it stays
> unanswered, and (b) an assumption I can test against, meaning what I would otherwise be tempted to assume,
> stated concretely enough that a BA answer can confirm or refute it. Prioritize questions that expose
> ambiguity in requirements, business rules, and integrations over generic ones.
>
> Risk assessment by area. Break the feature into its meaningful risk areas and assess each one, with a
> rating and a brief rationale tied to the consequences of failure for a bank and its customers (financial
> loss, regulatory exposure, security, customer trust). Choose the areas yourself based on what a fund
> transfer feature actually involves.
>
> Test cases, maximum 12. Select the 12 or fewer test cases that give the most risk reduction, drawn from
> the risk assessment. Do not pad to reach 12; fewer is fine if that covers the risk. For each test case,
> show which risk area it addresses and what a failure would indicate.
>
> Coverage decisions. State what the test cases cover and, just as importantly, what I am deliberately
> choosing not to cover and why. Make the trade-offs explicit so I can defend them to stakeholders, and name
> which deferred items would be the first to add if time or capacity allowed.
>
> Treat the feature as a standard customer-facing mobile banking fund transfer. Where details are unknown
> (transfer types, limits, supported rails, platforms, regulatory region), do not stop to ask me. State the
> assumption you are making, mark it clearly so I can correct it, and carry on. Where an unknown is itself
> something I should raise with the BA, include it in Part 1.
>
> Make the output specific to fund transfers on mobile rather than generic software testing advice, and keep
> the writing tight so each question, risk, and test case earns its place.

The "do not pad to 12" line is the one I would not have written myself, and it is the reason the case list
came back at twelve and not twenty. The rest of what it added is structure I already wanted.

Second pass, for the risk table only. Rough: *"tighten this risk table. each risk needs what could go wrong
and the impact on the customer, the bank and us as the delivery partner, ranked by money at risk"*. What it
added: rank by money at risk rather than by severity label, estimate the exposure where the table is silent
and state the basis of the estimate, merge duplicate failures, and flag risks too vague to act on. The
separate customer / bank / delivery partner columns are what stopped me writing risks that no test case
covered.

### Task 2, the two defect reports

Rough:

> help me write up two bugs i found on the parabank demo site. each needs actual vs expected, where my
> expectation comes from, severity and priority with a business justification, and they must be two
> different root causes

What it added: it made the "two root causes" rule enforceable by asking for a root cause category per
defect so the split is defensible, and it turned "where my expectation comes from" into a named source
(banking convention, the app's own behaviour, consistency with another screen, a standard) with an
instruction to say so honestly when the source is thin rather than invent authority. It also told the model
to ask me for the bugs before writing anything, which is the behaviour I wanted and would not have thought
to specify.

### Task 3, the Postman collection

Rough:

> build me a postman collection for the fx rates api at open.er-api.com. it needs to check status, response
> time, shape and the currencies i care about, run over several base currencies from a data file, use
> environment variables, capture a value and use it later, and include a negative case

What Prompt Cowboy gave me back:

> You are a senior API test automation engineer who builds Postman collections. Build me a complete,
> importable Postman collection for the free FX rates API at https://open.er-api.com, and deliver it as a
> single Collection v2.1 JSON file, plus the companion files needed to run it.
>
> The collection must include all of the following:
>
> Assertions on every successful request: status code is 200; response time is under a threshold defined as
> an environment variable; response shape is correct, validated against the API's actual fields (the result
> field, base currency code, rates object, and timestamp fields), checking types and presence of these
> fields, not only their existence; the currencies I care about are present in rates with numeric, positive
> values, taken from an environment variable so I can change them without editing scripts, defaulted to
> USD,EUR,GBP,JPY,CAD,AUD.
>
> Data-driven runs: the same request must run once per base currency from a data file (provide a CSV or JSON
> file with at least 5 base currencies). Assertions must adapt per iteration, including checking that the
> returned base code matches the requested one.
>
> Environment variables: put the base URL, the response-time threshold, and the currencies of interest in an
> environment file (provide the importable environment JSON). Reference them with {{variable}} syntax rather
> than hardcoding values.
>
> Capture and reuse: extract a value from one response (for example, a specific rate or the
> time_last_update_unix value) and store it as a variable. Use it in a later request or assertion in a
> meaningful way, such as a follow-up request or a consistency check, and make the dependency visible
> through request ordering and naming.
>
> Negative case: include a request with an invalid base currency code and assert the API's real error
> behavior, namely the failure result and error type in the body and whatever status code the API returns.
> Verify the actual behavior rather than assuming a 4xx. If the API's behavior is ambiguous, write the
> assertion to match what the documented API returns and note the assumption in a comment.
>
> Requirements for the deliverable: use pm.test and pm.expect throughout, with clear test names that read
> well in the runner output; organize requests into logically named folders, with collection-level or
> folder-level scripts only where they reduce duplication; keep scripts defensive so a missing or malformed
> JSON body produces a clear failing test, not a script error; provide the collection JSON, the environment
> JSON, and the data file as separate, copy-paste-ready code blocks; finish with the exact Newman command to
> run the whole thing with the environment and data file, and one short sentence on how to import the files
> into Postman.

"Verify the actual behavior rather than assuming a 4xx" is the line that mattered. That assumption is
exactly what I had in my first draft, and the API returns 200 with an error body.

### Task 3, the payments questions

Rough:

> i need to test a payments endpoint. what are the risky scenarios, how do i test the idempotency key, and
> how do i prove the money actually moved and not just that the api said 201

What it added: it split idempotency into the four ways it actually breaks (concurrent requests with the same
key, retry after a timeout mid-flight, same key with a different payload, key expiry) and asked for the
expected response and side effect of each, which is what turned that answer from a paragraph into a table.
It also added the reconciliation angle, catching the case where the API says success and nothing moved, or
where money moved with no record.

### Task 4, the automation design

Rough:

> design the automation for a bank operations console with tabs and fields, design only no code. page
> objects, locators when ids change every session, dynamic dom and waits, test data on a shared environment
> with no db reset, scaling from 7 to 20 tabs, and tooling with the tradeoffs

What it added: "no code, no code snippets, no pseudo-implementations" as a hard constraint, a demand for a
locator strategy ranked in order with the conditions for each, and a verdict at the end of the tooling
section instead of a menu of options. It also forced the assumption list to the top and asked how the design
changes when an assumption is wrong, which is the part a lead will poke at.

### Task 5, the go / no-go memo

Rough:

> write a go or no go memo. release in 3 days, regression at 68 percent, uat not signed off, two open
> criticals in kyc, fx only had one happy path round, delivery manager asked me to confirm qa is green

What it added: lead with the recommendation and the single most important reason, say plainly that QA is not
green because the delivery manager asked for confirmation, and do not invent test counts, defect IDs, owners
or dates beyond what I gave. That last instruction is why the memo reads as short as it does.

### This file

Rough:

> help me write my ai usage file for a job assessment. it has to list the prompts i used and what i kept and
> what i rejected, and it has to sound like me

What it added: an instruction to be candid rather than polished, a ban on the words I never use anyway, and
a rule to mirror the tone of anything I had written myself. It also asked for a one-line reason per
rejection, which is why the list below is a list of reasons and not a list of things.

## What I kept

- **The shape of Task 1**: questions with a why and a fallback assumption, a risk table that states impact
  on the customer, the bank and us separately, and 12 cases each covering a different failure mode. It is how
  I write test designs at work, and the risk table stopped me writing risks that no case covered.
- **The "where my expectation comes from" sections in both bug reports**, after I checked each claim against
  the application. The strongest argument for the funds-check defect is the app's own behaviour: it shows
  Available Amount $0.00 for the overdrawn account, so it knows the difference and fails to act on it.
- **The cross-rate assertion in the collection.** It was the assistant's suggestion and it is the best
  assertion in the set, because it catches an inverted or inconsistent rate table that no shape assertion
  would.
- **The Task 5 framing** of a conditional go with named conditions instead of a vague "not ready". It is
  answerable, and it puts the decision where it belongs.

## What I rejected, and why

- **28 questions in Task 1.** Generic ones ("what is the definition of done", "who are the stakeholders")
  went. They would not have changed a single test case, and the pack says a focused list beats thirty generic
  ones.
- **A third reported defect: negative amounts.** The first draft wanted it as one of the two. It shares the
  transfer handler with the funds-check defect, and the pack asks for two distinct root causes, so it moved
  to the observations section of task-2 with its raw response, and I would raise it as its own ticket on the
  same day.
- **"The form accepts a blank first name."** False. The live form shows "First name is required", so the
  claim was replaced with the ZIP and phone case I could reproduce twice. This is the one that mattered
  most: it would have collapsed in the interview.
- **A "verify in the database" step in nine of the twelve Task 1 cases.** Trimmed to the cases where the
  ledger check is the point. Repeating it everywhere made the cases longer without adding coverage.
- **A performance smoke case in Task 1.** Dropped: no environment for it here, and it would have used one of
  the twelve slots on something the team cannot run yet.
- **A Frankfurter fallback request inside the Task 3 collection.** Different contract, different currency
  set, different error format. Mixing providers in one collection would have made the assertions weaker.
- **A claim that the rate API returns 400 for an unsupported currency.** It returns HTTP 200 with
  `{"result":"error","error-type":"unsupported-code"}`. I checked it and rewrote the whole negative-case
  section, including the argument about what a banking client would need instead.
- **A framework scaffold for Task 4.** The assistant offered a working page object and config to go with the
  design. The pack says a full implementation earns no extra credit, and a half-built framework in a design
  task invites questions about code nobody ran. The snippets that stayed are the ones that shorten a
  sentence.
- **Cypress in the Task 4 tooling section.** The first draft recommended it for developer experience. A
  console with tabs and possibly embedded frames is the wrong shape for a single-tab runner, and this team
  already writes Playwright.
- **The full 1MB Newman JSON export.** Replaced with a trimmed summary of every assertion result, so the
  evidence is readable and the repo stays small.
- **A 1,250 word Task 5 memo.** Cut to fit the pack's one and a half page limit, which meant losing detail I
  liked. The limit is part of the exercise.
- **Marketing-flavoured wording** ("comprehensive", "robust", "seamless", "leverage"). Removed everywhere.
  If I cannot say it plainly, I do not understand it well enough to defend it.

## What I checked myself

- Both ParaBank defects were reproduced twice each, through the UI and against the endpoint the page calls,
  and the screenshots in task-2/evidence/ come from that session.
- The Postman collection was run with Newman and the log in task-3/run-logs/ is that run. Two bugs the first
  run exposed were fixed before the log was committed: the data file variable name, and an inverted
  cross-rate formula.
- The rate provider's negative-case behaviour was confirmed with my own requests before anything was written
  about it.
- Where something could not be verified, the task says so rather than smoothing it over. Two plain curl calls
  to ParaBank were answered by a Cloudflare challenge, which is why both defect reports rest on the browser
  and on the screenshots; and Find Transactions and Request Loan were opened but not tested in depth.

## Where I did not use AI

The judgement about where to look and what was worth reporting. The session notes the assistant worked from
were my own observations, and every finding in this repository is one I am prepared to explain and defend
line by line.

# Task 5 - Quality Strategy and Release Judgement

**To:** Delivery Manager, International Transfer Journey
**From:** QA Lead
**Subject:** Release readiness, go / no-go, and what I need from you
**Status:** Reply to your written request to confirm that "QA is green"

## 5.1 Recommendation

**No-go on the announced date, as the release stands today.** I cannot confirm that QA is green and I will
not sign a statement I cannot support. I can support a **conditional go** only if all five conditions below
are met by 17:00 the day before go-live. If C1 to C4 is not met, I recommend moving the date, and I would put
that to the client with you.

- **C1. The regression result is known, not estimated.** All 32% of failures triaged to a root cause. Money
  paths (transfer, fee, limit, FX quote) at 100% on the release candidate. Quarantined tests listed
  separately, never counted as green.
- **C2. The KYC criticals are closed or proven irrelevant**, with written confirmation from the KYC tech lead
  that neither is reachable from this journey, plus a regression of the profile service through it.
- **C3. FX has had one negative-path round on staging:** provider timeout, expired quote, unsupported
  currency, rate moved between quote and submit, with quote-failure monitoring live.
- **C4. UAT signed off on the journey**, by a named business owner, on the scripts that touch it.
- **C5. Operations ready:** kill switch tested, rollback rehearsed, a named owner for the first 24 hours of
  reconciliation, known-issues list accepted by their product owner.

**Why not green.** 68% is not a baseline, it is an unknown: a third of the suite is telling us something and
nobody has read it, and an uninvestigated intermittent failure in a money path is exactly what a duplicate
payment looks like before it reaches production. The KYC criticals sit in a service this journey also calls,
so "not in this release" is not "not in its dependency chain". UAT half executed means the business has not
yet said the journey does what they need, and FX, the newest component, has had one happy-path round. Each is
survivable alone. Together, on a journey that moves money, with a public announcement already made, they are
not a release I can stand behind.

## 5.2 The next 72 hours, in priority order

1. **Turn the 68% into a list.** Four engineers, 30 minutes per failing test: real defect, broken test,
   environment, or intermittent with a measured rate. Everything else depends on whether we have five
   problems or fifty.
2. **Money paths first.** Any real defect in transfer, fee, limit or FX jumps the fix queue, retested the
   same day.
3. **FX negative paths.** One engineer, one afternoon, the four scenarios in C3.
4. **UAT on the journey.** I dry-run the journey scripts with the client's team before they run them alone,
   so we find the script defects and not their patience. Sign-off booked for the day before go-live.
5. **KYC reachability in writing (C2) and ops readiness (C5).** One email either removes a blocker or
   confirms one.

**Dropped, explicitly:** cosmetic and UI polish regression, stable areas outside the journey, new automation
authoring (writing tests in the last three days is not testing the release), exploratory sessions outside the
money paths, and performance runs that would not change my recommendation.

## 5.3 Communication

**To you.** A written reply to your written request, because the answer has to survive the release: the pass
rate, how many failures are uninvestigated, the criticals and their dependency, UAT and FX status, that I
cannot confirm QA is green, what I can confirm, and what I need (a decision on the date by a stated time, two
engineers protected for triage, thirty minutes of the KYC tech lead). I ask you to record the decision and
who made it.

**To the client.** Business language, same facts. What is ready, what is not yet verified, and the risk in
their customers' terms: a transfer quoting a rate that moved, or a customer blocked at onboarding by the
profile service. Two options with dates, the conditions that would hold the announced date, and a clear ask:
their business owner for journey sign-off, by a stated time. No internal blame, no engineering jargon, not
the word "flaky".

**Where they differ:** detail, tone and the ask. Yours is a decision and a resource request; theirs is a risk
statement and a choice of dates. **Where they must not:** the facts, the conditions, the dates, the risk
statement. If the client hears a softer version and the release goes wrong, the gap between the two messages
becomes the evidence against us.

## 5.4 What I would change, and how I would make quality visible

- **Quarantine with an owner and a clock.** A failing test is quarantined within one business day with a
  named owner and a five-day fix-or-delete deadline, excluded from the pass rate and listed in the release
  pack. This is the practice that prevents next release's "30 believed flaky".
- **A separate money-path gate.** About forty API-level tests on transfer, fee, limit, idempotency and FX, on
  every merge, always green, no tolerance for intermittency. Small enough that a failure is always read.
- **Entry criteria agreed at sprint start and owned by QA:** pass rate, defect thresholds, the UAT window
  booked with the client, the FX negative round in the plan. Written in advance, the last three days become
  execution instead of negotiation.
- **Contract tests against the customer profile service** and a change log for shared services, so a KYC
  change cannot silently break the journey.
- **A feature flag per journey and a kill switch tested every release**, plus UAT scripts dry-run by QA
  before the client sees them, their business owner named at kickoff, and new joiners paired on the money
  paths in their first two weeks.

**Three metrics.** **Money-path regression pass rate**, daily in the last week of each sprint, separate from
the overall suite: the number that predicts whether money moves correctly. **Defect escape rate**, defects
found in production in the first 14 days after a release, by severity: the only metric that says whether our
testing was any good. **Time to triage a failing test**, the share of failures classified within one business
day: whether the team reads its own signals.

**What I would not measure:** test cases executed, lines of automation, tool-reported coverage as a release
gate, story points of testing, defects per tester, or a blended pass rate that mixes quarantined tests with
real failures. Each rewards activity over evidence, and the last is how a suite reaches 68% and nobody knows
what it means.

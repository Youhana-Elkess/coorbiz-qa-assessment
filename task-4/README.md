# Task 4 - Automation Design: Bank Operations Console

Design only. No framework is submitted, as the pack asks. The snippets below are illustrative, not a working
implementation.

This design is written from the written description in the pack: tabs rendered as headers, a stable
parent-wrapper per configurable item located by visible label or a descriptive attribute, a child control that
may be a text input, a checkbox or a dropdown, a generated `slot="field-145"` identifier that changes during
the session, and a required scenario of 12 or more fields across 4 or more tabs with save and
reload-persistence.

The locator table in section 3 is the part I would revisit first, because that is where the written
description is thinnest: whether the wrapper actually carries a descriptive attribute, and whether a long tab
virtualises its content. Both are flagged there.

## 1. What the automation has to prove

The console writes configuration that changes how the bank behaves: onboarding rules, KYC thresholds,
transfer limits, fees, notifications, channels, audit settings. A false pass here is worse than a failed
test, because nobody re-checks a green settings screen.

So the scenario is not "update 12 fields". It is:

1. Update 12 or more fields across 4 or more tabs, of all three control types.
2. Save.
3. Reload the console from the server.
4. Read every field back and compare it with what was written.
5. Confirm the same values through a second channel where one exists (the console's API or a read-only
   database view), because a DOM read-back after a reload can still be served from a cache.

The value of step 5 is the whole point of the task. A test that reads a field back without reloading proves
the browser kept its own state; it proves nothing about persistence.

## 2. Project structure and page object design

```
bank-ops-console/
  playwright.config.ts            projects per environment, workers, sharding, reporters
  fixtures/
    console.fixture.ts            authenticated console page, tab objects, cleanup manifest
    api.fixture.ts                config read/write for verification and restore
  src/
    config/
      environments.ts             base URL, API base, data profile per environment
    locators/
      wrapper.ts                  FieldWrapper: resolve a wrapper, then its control
      controls.ts                 TextControl, CheckboxControl, SelectControl, ConfigControl interface
    pages/
      console.page.ts             the shell: tab navigation, save, result toast, dirty state
      tab-page.ts                 abstract base: panel locator, wrapperFor(label), fields()
      tabs/
        onboarding.tab.ts
        kyc.tab.ts
        limits.tab.ts
        fees.tab.ts
        notifications.tab.ts
        channels.tab.ts
        audit.tab.ts
    components/
      field-group.ts              a labelled cluster of fields inside a tab
    data/
      field-catalogue.ts          per field: tab, label, attribute, control type, constraints
      generators.ts               unique values per run and per worker
      profiles/
        baseline.json             scenario data sets
    api/
      console-api.ts              read config, save config, restore config
    utils/
      waits.ts
      cleanup-manifest.ts
  tests/
    config/
      update-and-persist.spec.ts  the required scenario
      control-types.spec.ts       all three control types behave through one interface
      save-feedback.spec.ts       validation errors, unsaved-changes guard
    smoke/
      console-loads.spec.ts
  reports/
```

**What a page object is here.** `ConsolePage` owns the shell: the tab strip, the save action, the result
toast, and the "unsaved changes" state. Each tab is its own class extending `TabPage`, which owns one panel
and answers two questions: which fields exist (from the catalogue) and how to reach one by label. A field is
not a method. A field is a catalogue entry plus a `FieldWrapper` resolved at the moment of use.

**How tabs fit.** `ConsolePage.tabs` is a map of name to tab object, built once. Switching tabs is
`console.tab('KYC')`, which clicks the header, waits for the panel to be the active one, and returns the tab
object. Tests never hold a tab object across a tab switch.

**How the three control types fit behind one interface.** `ConfigControl` is the interface every control
implements:

```ts
interface ConfigControl {
  getValue(): Promise<string | boolean | null>;
  setValue(value: string | boolean): Promise<void>;   // idempotent: writes only when the value differs
  isEnabled(): Promise<boolean>;
  validationMessage(): Promise<string | null>;
}
```

`FieldWrapper.resolve(label)` reads the wrapper, inspects what is inside it, and returns the matching
implementation. The test says `await console.field('Daily transfer limit').setValue('25000')` and does not
know or care that a text input is behind it. That single call site is what keeps the design small: 20 fields
are 20 catalogue rows, not 20 methods.

**How I avoid one 900-line class.** Four rules: fields are data, not methods; one class per tab, composed by
the shell; all shared behaviour lives in `TabPage`, `FieldWrapper` or the control classes; and page objects
never contain assertions, so they cannot grow a second responsibility. A tab class that passes about 120
lines is the signal that something belongs in the base class instead.

## 3. Locator strategy

The generated identifier (`slot="field-145"`) is never a locator. It changes during the session, so anything
built on it breaks after a tab switch or a scroll, and the failure looks like flake instead of a bad locator.

Resolution order for a field:

1. **The wrapper by its descriptive attribute**, when the console has one: `[data-field="kyc-threshold"]`.
   Cheapest, stable, readable in a report.
2. **The wrapper by its visible label**, scoped to the active tab panel, exact text match:
   `panel.locator('[data-field-wrapper]', { has: page.getByText('KYC threshold', { exact: true }) })`.
   Scoping matters because labels repeat across tabs (every tab has a "Name" or an "Enabled").
3. **The wrapper by the label-to-control relationship** (`aria-labelledby`, `for=`) when the wrapper has
   neither of the above. Same intent, one level lower in quality.
4. **Never** the slot id, a positional index, or an XPath built from the DOM path.

Two guards make this safe rather than hopeful:

- Every wrapper query asserts `toHaveCount(1)` before it is used. A label that matches twice is a bug in the
  locator, and the test fails with the label in the message instead of clicking the first match.
- The locator layer is checked in CI: a grep for `slot=` under `src/locators` and `src/pages` must return
  nothing. That is a one-line pipeline step that stops the shortcut coming back in six months.

Inside the wrapper, the control is found by its type, not by its id:

```ts
async resolve(wrapper: Locator): Promise<ConfigControl> {
  if (await wrapper.locator('input[type="checkbox"]').count() === 1) return new CheckboxControl(wrapper);
  if (await wrapper.locator('select').count() === 1)             return new SelectControl(wrapper);
  if (await wrapper.locator('input[type="text"], textarea').count() === 1) return new TextControl(wrapper);
  throw new Error(`No known control inside the wrapper for "${label}"`);   // fails loudly, with the label
}
```

That `throw` is deliberate. An unknown control shape is new information about the console, and I want it as a
clear failure at the locator, not as a silent pass on a field the test never touched.

| Field | Wrapper locator | Control | Why |
|---|---|---|---|
| KYC threshold | `[data-field="kyc-threshold"]` in the KYC panel | text | Attribute present, stable across renders |
| Self-registration allowed | wrapper of label `Allow self-registration` | checkbox | No attribute in the description, label is unique inside the tab |
| Default customer segment | wrapper of label `Default segment` | select | Same, and the options come from the catalogue, not from the test |
| Daily transfer limit | `[data-field="limit-daily"]` | text | Money field, wants the strongest locator available |

## 4. Dynamic DOM, stale references and waiting

**What happens on the page.** Switching tabs replaces the panel's contents. Scrolling can re-render a long
tab, and the generated identifiers change while the session is live. Any element handle taken before those
events is detached afterwards.

**Rules I apply.**

- Re-resolve on every interaction. Locators in Playwright are lazy, so `console.field(label)` returns a
  locator that is resolved at the moment of the action, not a handle captured earlier.
- Scope every query to the active panel, and assert the panel is active before touching it
  (`expect(panel).toHaveAttribute('aria-hidden', 'false')` or the console's equivalent).
- Wait on the state the next step depends on, never on time: `expect(wrapper).toHaveCount(1)`,
  `expect(control).toBeVisible()`, `expect(control).toHaveValue(expected)` (which retries), and for the save,
  `waitForResponse` on the save request plus the success toast.
- Scroll to the wrapper with `scrollIntoViewIfNeeded()` and then re-resolve the control, because a
  virtualized tab builds the field only when it scrolls into view.
- One bounded recovery for a detached element: re-resolve once, log it, continue. If it detaches twice, the
  test fails with the label and the trace, because that is a real defect or a real locator problem.

**What I do not do.** No `waitForTimeout` or `sleep` anywhere. No `try/catch` retry loops around assertions,
which turn a product defect into a passing test. No `nth(3)` as an identity for a field. No XPath built from
the DOM path. No `networkidle` as a blanket wait on a console that polls. No assertion immediately after a
click without waiting for the effect of the click.

## 5. Test data

**No hard-coded values.** The catalogue holds what a field *is* (label, attribute, control type, max length,
pattern, allowed options). It never holds what a field should *contain*. Values come from a profile plus a
generator, so the same scenario runs against staging and against a client environment with different
thresholds without editing a test.

**Where the data lives.** `data/profiles/*.json` for scenario values, `data/generators.ts` for run-unique
values, environment configuration for URLs and tenant identifiers, and the secret store for credentials.
Nothing that identifies a real customer, and no production values, ever enters the repository.

**Uniqueness per run.** Every value the test writes carries a run suffix derived from the timestamp and the
worker index (`KYC-AUTO-20261215-1431-w2`). Parallel workers therefore cannot overwrite each other, and a
value found later in the environment can be traced back to the run that wrote it.

**A shared environment, restricted data, and no reset.** This shapes the design more than anything else:

- The suite writes only to a designated test tenant or segment (`QA-AUTOMATION-01`), never to global settings
  other teams depend on. That boundary is a constant in the config, not a convention.
- Every test that changes a field first reads and records the existing value, and restores it in a `finally`
  block, then asserts the restore. Because there is no reset, cleanup is part of the test, not an
  afterthought.
- A cleanup manifest is written per run (field, tab, old value, new value, timestamp). If a run dies
  mid-flight, a small restore script replays the manifest, so a crashed pipeline does not leave the console
  in a state another team has to discover.
- Most of the suite reads rather than writes. The write scenarios are deliberately few and owned, so the
  blast radius of a bad run is one tenant.
- Tests are idempotent: running the suite twice leaves the console as it was found, and the second run passes
  for the same reasons as the first.
- Where the console has an audit trail, the test asserts its own entries rather than assuming an empty log,
  which is the only way to verify a shared environment without owning it.

**Verifying persistence.** Save, reload from the server, read every field back through the wrapper, then read
the same values through the console API where one exists. The second read is what turns "the UI looks right"
into "the configuration was stored".

## 6. Reusability and scalability

**A new engineer adding a 5th tab** writes one class extending `TabPage` (its panel locator and, if needed,
one tab-specific helper), adds its fields to the catalogue, and registers it in `ConsolePage.tabs`. No test
changes, because the scenario is data-driven: the test reads "fields to set" from the profile, not from a
hard-coded list.

**Adding a 20th field to an existing tab** is one catalogue entry and one row in the scenario data. No code.
That is the test of the design: if adding a field needs a new method, the abstraction is wrong.

**Execution time and parallelism as the suite grows from 7 tabs to 20.**

- One login per worker, reused through `storageState`, not per test.
- Save once per tab, not once per field. Save and reload are the expensive operations, so the scenario groups
  its field updates per tab and pays that cost four times instead of twelve.
- The tab is the natural shard: tabs are independent, so tests are marked with their tab and CI can shard by
  tab (`--shard=1/4`) as the suite grows.
- Preconditions are created through the API, not through the UI, so the UI work is only the thing under test.
- A per-tab duration budget in the report, so a tab that doubles in time is visible before it becomes the
  reason the pipeline is slow.

**CI and reporting.** Every pull request runs the smoke set (console loads, one save and reload per tab).
Nightly runs the full matrix per environment. Artifacts on failure: trace, video, screenshot, and the
before/after field diff from the cleanup manifest, so a reviewer can see exactly what the run changed. HTML
report for humans, JUnit XML for Jenkins. Failures are grouped by tab in the report, because "the fees tab is
red" is the first thing anyone wants to know.

## 7. Tooling, and the trade-off I accepted

**Stack: Playwright with TypeScript**, `@playwright/test` as the runner, fixtures for the page objects and
API client, `storageState` for login reuse, trace viewer for triage, HTML and JUnit reporters, GitHub Actions
for pull requests and Jenkins for the nightly regression. The team already writes Playwright, which matters
more than any technical difference for a suite that has to be maintained by whoever is on call.

**Why this stack for this screen.** The hard part of this task is a DOM that re-renders and identifiers that
move. Playwright's lazy locators and web-first assertions address exactly that without a single sleep, and the
trace viewer shows the DOM at each step, which is the fastest way to prove whether a failure was a real defect
or a stale locator. TypeScript makes the field catalogue a real contract: a tab name or a control type that
does not exist fails at compile time, not at 2am in the pipeline.

**The trade-off I accepted.** Playwright drives Chromium, Firefox and WebKit only. If bank operations staff
use an IE-mode browser, an embedded WebView or a Citrix-published browser, this suite cannot cover that
surface, and covering it would mean a second stack (Selenium) with a second locator layer, which is exactly
the duplication I am trying to avoid. I accepted that gap because the console is an internal web application
and the browsers it must support are a question for the client, not something I can assume. The second cost:
Playwright's runner is younger than TestNG or JUnit and less familiar to a Java-heavy bank team, so the first
month includes teaching the runner as well as the page objects.

**Alternatives I rejected.** *Selenium with Java and TestNG*, which matches a classic bank stack and would be
easier to staff, but every wait and every stale-element recovery is hand-written, and this console is the
worst possible case for hand-written waits. *Cypress*, which has the best developer experience of the three,
but its single-tab model and its iframe handling make it a poor fit for an enterprise console with tabs and
possibly embedded frames.

**One more trade-off, on the layer.** Testing a settings screen through the UI is slow, and I would normally
push coverage down to the API. I am keeping the UI suite because the risk here is the wiring between the
wrapper, the control type and the save payload, and only the UI can prove that wiring. The API tests cover
the values; the UI tests cover the mapping. Both run, and neither is allowed to claim the other's coverage.

## 8. The required scenario, concretely

| Tab | Fields | Control types | Values from |
|---|---|---|---|
| Onboarding | welcome message, allow self-registration, default customer segment | text, checkbox, select | profile + run suffix |
| KYC | threshold amount, ID document required, review queue | text, checkbox, select | profile + run suffix |
| Limits | daily transfer limit, per-transaction limit, limit currency | text, text, select | profile + run suffix |
| Fees | flat fee, percentage fee, fee cap | text, text, text | profile + run suffix |

Twelve fields, four tabs, all three control types, saved once per tab, then reloaded and read back through
the wrapper and through the API. The test then restores the original values and asserts the restore.

## 9. What I would not automate

- **Every field on every run.** The catalogue may cover all 20 tabs' fields for the read-back check, but
  writing every field on every run turns a settings screen into a full-time environment disturbance. Writes
  stay on the owned tenant and on the fields the release actually touches.
- **The audit log's rendering.** It is a report, not a control; its content is verified through the API.
- **The permission matrix.** Real and important, but slow and cross-role: it belongs in its own nightly suite
  with its own fixtures, not in the console regression.

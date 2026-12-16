# Task 3 - API Testing

Provider used: **https://open.er-api.com/v6/latest/{base}** (the primary in the pack). The backup
(`api.frankfurter.app`) was not needed: the primary answered on every run, and the backup redirects through
Cloudflare when called without following redirects, so mixing the two would have muddied the evidence.
Everything below describes the provider I actually tested.

## Files

```
task-3/
  collection/fx-rates.postman_collection.json      the collection (3 folders, 5 request definitions)
  environment/fx-rates-demo.postman_environment.json
  data/base-currencies.json                         data file, 5 base currencies
  run-logs/newman-run-log.txt                       the CLI output of the run below
  run-logs/newman-run-summary.json                  per request status and every assertion result, no response bodies
  part-b.md                                         Part B, written analysis
```

## How to run it

```
cd task-3
newman run collection/fx-rates.postman_collection.json -e environment/fx-rates-demo.postman_environment.json -d data/base-currencies.json
```

Last run: 15 December 2026, **5 iterations, 25 requests, 140 assertions, 0 failed**, total 4.7s, average
response time 171ms (min 157ms, max 495ms). Newman 6.2.3.

## What the collection does

**01 Baseline snapshot (USD).** One call to `/v6/latest/USD` that pins the run. It asserts the contract
(status, content type, `result`, `base_code`, `provider`, `documentation`, a `rates` object with more than
100 currencies), the arithmetic invariant that the base currency's own rate is exactly 1, the freshness of
the snapshot, and the plausibility of the five currencies the app actually quotes. It then captures
`time_last_update_unix` and `rates.EUR` into collection variables for the next folder.

**02 Data driven base currencies.** One request definition, five iterations, driven by
`data/base-currencies.json`. Each row supplies `baseCode` and `expectedTargets`. The request URL is
`{{baseUrl}}/v6/latest/{{baseCode}}`, so the base currency is never hard-coded and no request is duplicated.
Per iteration it asserts the same contract, that the base currency's self rate is exactly 1, that every
expected target is present with a positive numeric rate, that the snapshot is still the one from the
baseline, and the cross-rate consistency check described below.

**03 Negative cases.** An unsupported code (`XYZ`), a malformed non-alphabetic code (`123`), and a
lowercase code (`usd`), each asserting the behaviour actually observed rather than the behaviour I would
like.

## The value I captured, and why

The baseline captures `rates.EUR` for USD and the snapshot timestamp. The data driven request then asserts:

```
expected EUR per base = usdToEur * rates.USD      (tolerance 0.5%)
```

That is a cross-rate consistency check, and it is the one assertion in this collection that catches a real
class of failure rather than a shape change. The app shows an indicative rate before the customer commits
to an international transfer, and it computes that rate from this table. If the provider ever serves an
inverted pair, a stale currency, or a partially updated table, every individual rate still looks like a
valid positive number, all my other assertions pass, and the customer is quoted a rate that is wrong by a
factor of a hundred. Multiplying the two independent quotes back through USD is what detects it.

I also assert that the snapshot timestamp is identical to the baseline's, because a cross rate is only
comparable inside one snapshot. If the provider updates between the two calls, the test fails with a
message that says the snapshot changed rather than pretending the rates disagree.

The second captured value, the snapshot timestamp, is used for the same reason from the other direction:
it is the "as of" that the app must show next to an indicative rate, and it is the field I would expose in
our own transfer service's response.

## What the assertions verify, and why those

| Assertion group | What it protects | Why I chose it |
|---|---|---|
| HTTP status, content type, `result`, `base_code` | The call did what was asked, and the response is the one I think it is | Cheapest possible check. `base_code` matters because a cache or a proxy serving another base is a real failure mode for a rate API |
| Response time under budget (environment variable, 3000ms) | The screen that shows the rate before an international transfer does not hang | A rate lookup sits in a synchronous user journey. The budget is an environment value so it can be tightened per environment rather than edited in five places |
| `rates` shape and size (>100 currencies) | A truncated or error shaped payload cannot pass as a rate table | A `result: error` body has no `rates`, and an empty table would otherwise satisfy "200 and JSON" |
| Base self rate == 1 | The table is anchored to the base it claims | Catches an inverted or mislabelled base, which is the single most dangerous error for an FX consumer |
| Snapshot freshness (< 7 days) and next update > last update | The app is not quoting a week old rate | The provider updates daily. Seven days is deliberately loose: I want to catch a dead feed, not police a weekend |
| Target currency present, numeric, positive, finite | The specific currencies the app quotes exist | Presence of the four currencies the journey needs, not the whole table |
| Plausibility bands per currency (baseline only) | A scrambled or inverted table | Wide bands (EUR 0.5 to 2.0, EGP 10 to 200, SAR 3.0 to 4.5, JPY 80 to 250, KWD 0.2 to 0.5). Wide on purpose: they catch a factor-of-ten error, not a market move, so the test does not fail for a reason nobody cares about |
| Cross-rate consistency, data driven | A wrong or inconsistent rate for a base other than USD | See above. This is the assertion I would keep if I could keep only one |
| Negative case behaviours | How the client must handle a bad currency code | Pinned to the observed behaviour, see below |

## The negative cases, and whether this is what I would want from a rates provider

**Unsupported code (`XYZ`):** the provider returns **HTTP 200** with
`{"result":"error","error-type":"unsupported-code"}`. There is no `rates` object. The assertions pin that
exactly: 200, `result: error`, `error-type: unsupported-code`, and no `rates` property.

Is that what I want in a banking app? No. A 200 tells every generic client, every retry policy, every
monitoring check and every CDN log that the call succeeded, and the failure only exists inside the body.
A client that checks `response.ok` and then reads `rates` gets `undefined`, and depending on how it is
written it either shows a blank rate or throws further down. For a rate a customer is about to accept on an
international transfer, I want a 4xx with a machine readable error code and a stable body shape, so that
"no rate available" is a first class outcome the app can render and monitoring can alert on.

The practical consequence for our side is that the client must validate the body, not the status, and must
treat a missing `rates` entry as a failure to quote rather than a rate of zero. That is a requirement I
would put in the story, because it is invisible until the day a currency is retired.

**Malformed code (`123`):** the request never reaches the rate service. The CDN answers **404** with an
HTML page. So there are two different error shapes for two kinds of bad input, and the client cannot read
an `error-type` from the second one at all. A client that parses JSON on every non-200 will throw here.

**Lowercase code (`usd`):** accepted, and `base_code` is normalised to `USD`. That is friendly, but it
means the API will happily accept whatever the user typed. If the app passes user input straight through,
the validation that matters (is this a currency we support) has to happen on our side, because the provider
answers a lowercase code with a full table.

## What I did not cover here, and why

- **Rate changes over time.** The provider updates daily, so verifying that a rate actually changes needs a
  run on two different days. What I did instead is assert the snapshot identity and the freshness, which is
  the check that would catch a frozen feed.
- **Caching behaviour.** The response carries `cache-control: public, max-age=3600` and the provider
  documents a daily update. Together that means a client can be served a rate up to an hour old from an
  intermediary. Worth a conversation with the BA about the age of rate the app is allowed to quote; not
  something a functional collection can assert on.
- **Timeouts, connection resets, 5xx and rate limiting.** I did not simulate provider failures in this
  collection. They belong in a separate reliability set with a stub or a proxy in front of the provider,
  and they are more useful there than here.
- **The backup provider (`frankfurter.app`).** Different shape, different currency set, different error
  format. If we ever need a fallback, that is a second collection, not a second request, because a fallback
  with a different contract is a code path in the app that has to be tested in its own right.
- **Authentication.** This API needs no key. A production rate feed for a bank would, and then the
  collection needs a token refresh step in a pre-request script.

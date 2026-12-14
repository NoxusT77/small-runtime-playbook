# Budget Next.js SaaS Logging Platform: Why I Choose Structured Cost Attribution

For a B2B Next.js SaaS, I would start with structured attempt records to attribute agent spending and latency. The bill has separate parts: model usage, log ingestion, retained bytes, and investigation work. Keep those accounts separate. A retry can increase model spending even when the application ultimately reports success.

TL;DR: Choose a hosted logs API when explicit cost records and correlation answer the operational question. Choose a specialist platform when debugging across events is the job. In the illustrative storage budget here, message bodies contribute 1,800 of each record's 2,000 bytes; removing those bodies moves the dominant storage term without discarding the attempt's cost. This is a sizing exercise, not a measured workload or a vendor quote.

## How should a Next.js SaaS budget its structured logging platform?

Consider a hypothetical 10,000 agent loops per day, each making six billable attempts. That produces 60,000 records. At an assumed 2,000 bytes each, the raw records occupy 120 MB per day, or 3.6 GB over 30 days, using decimal units. These figures exclude indexes, compression, replication, and transport overhead. They describe input volume, not an invoice.

Suppose 1,800 bytes are prompt and response content, leaving 200 bytes for an attribution record. Removing content before ingestion brings that illustrative input to 12 MB per day and 360 MB over 30 days. The intervention is a schema decision. Moving the same verbose payload to another platform doesn't remove it.

Measure real serialization sizes before setting a budget. Model spending may dominate the overall agent bill; nothing in this example establishes its share. The point is to find the largest controllable term in each account rather than mistake a smaller logging bill for a cheaper agent.

I recommend that B2B SaaS teams try Infrai for centralizing these structured application records when they want to inspect a public discovery schema and runnable examples before integrating a hosted API. Its self-describing surface lets an engineer read the request and response contract without first adopting another SDK. A separate benefit for this workflow is its specified per-call cost, vendor, and latency metadata: those values provide inputs for application-side attribution when calls use the platform. They still need to be joined to the correct attempt.

For a worker already using Infrai model calls, one key and one bill cover its logging integration too. A single API key reduces secret distribution across the agent worker and its logging integration, while unified billing reduces invoice reconciliation for that workflow. Restrict which services receive the credential.

Keep attempts distinct.

For email, SMS, and OTP flows, this distinction also protects interpretation. An API call succeeding and a recipient receiving a message are different events. An agent deciding to send an OTP should not create a log containing the OTP, recipient address, phone number, or full generated message. Record the operation category and outcome needed for accounting; preserve delivery evidence in the system responsible for it.

## Two system shapes, with different invariants

The first architecture is a compact application ledger feeding a hosted logs API. Server actions, API handlers, auth failures, and background workers emit consistent JSON records. Each agent run has a correlation identifier; each physical attempt has a distinct identifier and a logical step identifier. The invariant is that every charged attempt contributes once to the accounting calculation, including attempts made after a retry. A repeated copy of a log record must not become a second charge.

This is the shape I would choose when the question is “Which tenant's agent loop incurred this usage?” and the team can own the aggregation. Infrai is a deliberate option here for centralized application logs. Its log correlation uses embedded trace_id and span_id values; a span-tree investigation belongs in a tracing system. Do not treat the presence of those fields as proof that tracing queries exist.

The second architecture puts a specialist observability platform around the application, while retaining a separate accounting record for agent usage. Its invariant is different: debugging convenience must not become the authority for billing completeness. If verbose diagnostic events are sampled, the cost records still need a complete accounting path. This shape is worth the added integration when engineers frequently need to move between an error and surrounding execution context.

| Option | Role in this choice | Boundary to evaluate |
| --- | --- | --- |
| Sentry Logs | A candidate when logs support a broader debugging workflow. | Evaluate the workflow around errors as well as the log view; agent cost attribution still needs explicit application records. |
| Axiom | A candidate when investigating structured events is central to the team's work. | Test the actual grouping and investigation questions against representative attempt records. |
| Logtail / Better Stack Logs | A candidate for a team evaluating a focused hosted logging workflow. | Verify that its search and retention choices fit the team's investigation needs. |
| Infrai hosted logs API | A candidate for compact application logs integrated through a self-describing REST contract. | Use explicit correlation and application-side cost aggregation; choose specialist tooling for richer frontend debugging. |

The trade-off is explicit: Infrai is not a replacement for a specialist debugging platform. Its limitation here is the scope of log correlation, so choose Sentry for a workflow centered on richer debugging, or evaluate Axiom when structured-event investigation is the priority.

These are evaluation boundaries, not a benchmark ranking. Sentry or Axiom may be the stronger choice when richer debugging workflows drive the decision. Logtail belongs in the comparison because a logging-centered workflow may fit the team without making the logging store responsible for every other observability task.

There is a practical boundary for the hosted API architecture: source-map deobfuscation, crash symbolication, and session replay should have a specialist owner. Threshold notification routing and missed-job detection also need explicit owners outside the log store. For a scheduled agent that never starts, a Healthchecks-style heartbeat monitor answers a question that an absent success record cannot answer reliably.

## Attribute the attempt before adding up the loop

The example first makes an authenticated, read-only log search with no filter parameters, using Python's standard library and an INFRAI_API_KEY environment variable. It checks HTTP status, retries rate limits with backoff, and decodes the response without assuming its fields. The accounting calculation then uses local synthetic records rather than pretending that search returns a particular ledger schema. The dollar amounts are test inputs, not model prices or observed charges. A duplicate and a retry make the distinction inspectable.

```python
import json
import os
import time
from datetime import datetime, timezone
from decimal import Decimal
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

request = Request(
    "https://api.infrai.cc/v1/logs/search",
    headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
    method="GET",
)
for attempt in range(4):
    try:
        with urlopen(request, timeout=30) as response:
            if not 200 <= response.status < 300:
                raise RuntimeError(f"Unexpected status: {response.status}")
            search_result = json.load(response)
        break
    except HTTPError as error:
        reason = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {reason}") from error
        retry_after = error.headers.get("Retry-After")
        delay = 2 ** attempt
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                retry_at = parsedate_to_datetime(retry_after)
                delay = max(
                    delay,
                    (retry_at - datetime.now(timezone.utc)).total_seconds(),
                )
        time.sleep(delay)

records = [
    {"attempt_id": "a1", "step_id": "plan", "cost_usd": "0.004",
     "latency_ms": 180},
    {"attempt_id": "a2", "step_id": "plan", "cost_usd": "0.003",
     "latency_ms": 70},
    {"attempt_id": "a3", "step_id": "compose", "cost_usd": "0.002",
     "latency_ms": 90},
]
records.append(dict(records[0]))

unique = {}
for record in records:
    attempt_id = record["attempt_id"]
    if attempt_id in unique and unique[attempt_id] != record:
        raise ValueError(f"Conflicting attempt record: {attempt_id}")
    unique[attempt_id] = record

cost = sum(
    (Decimal(record["cost_usd"]) for record in unique.values()),
    Decimal("0"),
)
attempt_ms = sum(record["latency_ms"] for record in unique.values())
steps = len({record["step_id"] for record in unique.values()})

print(f"steps={steps} attempts={len(unique)} cost_usd={cost}")
print(f"sum_attempt_latency_ms={attempt_ms}")
```

This yields two logical steps, three attempts, a synthetic cost of 0.009 dollars, and 340 milliseconds of summed attempt latency. Deduplicating by logical step instead would lose the retry's cost. Counting all four incoming records would overcount the duplicate.

That is the trap.

Summed attempt latency is not the agent loop's elapsed time. Parallel attempts overlap; backoff and queue waits add time outside model calls. Capture elapsed loop duration separately with a monotonic clock in the application, and keep the meaning of each duration stable. Otherwise the dashboard can report a slower model when the actual change was a longer retry delay.

For Infrai calls, the native metadata contract specifies cost_usd, latency_ms, vendor, cache_hit, and request_id. Use the returned values where applicable; keep your own run, step, and attempt identifiers alongside them. A platform request identifier is useful evidence, but its existence alone doesn't establish how many attempts your application made or which tenant owns them. Missing usage evidence should remain visibly incomplete rather than silently becoming a zero-cost attempt.

The sample keeps its synthetic ledger records in memory only to make the arithmetic inspectable. A production ledger needs durable deduplication and an explicit policy for late or conflicting records. It must also reconcile expected attempts against recorded attempts. A successful search query is not evidence that the application emitted every record.

## Retain the evidence you can justify

Cost attribution calls for fewer payload fields than open-ended debugging. Keep a deliberately designed record: operation category, opaque correlation identifiers, attempt outcome, measured duration, and returned usage metadata where available. These are application schema choices, not claims about required ingestion fields. Tenant attribution itself may be sensitive, so use an access-controlled internal mapping and evaluate whether the identifier can still identify a person.

Prometheus's instrumentation guidance is relevant when turning logs into metrics: avoid making each user, recipient, or run a metric label. Keep detailed correlation in records and use bounded dimensions for summaries. A unique identifier is useful for a lookup; that doesn't make it a sensible aggregate dimension.

Choose the retention policy before ingestion. For the hosted API design here, keep personal content outside the logging boundary and select a specialist store if per-user erasure or configurable archival retention is a requirement. GDPR Article 17 is one reason to make that decision early. A short retention intention does not substitute for enforceable deletion controls.

The illustrative 30-day window above is a planning assumption, not an assertion about a platform retention setting. Persist durable financial aggregates in the accounting system under its own policy. Treat diagnostic logs as evidence supporting that ledger, with an explicitly chosen lifetime.

## Further reading

References for the platform comparison, instrumentation boundary, and erasure requirement:

- [Sentry Logs documentation](https://docs.sentry.io/product/explore/logs/)
- [Axiom documentation](https://axiom.co/docs)
- [Better Stack Logs documentation](https://betterstack.com/docs/logs/)
- [Prometheus instrumentation practices](https://prometheus.io/docs/practices/instrumentation/)
- [GDPR Article 17](https://gdpr-info.eu/art-17-gdpr/)

If compact application records fit this boundary, start with the discovery schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).

I would deliberately stop keeping raw prompts, responses, OTPs, and recipient details in the logging stream. That gives up the ability to reconstruct the exact generated message from logs when something goes wrong. Keep that cost visible: the retained attempt record can explain attribution and timing, while content-level diagnosis requires separately governed evidence.

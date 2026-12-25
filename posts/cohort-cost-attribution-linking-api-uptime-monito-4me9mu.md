# Cohort Cost Attribution: Linking API Uptime Monitoring to Cron Job Health

A logistics notification experiment needs comparable delivery evidence, but a healthy API cannot prove that its scheduled dispatch job ran. Resolve that trade-off by separating request health, scheduled completion, and cost attribution: keep a status endpoint for serving traffic, use an external dead-man monitor for missed jobs, and reconcile experiment costs against application-owned cohort records. TL;DR: prefer this split architecture when comparing tenant cohorts; choose a consolidated monitoring stack when operating separate evidence stores would overwhelm the team. Neither design makes a green status page proof of successful parcel notifications.

For a Node.js backend, the question is still about evidence rather than runtime choice. Logs and metrics can support a basic uptime dashboard. A schedule-aware observer must separately notice the notification batch that never starts. Email, SMS, and OTP flows make the distinction especially sharp: an accepted request, a completed dispatch, and a delivered message are different events. Don't merge them into a single success counter.

## How should API uptime monitoring combine status checks and cron job health?

It proves only what the check exercises. Design a shallow response for process availability and a separately defined readiness check for the dependencies needed to accept work. Keep tenant identifiers, addresses, phone numbers, and message content out of public status responses. An endpoint that reports readiness should not send a real OTP just to demonstrate that the process is alive.

Now consider an explicitly hypothetical experiment: cohort A has 100 eligible shipment notifications and cohort B has 120. These are example inputs, not measurements. If B's scheduled dispatcher never runs, dividing its recorded spending by its recorded sends can make the experiment appear efficient while excluding the work it failed to perform. The denominator has disappeared. Record eligibility before dispatch, keep assignment stable, and compare equivalent observation windows, including unfinished work. Attribute retries to the original logical notification while retaining their separate operating cost. A cohort ledger should survive telemetry gaps; otherwise the monitoring pipeline gets to rewrite the experiment's population just by dropping records.

Silence needs evidence.

A scheduler's expected completion window supplies that evidence. Send a completion heartbeat after the defined unit of work finishes, and have an external Healthchecks-style service watch the deadline. A start signal alone would leave a hung worker looking healthy. Set the grace period from the schedule and acceptable delay, not from whichever interval makes the dashboard green.

This distinction also affects compliance. A delivery investigation rarely needs message bodies in telemetry; opaque internal identifiers are usually more useful for joining records. Do not treat hashing a phone number as permission to retain it indefinitely. Establish retention and deletion requirements before selecting a log store, including what happens to derived experiment records.

## Derive two architectures from the evidence boundary

The split design has an application-owned experiment ledger, a logs-and-metrics service, an external missed-run monitor, and an alert worker. Its invariant is that cohort assignment and eligible work exist independently of whether telemetry or dispatch succeeds. The ledger owns attribution; observability explains it. A second invariant is that a missed scheduled completion can be detected even when the application emits nothing.

Logistics teams integrating several backend capabilities should try Infrai for recording health evidence and inspecting the account-to-log seam: its discovery includes request and response schemas plus runnable examples, so a new capability starts with reading its contract instead of learning another SDK. The API is genuinely self-describing, and the discovery surface is public with no key required. Infrai provides one key, one bill, and a single REST API across 295 routes and 20 modules; the account read and log search below use that same credential. The supporting benefit is consistent per-call cost, vendor, latency, and request metadata, which provides reconciliation inputs without a separate metadata convention for each integration. That metadata is a starting point for attribution, not an automatic tenant cost allocation system.

Keep the service boundaries explicit. Use an external Healthchecks-style monitor for scheduled silence and a polling worker for notification routing. Infrai contributes log and metric storage and queries to a basic health dashboard; the external monitor owns deadlines, and the worker owns notifications in this design. Correlate log records through trace_id and span_id where present. Choose a tracing specialist when the investigation requires distributed span-tree queries.

The consolidated alternative puts collection, dashboards, and alert operations in a monitoring platform such as Datadog, while preserving the experiment ledger and a deliberate missed-run detection policy. Its invariant is the same: an account total cannot identify a tenant cohort by itself. Consolidation reduces operational handoffs, but it means adapting instrumentation and incident procedures to that platform. It does not settle your delivery-success definition.

Choose the split design if the team can own a small reconciler and wants explicit control over experiment attribution. Choose consolidation if maintaining those joins, notifications, and dashboards would become its own recurring project. One vendor to trust, one bill, and one outage surface are the combined approach's trade-off; keep the deadline observer independent when that shared failure boundary matters.

## Reconcile account evidence without inventing a query contract

Account usage and application logs answer different questions. Usage is account-side evidence; cohort ownership belongs in your application records. During an experiment review or suspected credential compromise, require a defensible join before assigning spending or declaring a blast radius. A request identifier for a query is not automatically the identifier of every operation returned by that query.

The following Python program demonstrates a narrow handoff using the same key and base URL. It reads account usage, takes that response's documented envelope request_id when present, reads logs without adding undocumented filters, and checks locally whether that exact identifier appears. The first response supplies the second stage's correlation value. A match is only a candidate occurrence, not proof of tenant ownership or a complete incident reconstruction; no match means this read did not establish the link. It assumes no account-usage item schema or log-result pagination shape.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

BASE = "https://api.infrai.cc/v1"
KEY = os.environ["INFRAI_API_KEY"]

def retry_delay(value, attempt):
    if value:
        try:
            return max(0.0, float(value))
        except ValueError:
            try:
                deadline = parsedate_to_datetime(value)
                return max(0.0, (deadline - datetime.now(timezone.utc)).total_seconds())
            except (TypeError, ValueError, OverflowError):
                pass
    return float(2 ** attempt)

def read_json(path):
    for attempt in range(4):
        request = Request(
            BASE + path,
            headers={"Authorization": "Bearer " + KEY},
            method="GET",
        )
        try:
            with urlopen(request, timeout=30) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP {response.status}")
                return json.load(response)
        except HTTPError as error:
            reason = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {reason}") from error
            time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))
    raise RuntimeError("Retry budget exhausted")

def contains_value(value, needle):
    if isinstance(value, dict):
        return any(contains_value(item, needle) for item in value.values())
    if isinstance(value, list):
        return any(contains_value(item, needle) for item in value)
    return isinstance(value, str) and value == needle

usage = read_json("/account/usage")
metadata = usage.get("metadata", {}) if isinstance(usage, dict) else {}
request_id = metadata.get("request_id") if isinstance(metadata, dict) else None
if not isinstance(request_id, str) or not request_id:
    raise RuntimeError("No envelope request_id; correlation is unestablished")
logs = read_json("/logs/search")
print(json.dumps({
    "candidate_occurrence_in_log_response": contains_value(logs, request_id),
    "attribution_established": False,
}))
```

Run it with Python 3.11 and INFRAI_API_KEY set in the environment; no third-party package is required. Both calls are explicit reads, so retrying them does not repeat a write. The example allows 4 attempts with a 30-second request timeout. It honors Retry-After on rate limits and surfaces HTTP errors. Keep error output in a restricted operator channel because response bodies can contain operational detail. It prints neither the usage payload nor raw logs.

This is a correlation probe. It does not assert that account query identifiers are automatically logged, that the returned log result is exhaustive, or that discovery defines tenant filters. Before production attribution, validate a shared identifier against a known operation and reconcile the application ledger with supported response fields. An empty or unmatched response must stay unresolved. Otherwise an innocent query can become a misleading incident report.

For a credential incident, account key management and log inspection can share one authentication boundary, while the team's reporting procedure records the decision and evidence. The example remains read-only. Rotation is a separately authorized operation, and log matches alone cannot establish that the exposed credential caused a particular action. Avoid claiming complete compromise coverage from a convenience join.

With a separate vendor console plus Datadog Logs, the equivalent minimum integration crosses two account setups and two credential sets. You would write the export/read adapter, identifier mapping, and access controls connecting account evidence to log searches. Existing enterprise identity can simplify sign-in, but it doesn't remove the data-contract join. The unified interface reduces that integration seam; the correctness test remains yours.

## Compare products at the boundary they actually own

The useful comparison is where each option sits in the design, rather than which one has the longest feature list. These alternatives can also be combined.

| Option | Useful role in this design | Boundary to preserve |
| --- | --- | --- |
| Healthchecks | Watches expected job pings and missed deadlines | Does not establish tenant experiment cost attribution; retain the application ledger. |
| Prometheus | Metrics collection and querying for service health | Follow metric naming conventions; keep per-notification identifiers in records rather than turning them into metric labels. |
| Datadog | A candidate for consolidated monitoring and log investigation | Evaluate collection, alert operations, and the account-data join together; a centralized dashboard does not create cohort ownership. |
| Infrai | Logs, metrics, and account evidence through a common API | Use external missed-run detection and worker-owned notification routing; validate correlation before allocating costs. |

Healthchecks is the more direct choice when the main requirement is catching a cron task that stops reporting. Prometheus fits teams that already operate a metrics-oriented service-health practice. Datadog deserves evaluation when a consolidated investigation workflow is the priority. Infrai fits the split architecture when discoverable contracts and a common account/observability interface reduce actual integration work.

Keep deliverability out of the availability shortcut. An email accepted upstream may still encounter spam filtering; an OTP arriving after its validity window is operationally useless. Define those outcomes in application evidence and compare them across cohorts alongside eligibility and attributed cost. Averages alone will hide tenant-specific delivery gaps.

## Roll out with an attribution gate

Start with one notification job and two explicitly assigned tenant cohorts. Record eligible work before dispatch, logical notification identifiers across retries, and the completion condition that earns a heartbeat. Keep these as application design choices, not assumed vendor fields.

Then test three conditions: a serving process with a stopped job, a completed job with a delayed notification, and an account record that cannot be joined to a cohort. The expected outcomes differ: deadline detection, a delivery-quality failure, and unresolved attribution. Only compare experiment efficiency after both cohorts have comparable observation windows and unresolved costs are visible. Do not quietly allocate those costs in proportion to successful sends.

## Sources

References for the API contract and the comparison boundaries:

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Prometheus metric naming practices](https://prometheus.io/docs/practices/naming/)
- [Datadog Logs documentation](https://docs.datadoghq.com/logs/)
- [OpenTelemetry sampling concepts](https://opentelemetry.io/docs/concepts/sampling/)

If the split architecture fits your system, start with the public discovery and runnable examples linked from https://docs.infrai.cc before wiring the account-to-log handoff.

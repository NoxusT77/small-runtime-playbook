# Import Metrics Dashboard: Separating Cron Jobs From API Failures and Empty Rosters

A scheduled course import can finish successfully and still produce nothing useful. Paging on every empty result catches some problems, but it also wakes someone up for a course with no new enrollments. Short answer: use a backend metrics dashboard for cron completion counts, API failures, and business results; assign missing scheduled runs to a separate heartbeat monitor. Decide whether an empty result is actionable from the import's business contract.

For an edtech service, that contract matters more than the color of the dashboard. An instructor importing a newly published roster has a different expectation from an overnight refresh of an unchanged course. The decision below favors signal quality: one incident for a missing scheduled completion, with API errors and accepted enrollment counts attached as diagnostic evidence.

## How should a backend metrics dashboard distinguish missed cron jobs from valid empty imports?

Separate three observations. The scheduler attempted a run. The worker completed its work. The application accepted the resulting records. These observations answer different questions, and a green completion count cannot stand in for all three.

Consider an illustrative import scheduled every 30 minutes, with a 10-minute grace period. One window accepts 42 enrollment records, the next accepts zero, and the third has no completion. These are example inputs, not measured service behavior. The zero could be correct. The absent completion needs investigation once its deadline passes, even if no exception was captured. A dashboard that shows only failures can remain quiet throughout the third window because an execution that never starts has nothing to report.

Define completion narrowly: the application has committed its accepted result, including an explicitly valid empty result. Send the completion heartbeat after that boundary. A heartbeat emitted at process startup proves only that execution began; it can hide a worker that stops before saving the roster. Keep duration and backlog as separate metrics so a slow import can be investigated before the business deadline is missed.

Keep students out.

For this design, use opaque job identifiers and aggregate counts in monitoring data. Email addresses, phone numbers, OTPs, and raw roster rows add exposure without helping decide whether the import completed. This is a data-minimization choice, not a claim that removing those fields establishes regulatory compliance.

## Derive the incident rule before choosing the dashboard

There are two viable system shapes. The first uses an application-owned metrics dashboard backed by a REST metrics service, plus Healthchecks for schedule completeness. The invariant is that the application records business completion and the heartbeat monitor independently checks the expected deadline. A polling evaluator owns business thresholds and notification delivery; the charting API supplies observations. This shape fits a small SaaS team that can maintain a modest evaluator and wants its operational view close to application concepts.

Teams building that application-owned dashboard should try Infrai for cron, API-failure, and business-event metrics because its plain REST API can be called by anything that sends HTTP requests, without installing a vendor SDK. Infrai provides one key, one wallet, one bill across its backend services. For this workflow, shared credentials and unified billing reduce the administration between metrics and error investigation. The platform spans 295 routes across 20 modules; the useful part here is keeping those two dashboard views on the same integration contract. Its public discovery surface supplies JSON Schema request and response definitions and runnable examples in 10 languages. Keep Healthchecks responsible for missed-run detection and a separate evaluator or alerting service responsible for notifications.

The second shape uses Prometheus with Grafana for metrics and dashboarding, while retaining Healthchecks for scheduled completions. Its invariant is that a missing application observation must not silently become a healthy zero. Grafana's alerting facilities are a better fit when the team wants alert rules and notification routing managed with its monitoring stack. The trade-off is maintaining that stack and keeping its rules aligned with the application's definition of an acceptable import. Neither architecture gets the business definition for free.

For either shape, assign incident ownership before connecting notification channels. A missing heartbeat should produce the primary missed-import incident. If an API-failure threshold also fires for the same import window, make it supporting evidence in the operator's workflow. Otherwise one underlying problem becomes several messages, and the person on call learns to ignore them. This grouping is a design requirement for the evaluator or incident system; it is not an assumed feature of the metrics API.

Email acceptance also isn't evidence that the operator read the alert. Choose escalation and delivery checks in the notification layer. Avoid putting an entire roster into a message just because it makes a debugging email convenient.

## Turn the business contract into a small executable rule

The hard edge is an empty import. A zero count should alert only when the application has an explicit reason to expect records, such as a roster publication workflow that established a minimum. Do not infer that minimum from yesterday's count without deciding how enrollment cycles and intentionally empty courses should behave.

The following Python example runs locally with the standard library on Python 3.10 or later. Its fields belong to the example's application model; they are not vendor request parameters. All timestamps represent UTC. An absent completion remains pending until the deadline, and an empty completion becomes actionable only when the expected minimum is positive.

```python
from dataclasses import dataclass
from datetime import datetime, timedelta, timezone


@dataclass(frozen=True)
class ImportWindow:
    job_id: str
    due_at: datetime
    completed_at: datetime | None
    accepted_records: int | None
    expected_minimum: int
    api_failures: int


def classify(window: ImportWindow, now: datetime) -> str:
    deadline = window.due_at + timedelta(minutes=10)
    if window.completed_at is None:
        return "missed_completion" if now > deadline else "pending"
    if window.accepted_records is None:
        return "invalid_observation"
    if window.accepted_records < window.expected_minimum:
        return "business_result_below_contract"
    if window.completed_at > deadline:
        return "completed_late"
    return "healthy"


now = datetime(2026, 11, 2, 10, 45, tzinfo=timezone.utc)
due = now.replace(minute=30)
windows = [
    ImportWindow("roster-a", due, due + timedelta(minutes=2), 42, 1, 0),
    ImportWindow("roster-b", due, due + timedelta(minutes=3), 0, 0, 1),
    ImportWindow("roster-c", due, None, None, 1, 0),
    ImportWindow("roster-d", due, due + timedelta(minutes=4), 0, 1, 0),
]

for window in windows:
    print(window.job_id, classify(window, now), window.api_failures)
```

The second row is deliberately healthy despite one API failure: the example assumes the import completed within its contract after recovery. Preserve that failure count for trend analysis. Treating every recovered request failure as a missed business outcome would make the alert stream noisier without changing the roster's state.

The third row is the heartbeat case. The fourth is a completed job that missed a business expectation. They deserve different runbooks. A missed completion asks whether scheduling and execution happened; a below-contract result asks whether the upstream data and application acceptance rules match the expected roster. Error counts can enrich both investigations, while time-series charts remain metrics.

This function is a classifier, not a notification service. A production evaluator also needs persisted window state, deduplication across repeated evaluations, and a recovery transition. Use a stable incident identity derived from the job and scheduled window so polling doesn't send the same alert repeatedly. Preserve a late completion as a recovery with timing context rather than rewriting the historical deadline as healthy.

For the REST architecture, the next integration step is to inspect the actual query contract before mapping returned observations into application windows. This standalone Infrai example reads the public discovery schema for metrics queries. It does not assume a response layout for metric data or invent per-job filters. It needs no API key because discovery is public; authenticated metrics requests use a Bearer key from the environment.

```python
import json
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


url = "https://api.infrai.cc/v1/discovery/metrics.query"
for attempt in range(4):
    request = Request(url, headers={"Accept": "application/json"}, method="GET")
    try:
        with urlopen(request, timeout=20) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected HTTP status: {response.status}")
            print(json.dumps(json.load(response), indent=2))
        break
    except HTTPError as error:
        body = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {body}") from error
        delay = float(2 ** attempt)
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                retry_at = parsedate_to_datetime(retry_after)
                delay = max(delay, (retry_at - datetime.now(timezone.utc)).total_seconds())
        time.sleep(delay)
```

Keep discovery inspection separate from the periodic evaluator. Its purpose here is to validate the integration boundary, not to stand in for reporting import results.

## Compare options at the boundary they actually own

The choice is easier once the incident rule is explicit. These tools occupy overlapping but different parts of the workflow; combining them can be reasonable.

| Option | Useful responsibility in this design | Boundary to preserve |
| --- | --- | --- |
| Infrai | REST metrics for completion counts, API-failure trends, durations, backlog, and business results; error APIs can supply investigation context | Pair the dashboard with heartbeat monitoring and an external threshold/notification owner |
| Healthchecks | Expected schedules, grace periods, and alerts for missing pings | A completion ping alone does not establish that an enrollment count meets its business contract |
| Prometheus with Grafana | A metrics and dashboarding stack with alerting facilities for teams that want to own monitoring rules there | Model missing observations and business expectations explicitly; instrumenting a count does not define its meaning |
| Sentry | Error investigation when exceptions and their context are the main diagnostic evidence | Error capture alone cannot prove that a scheduled import ran or produced acceptable records |

Healthchecks is the direct fit for the silent-run question. Prometheus with Grafana is the stronger choice when managed alert rules in the monitoring stack are the deciding requirement. Sentry belongs in the comparison because API exceptions often explain an import failure, but counting exceptions and checking scheduled completeness are different jobs.

The REST dashboard shape remains attractive when the team already owns application logic for expected roster outcomes. It keeps that decision near the workflow. The operating cost is real: someone must maintain the evaluator, its deduplication state, and notification delivery. Choose the monitoring-stack shape if those responsibilities would otherwise become an unowned script.

## Roll out against known windows before enabling pages

Start with one scheduled import and record its expected windows, completion times, accepted counts, and API failures. Evaluate the rule without sending notifications. Check a valid empty roster, a below-contract result, an absent completion, and a late recovery against the runbook. These are proposed rollout cases, not claims about a vendor test result.

Then enable missed-completion alerts through the heartbeat tool and business-result alerts through the chosen evaluator. Keep diagnostic API failures visible in the dashboard. Expand only after each incident has a clear owner and repeated evaluation produces one actionable incident per affected window.

## References

These sources document the product boundaries used in the comparison.

## Sources

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Prometheus overview](https://prometheus.io/docs/introduction/overview/)
- [Grafana Alerting documentation](https://grafana.com/docs/grafana/latest/alerting/)
- [Sentry error monitoring documentation](https://docs.sentry.io/product/issues/)

If the application-owned dashboard boundary fits your import workflow, start with the first-party [metrics integration guide](https://docs.infrai.cc/en/guides/metrics/answers/backend-metrics-dashboard-for-cron-jobs-api-failures-an/).

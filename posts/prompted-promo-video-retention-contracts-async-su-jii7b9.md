# Prompted Promo Video Retention Contracts (Async Submission, Polling, and Cache Boundaries)

For a B2B SaaS service generating short promo videos from prompts, choose the async job contract that makes artifact retention explicit before choosing a generation backend. TL;DR: accept a prompt into a durable job, poll a small status record, and authorize access to the finished clip separately. Bound retained bytes and cached copies independently. That gives storage and cache cost a concrete operational boundary without making price the argument.

The reader implementing this API in Node.js needs a submission-and-polling contract, but the decision below is independent of the application runtime. The critical path is illustrated in Python. This engineering note proposes a contract; field names, state transitions, and numerical examples are design choices, not claims about an external API.

## Decision: give every generated artifact an expiration owner

Adopt a retention-first lifecycle. Submission creates a tenant-scoped job identifier and a request fingerprint. The job owns generation state; the artifact record owns the output location, size, and retention deadline. A polling response returns generation state plus artifact availability, without carrying video bytes or a durable download credential. An authenticated download operation checks the current artifact record before granting access.

Separate those clocks.

A render can have succeeded while its output has subsequently expired. Represent that as a successful generation with an expired artifact, rather than silently starting another render when someone polls an old job. For a campaign manager reopening an email notification, that distinction determines whether the interface explains an expiration or unexpectedly launches new work.

The editorial angle here is lifecycle ownership: who can keep a clip, for how long, and which copies must disappear together. Treat the generated clip, its preview, and any retained source material as separately accounted objects under one deletion policy. A short promo is still customer content. A prompt can contain an unreleased offer or a customer name; keeping job metadata indefinitely also deserves an explicit decision.

## How should a prompt API generate short promo video jobs with async polling?

The first invariant is tenant isolation. Every status lookup and download authorization must constrain both the tenant and the job identifier. A hard-to-guess identifier is useful as an identifier; it should not become the authorization rule. Keep credentials out of notification messages and routine application logs. The second invariant is submission identity. Scope an idempotency key to the tenant and bind it to a fingerprint of the generation inputs. Reusing that key with different inputs is a conflict in this proposed contract. A submission retry can recover the existing job; it must not create another retained clip merely because the first response was lost. Include every output-affecting setting in that fingerprint, including the chosen generation configuration and requested dimensions. Consider a proposed acceptance test: a campaign editor submits a clip, loses the response, changes the offer text, and retries with the original key. Returning the original clip would conceal the changed request. Creating another job would defeat the key's purpose. Reject the mismatch, explain it to the editor, and require a new submission identity for the new creative intent. That test ties authorization, deduplication, and user-visible behavior together.

The key identifies an intent. It isn't permission to reuse a different tenant's output.

The third invariant is bounded ownership. Count retained output bytes, derived preview bytes, and unfinished uploads separately. A useful illustrative inventory is 40 campaign variants at 12 MB per clip: 480 MB of primary video, before previews or additional copies. Those are planning inputs, not measured output sizes. If another delivery layer retains a full copy of each clip, the inventory contains another 480 MB. Replace both assumptions with observed bytes before setting quotas.

There is a delivery trap here: successful generation is not successful notification.

Model them independently. A notification retry should reference the same job, and a failed email delivery should not trigger another render. This is the same discipline worth applying to OTP delivery: retrying the message and repeating the underlying action are separate decisions. Use an authenticated application link in the notification so that a forwarded message does not itself confer access to the clip.

Define failure boundaries before implementation. A submission timeout leaves acceptance uncertain and should be reconciled with the same idempotency key. A polling timeout leaves the latest state unknown; it does not prove that generation failed. Exhausting the client's polling budget stops observation, not the job. Artifact deletion has its own lifecycle too: first deny new access, then remove the stored objects and derived copies, then record completion.

## Compare retention behavior before integration convenience

The alternatives below are proposed application policies. Their suitability depends on the team's retention obligation and measured reuse, rather than a supplier's feature checklist.

| Application policy | Storage and cache boundary | Operational trade-off | Appropriate condition |
| --- | --- | --- | --- |
| Retained output with an explicit deadline | Count output and previews until deletion completes; bound delivery copies separately | Requires expiration workers and deletion reconciliation | Campaign users need repeat access during a defined review window |
| Brief handoff followed by deletion | Retain only through a declared transfer window | The receiving system must acknowledge custody; late readers need a clear expired state | Another approved system owns the final campaign asset |
| Render again on demand | Keep the request recipe under its own retention policy | Each repeat view can require new generation work; do not promise identical bytes without a separate guarantee | Occasional previews may tolerate regeneration and waiting |

Select the first policy for this proposed workflow because campaign review needs a stable artifact during its declared window. The trade-off is explicit: predictable repeat access requires deletion machinery and storage accounting. It does not justify retaining every intermediate frame.

Preview selection belongs in the inventory as well. The image-format guide in References documents format capabilities and compatibility considerations; use it when choosing a preview representation. It does not establish a universal preview size or provide a video-generation contract. Measure the actual preview assets, and check whether animation, transparency, or browser support is needed before creating multiple derivatives by default.

## Critical path: observe a job without extending its retention

The example below encodes the client side of the proposed contract. Its generic adapter must authenticate the tenant, apply a timeout to each network request, validate response fields, and return the application states shown here. It supplies no external endpoint or vendor SDK. Submission uses one stable key; polling never resubmits. The observation deadline deliberately does not cancel generation.

```python
import asyncio
import random


async def await_clip(api, tenant_id, request, submission_key):
    job = await api.submit(
        tenant_id=tenant_id,
        request=request,
        idempotency_key=submission_key,
    )
    loop = asyncio.get_running_loop()
    deadline = loop.time() + 90.0
    delay = 1.0

    while True:
        remaining = deadline - loop.time()
        if remaining <= 0:
            return {
                "job_id": job.id,
                "observation": "paused",
            }

        try:
            status = await asyncio.wait_for(
                api.status(tenant_id=tenant_id, job_id=job.id),
                timeout=min(5.0, remaining),
            )
        except TimeoutError:
            status = None

        if status is not None:
            if status.generation_state in {"failed", "canceled"}:
                return {
                    "job_id": job.id,
                    "generation_state": status.generation_state,
                }
            if status.generation_state == "succeeded":
                return {
                    "job_id": job.id,
                    "artifact_state": status.artifact_state,
                }
            if status.generation_state not in {"queued", "running"}:
                raise ValueError("Unexpected generation state")

        remaining = deadline - loop.time()
        if remaining > 0:
            await asyncio.sleep(
                min(remaining, random.uniform(delay / 2, delay))
            )
        delay = min(delay * 2, 8.0)
```

The 90-second observation budget, five-second status timeout, and eight-second delay ceiling are illustrative settings. Choose production values from the intended user interaction and measured completion times. Submission has a separate adapter timeout; if it expires, the caller can reconcile using the original key. Authentication failures and invalid requests propagate for handling by the application instead of being hidden in an endless polling loop.

Polling must never become an accidental retention lease.

Nor should minting a download credential silently reset the artifact's deletion deadline. If a user explicitly requests an extension, treat that as a separate authorized operation with a quota check and an audit event. Otherwise an automated status checker could keep a forgotten campaign alive indefinitely.

At deployment, exercise the lifecycle with synthetic tenant data: lose the submission response, replay the same key, reuse it with a changed request, cross a tenant boundary, and expire an artifact between the status check and download authorization. That last race should produce an expired-artifact response. The status snapshot cannot reserve access forever. Also test repeated deletion attempts, and verify that successful job history remains intelligible after the output is gone.

Observe retained bytes, preview bytes, pending-deletion bytes, and delivery-cache occupancy as separate quantities. Track accepted submissions and completed renders independently of notification outcomes. Use job identifiers for correlation, while excluding raw prompts and download credentials from ordinary telemetry. Alert on deletion backlog as well as render backlog; a system can deliver clips promptly while accumulating storage that no campaign still owns.

## Rejected: making every return visit a fresh render

Regenerating on demand looks attractive if the only inventory being counted is stored video. For a campaign review flow, reject it: a return visit now depends on another generation completing, and repeated notification clicks become potential work triggers. Retaining a recipe also leaves a content-retention question to answer.

It has a valid use case. A disposable preview workflow can choose regeneration when repeat visits are rare, waiting is acceptable, and the interface makes clear that a regenerated output is a new artifact. Keep that choice explicit.

For the B2B promo workflow, accept the async job once, let polling observe it, and retain the resulting clip under a declared deadline. Make delivery access and deletion enforce that deadline. The decision is ready for implementation when the team can explain who owns every copy after the campaign ends.

## References

- MDN, Image file type and format guide: https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types

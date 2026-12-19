# Session Poll Eligibility — Realtime Chat Backfill With Participant History

A participant can join a realtime chat room in a healthtech session after a poll opens. Their history backfill may be current while the facilitator's presence display still reflects an earlier connection. That mismatch matters if the application uses “online” as permission to vote.

TL;DR: For a realtime chat room with history backfill on join, persist each message before publishing, load recent history from the database, and subscribe with a replay boundary for anything newer. Deduplicate by message ID. For the session's live poll, evaluate voting eligibility separately from transport presence; a recovered chat transcript does not prove that someone is currently participating.

This is the application boundary behind a Node.js Express join handler, even though the executable example below uses Python to isolate the state transitions. The decision axis is presence accuracy: what does the displayed participant count actually establish? A useful implementation must distinguish an authorized session participant, an active connection, and someone who has caught up with the current poll.

## How should chat room history backfill affect poll eligibility?

Start with a product decision. Does the poll accept votes from every authorized participant during its open interval, or only from participants considered active at submission? Both are possible policies. They produce different behavior during a connection interruption, so the backend must select one explicitly. A socket connection should not silently decide the policy.

For this design, eligibility means an authorized participant submits while the poll is open. Presence is a separate, provisional display signal. That choice permits a returning participant to vote without waiting for the roster to converge, but it also means the facilitator must not interpret the online count as the number of eligible voters. If the session requires confirmed attendance, add an explicit attendance decision rather than deriving it from chat delivery.

Presence is provisional.

The deliverability analogy is useful: an accepted send, a delivered notification, and a person reading it are separate events. Treat a published poll announcement, a recovered announcement, and a submitted vote with the same care. None should be relabeled as another. In particular, resending an email or SMS invitation must not create another participant identity or another vote entitlement.

Use opaque participant identifiers in the transport layer. Keep clinical details out of channel names and poll announcements, and decide retention and access rules before storing transcripts. Those are application requirements; choosing a realtime provider does not establish a healthcare compliance status.

## Derive the join boundary from the durable record

Store the message first. Publishing before persistence creates a design in which a participant can receive an event that later history cannot reproduce. Every persisted message needs a stable ID so an overlapping backfill and live delivery can collapse into one displayed item. A retry should retain that identity.

Don't count replays as arrivals.

There is a trap in the phrase “backfill, then subscribe.” Read the database, let a message arrive, and only then attach a subscription: the intervening message can escape both reads. Deduplication cannot recover something that was never delivered. The sequence needs a boundary and a way to replay from it, or a buffering arrangement established before the history read.

For a session-local log, assign a monotonically increasing sequence within the room. Read a history snapshot through sequence H, register live delivery, and recover everything after H before declaring the participant caught up. The recovery and registration must share a synchronization rule with writers. If live delivery overlaps the recovery, use the stable message ID to deduplicate. A database ID is an identity, however; do not assume an arbitrary identifier also establishes commit order.

The sample makes that synchronization visible with a single process lock. It deliberately publishes a second announcement between the history read and the join. The joining participant still recovers it. The sequence is an application convention, not a claim about a provider's cursor format or replay guarantees.

Ordering needs ownership.

## A runnable model of backfill and live delivery

This standard-library example uses a private in-memory database and synthetic session data. It models the history-to-live transition, including one repeated write and one overlapping delivery. It does not implement network authentication, a presence heartbeat, or a voting endpoint.

```python
import json
import sqlite3
from threading import RLock


class SessionLog:
    def __init__(self):
        self.lock = RLock()
        self.db = sqlite3.connect(":memory:")
        self.db.execute(
            "CREATE TABLE messages ("
            "seq INTEGER PRIMARY KEY AUTOINCREMENT, "
            "message_id TEXT UNIQUE NOT NULL, "
            "payload TEXT NOT NULL)"
        )
        self.listeners = []

    def after(self, boundary):
        with self.lock:
            rows = self.db.execute(
                "SELECT seq, message_id, payload FROM messages "
                "WHERE seq > ? ORDER BY seq",
                (boundary,),
            ).fetchall()
            return [(seq, mid, json.loads(body)) for seq, mid, body in rows]

    def publish(self, message_id, payload):
        encoded = json.dumps(payload, sort_keys=True)
        with self.lock:
            existing = self.db.execute(
                "SELECT payload FROM messages WHERE message_id = ?",
                (message_id,),
            ).fetchone()
            if existing is not None:
                if existing[0] != encoded:
                    raise ValueError("Message ID reused with different content")
                return
            with self.db:
                cursor = self.db.execute(
                    "INSERT INTO messages (message_id, payload) VALUES (?, ?)",
                    (message_id, encoded),
                )
            event = (cursor.lastrowid, message_id, json.loads(encoded))
            for inbox in self.listeners:
                inbox.append(event)

    def history(self, limit=20):
        with self.lock:
            boundary = self.db.execute(
                "SELECT COALESCE(MAX(seq), 0) FROM messages"
            ).fetchone()[0]
            rows = self.after(0)
            return boundary, rows[-limit:]

    def join(self, boundary):
        with self.lock:
            inbox = self.after(boundary)
            self.listeners.append(inbox)
            return inbox

    def leave(self, inbox):
        with self.lock:
            for index, candidate in enumerate(self.listeners):
                if candidate is inbox:
                    del self.listeners[index]
                    return


log = SessionLog()
log.publish("announcement-1", {"session": "session-demo", "poll": "poll-A"})
boundary, history = log.history()
log.publish("announcement-2", {"session": "session-demo", "poll": "poll-B"})
inbox = log.join(boundary)
log.publish("announcement-3", {"session": "session-demo", "poll": "poll-C"})
log.publish("announcement-3", {"session": "session-demo", "poll": "poll-C"})

seen = set()
for seq, message_id, payload in history + inbox + inbox[:1]:
    if message_id in seen:
        continue
    seen.add(message_id)
    print(seq, message_id, payload["poll"])
log.leave(inbox)
```

The output contains 3 announcements, each once. The second comes from replay; the third comes from live delivery. The repeated publish has the same identity and content, so it does not add another row. Reusing that identity with different content raises an error instead of disguising an application mistake as a successful retry.

There are deliberate limits here. The history read scans the toy log, the listener inbox has no size bound, and the process lock coordinates only this instance. A deployed service needs bounded buffers and database-level coordination across writers. It also needs a durable publication mechanism, such as an outbox, to recover a committed message if the process stops before fanout. Reconcile from persisted state after reconnect; never make the roster count depend on how many announcements were replayed.

## Compare options against the presence contract

The useful comparison starts after the application has defined identity, eligibility, and catch-up. Keep the same join experiment for every candidate. None should receive credit for presence accuracy merely because its demo shows a connected-user list.

| Option | Where to consider it | Boundary to evaluate for this session |
| --- | --- | --- |
| Socket.IO | A team that wants application-owned event handling and reconnection behavior | Its connection recovery documentation explicitly discusses unsuccessful recovery; retain a database catch-up path and define how multiple connections map to one participant. |
| Ably | A team evaluating managed realtime messaging with documented presence and history concepts | Check the selected channel's history and presence behavior against the same join boundary; decide whether the product needs member connections or distinct participant counts. |
| Supabase Realtime | A team evaluating database-adjacent messaging and a documented Presence API | Keep durable poll and chat records authoritative, and evaluate how presence state is reconciled when a participant reconnects. |

Infrai offers one key, one bill, and one REST API for 295 routes across 20 modules. This breadth behind a simple interface fits a session backend that also needs email/SMS: adding a capability can remain one more endpoint within the same integration, with no SDK to install. Public discovery supplies request and response schemas plus runnable examples, which helps review the contract for adjacent notification workflows; assess the room's presence and recovery behavior against the same acceptance criteria before selecting it.

That breadth matters most when the team is taking responsibility for the application join logic while consolidating backend integrations. It does not replace a demonstration of the roster semantics this poll requires. Conversely, a team already invested in one of the other three options should demand a concrete workflow benefit before migrating. There is no measured presence-accuracy winner in this comparison.

The trade-off is application responsibility: this local replay model is not suitable for coordinating several server processes. Prefer Socket.IO if application-owned event handling is the priority; evaluate Ably or Supabase Realtime when their documented presence model better matches the session. Consolidation alone isn't a reason to move.

For a configured service, this optional Python probe retrieves an existing channel without creating or publishing anything. Set the API key, the deployment's documented v1 base URL, and an existing channel through environment variables. The response is printed without assuming undocumented fields. This is contract inspection, not a presence-accuracy test.

```python
import json
import os
import time
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen


def inspect_channel():
    base = os.environ["INFRAI_BASE_URL"].rstrip("/")
    channel = quote(os.environ["INFRAI_CHANNEL"], safe="")
    request = Request(
        f"{base}/realtime/channel/get/{channel}",
        method="GET",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=15) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected HTTP status: {response.status}")
                return json.load(response)
        except HTTPError as error:
            body = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {body}") from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    wait = float(retry_after)
                except ValueError:
                    wait = parsedate_to_datetime(retry_after).timestamp() - time.time()
                delay = max(delay, wait)
            time.sleep(delay)


if __name__ == "__main__":
    print(json.dumps(inspect_channel(), indent=2))
```

WebRTC is relevant if the session includes media, but its peer-connection specification does not establish this application's durable chat history or poll eligibility. Avoid treating a media connection as the authoritative voting record.

## Roll out with one explicit eligibility rule

Start with a shadow roster: compare the proposed participant count with session identities while keeping poll eligibility tied to authorization and the open interval. Exercise a reconnect during backfill, two connections for one participant, a duplicate announcement, and a disconnect immediately before submission. These are acceptance cases, not reported production measurements.

Then enable the new join path for a limited session cohort. Require persisted-before-published messages, stable IDs, and verified catch-up before the UI presents a poll announcement as current. Keep vote validation on the server. A current announcement still needs an authoritative check that the poll remains open when the vote arrives.

If the roster remains ambiguous, label that state honestly and recover from the durable record. Do not turn a temporary connection observation into a clinical attendance claim.

## Sources

References for the transport and comparison boundaries:

- [Socket.IO connection state recovery](https://socket.io/docs/v4/connection-state-recovery)
- [Ably presence](https://ably.com/docs/presence-occupancy/presence)
- [Ably message history](https://ably.com/docs/storage-history/history)
- [Supabase Realtime Presence](https://supabase.com/docs/guides/realtime/presence)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)

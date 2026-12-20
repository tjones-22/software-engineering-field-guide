# System design: build an event signup service

[Back to the field guide](README.md)

## 1. Start with requirements, not components

Attendees browse events and reserve or cancel seats. Coordinators manage their own events. **Invariant:** confirmed reservations never exceed capacity, even if requests arrive at the same time. Email can arrive late; a confirmed seat cannot depend on email delivery.

For a first pass, assume 10,000 daily active users making 20 reads and 2 writes each: about 2.3 reads and 0.23 writes per second on average. Plan for bursts separately: 500 people clicking in 10 seconds is 50 requests per second to one event. The hot row can matter more than total traffic.

## 2. Start with one deployable application

~~~mermaid
flowchart LR
    U["Attendees / coordinators"] --> A["Web app + API"]
    A --> D[("PostgreSQL: events, signups, outbox")]
    D --> W["Outbox worker"]
    W --> M["Email provider"]
    A --> O["Logs, metrics, traces"]
    W --> O
~~~

| Interface | Contract |
| --- | --- |
| `GET /events?cursor=…` | Browse published events; cursor based on `(starts_at, id)`. |
| `POST /events/{id}/signups` | Reserve a seat; accepts an idempotency key for this caller and operation. |
| `DELETE /events/{id}/signups/me` | Cancel your own reservation, reopen the seat exactly once. |
| `PATCH /events/{id}` | Authorize the coordinator server-side; prevent lost edits with a revision check. |

Store events, signups, and notification jobs separately. Enforce uniqueness on `(event_id, attendee_id)` for active signups. Index queries you actually run, such as upcoming events ordered by `(starts_at, id)`. Review query plans before adding more indexes.

## 3. Trace one write

~~~mermaid
sequenceDiagram
    participant C as Client
    participant A as Signup API
    participant D as PostgreSQL
    participant W as Email worker
    C->>A: POST signup with idempotency key
    A->>D: Begin, claim key, lock event row
    alt Existing key and same request
        D-->>A: Prior stored outcome
        A-->>C: Return original response
    else Seat available
        A->>D: Insert signup and outbox job, store outcome, commit
        A-->>C: 201 Created
        W->>D: Claim pending outbox job
        Note over W: Send email and record delivery or retry
    else Event full
        A->>D: Record conflict outcome and commit
        A-->>C: 409 Conflict
    end
~~~

Serialize capacity-changing writes for a given event using its row lock. Under that lock, check for existing signup and remaining seats before inserting. Keep the transaction short and use the same lock order for cancellations and capacity edits. Scope idempotency keys by caller and operation, and reject reuse with a different payload. Store the result atomically with the reservation so a client retry after a lost response can recover it.

## 4. Know what fails and what to add next

| Situation | Decision |
| --- | --- |
| Worker crashes after sending but before marking a job done | Treat delivery as at least once. Give jobs stable IDs; use provider deduplication where available. Track old jobs and dead letters. |
| Traffic is mostly browsing | Cache public catalogs only once measurements justify it. Use a short TTL and invalidate on catalog updates. Don’t trust cached seat availability at write time. |
| One event gets slammed | Set bounded timeouts, observe lock wait and connection-pool saturation, and rate-limit requests per caller. Load-test the hot event, not only evenly distributed traffic. |
| Database or network is unavailable | Return a temporary error if possible; cap retries and use caller deadlines. Monitor error rate and keep backups with tested restores. |
| Users report missing confirmations | Correlate request IDs, signup IDs, and outbox job IDs. Watch signup latency and email queue age separately. Don’t log tokens or sensitive fields. |

**Practice:** Two clients compete for one seat and the winner’s phone drops off Wi-Fi just after commit. Explain why only one seat is taken and what the winner sees after retrying.

Further reading: [PostgreSQL row-level locks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS), [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html).

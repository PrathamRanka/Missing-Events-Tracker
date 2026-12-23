# Architecture | Proposed, not implemented

## Contract and topology
202 only after PostgreSQL commit, with synchronous_commit enabled; database itself is a dependency, not magic regional disaster recovery. No Redis in correctness path. If DB unavailable, reject with 503 so producer can retry; event acceptance depends on configured persistence and retention. PostgreSQL-backed delivery rows act as transactional work records (outbox equivalent); no dual-write-to-broker problem. Separate Node worker runtime for HTTP delivery. One region initially, TLS everywhere, no Kafka. 
```mermaid
flowchart TD
 P[Producer or adapter] -->|Authenticated JSON| W[Next.js web and API]
 U[Operator dashboard] --> W
 W -->|Atomic insert event and jobs| DB[(PostgreSQL)]
 DB -->|Committed| W
 W -. optional wake hint .-> T[Worker or scheduled tick]
 T -->|Claim and finalize transactions| DB
 T -->|HTTPS signed request| A[Order destination]
 T -->|HTTPS signed request| B[Analytics destination]
 T -->|HTTPS signed request| C[Built-in simulated receiver]
 C -->|Atomic fail-N counter| DB
```

## Ingestion and routing
Max 256 KiB raw JSON (including envelope), reject unsupported encodings/content type and non-object payload; limit depth 32, string IDs 1..200, event type 1..100, source slug 1..80. Read stream with byte limit before parse; validate Zod. API key authenticates project+source (never trust source from body alone); key hash lookup, constant-time verify, revoked keys rejected. Require external_event_id or Idempotency-Key (the latter becomes external ID namespaced separately). Canonical JSON hash of event_type+payload using stable canonicalization. Same source+external ID and same hash -> return existing event and original route count, 200; different hash -> 409. 
Transaction READ COMMITTED: lock project's config row FOR UPDATE (configuration writes use same lock; serializes quota and routing snapshot). Insert event ON CONFLICT DO NOTHING RETURNING id; if conflict, separate SELECT (new statement snapshot sees winner), compare hash. On new row check quota and increment project accepted count/bytes within transaction; resolve enabled sources/rules and all matching destinations including paused ones, deduplicate destination IDs, create generation 0 delivery per target with policy snapshot; no match accepted as explicitly unrouted (not success). Insert audit only for important user/config actions, timeline derived from rows. Cap routes at 10, reject configuration beyond. Commit then respond 202; if commit outcome unknown return 503 or connection loss, client repeats same key. Never enqueue separately as prerequisite. Wake worker after commit, bounded best-effort hint only. Snapshot matching uses exact source slug and exact event_type or '*' (no arbitrary expression). Changing routing never retroactively changes old jobs. Destination disable pauses new claims but preserves queued jobs; matching still records paused obligations. Resume uses existing due times. URL and destination identity immutable in P0; replace destination for new targets; existing jobs intentionally remain bound. Signing key rotation not MVP, no hard delete.
```mermaid
sequenceDiagram
 participant P as Producer
 participant A as API
 participant D as PostgreSQL
 participant W as Worker
 participant R as Receiver
 P->>A: POST event + idempotency identity
 A->>D: BEGIN; insert event + fan-out jobs
 D-->>A: COMMIT
 A-->>P: 202 accepted
 W->>D: Claim due delivery + running attempt
 D-->>W: lease token + attempt ID
 W->>R: POST signed envelope / stable idempotency key
 R-->>W: HTTP response or timeout
 W->>D: Finalize iff lease token current
 D-->>W: commit outcome and next due time
```

## Worker coordination and fairness
Defaults: global 20 active leases, per destination 2; max destinations 30/project (demo), start interval 200ms/destination (=5/s sustained), per call end-to-end timeout 5s, lease 30s, 5 total attempts per generation including initial. Worker polls 500ms when active, backs off to 2s idle; scheduled alternative drains bounded chunks. Use database clock for scheduling. No DB connection held during network request.
Claim transaction: acquire pg_advisory_xact_lock with fixed app-specific numeric key for exclusive short scheduling transaction (all worker claim/reap paths use same lock); count all processing rows, including expired until reaped. Respect global capacity. Pick enabled destinations with due jobs and active count below cap, rate gate next_start_at <= now; order by last_claim_at NULLS FIRST then stable ID. For each select oldest eligible due row (next_due_at,id) FOR UPDATE SKIP LOCKED, initially one per destination per round. Lock destination row before delivery row (configuration/replay/claim share order); re-check enabled, due, capacity. Set processing, token UUID, lease_until now+30s, increment attempts; insert running attempt with started_at and token; update destination last_claim_at and next_start_at; commit. Claim only as many as immediate execution slots; launch immediately. Advisory lock bounds concurrent claim transactions across replicas; not held during network or scheduler sleep. SKIP LOCKED provides an extra protection, not a fairness guarantee. Finalizers lock delivery only (never destination after delivery); reaper locks delivery only under scheduler lock. Destination pause takes effect at future claims; already claimed may complete. External overlap possible after lease expiry, cap applies to recorded active leases, not absolute external connection fencing.
Send JSON normalized envelope containing internal event ID, external ID, source, event_type, payload, received_at. Headers EventRelay-Event-Id, EventRelay-Delivery-Id, EventRelay-Attempt-Id, Idempotency-Key stable hash(event_id,destination_id), timestamp, HMAC-SHA256(timestamp+'.'+raw body) signature with destination secret. Attempt number is generation-local; stable key intentionally persists across replay. Receiver should atomically dedup with side effects. HTTP client no redirects, bounded DNS/connection/body time, validate SSRF at actual connection; read at most 2 KiB response snippet and discard by default external responses unless safe demo text; never forward inbound auth headers.
Finalize transaction with delivery row lock, verify token, processing, lease not expired; set attempt terminal outcome exactly once, update delivery state/due, clear token, commit. Stale finalizer drops outcome (log metadata only, never overwrite). Reaper marks expired running attempt unknown (may or may not have reached receiver), schedules retry if remaining or dead-letter; no decrement of attempt counter. Database outage after HTTP -> lease expiry unknown; if finalize commit uncertain, read attempt state before deciding. On SIGTERM stop claiming, drain up to 10s, unfinished lease expires. No automatic retry inside transport layer (one request per recorded attempt).

## Retry policy
2xx is success even if response capture truncated; full timeout applies through headers, then bounded body capture (if headers already 2xx and body fails, record body unavailable, still delivered). Retry 408, 425, 429, 5xx, DNS/connection/TLS failures except deliberate security rejection, timeout. Other 4xx, 3xx (no redirects), blocked URL -> terminal immediately. 429/503 Retry-After valid delta/date: max(backoff, min(hint, 1h)); cap backoff itself at 15m. After failed attempt n, delay uniform [0.5,1] * min(900s, 30s*2^(n-1)); explicit next_due_at committed. Demo policy only simulator: base 2s, max 10s, 3 attempts; visible label. No strict ordering; no infinite retries. Distinguish dead letter reasons exhausted/permanent/unknown last attempt. Terminal job has no due date. Disabled not a delivery state, shown as overlay with next attempt blocked. No scheduled retry counter advance while paused.
```mermaid
stateDiagram-v2
 [*] --> queued
 queued --> processing: claim
 retry_wait --> processing: due and claim
 processing --> delivered: 2xx + valid lease
 processing --> retry_wait: retryable / expired lease with budget
 processing --> dead_letter: permanent / budget exhausted
 delivered --> [*]
 dead_letter --> [*]
 note right of dead_letter: Replay creates NEW generation queued
```

## Replay consistency
Manual replay = new delivery generation referencing same event/destination, predecessor terminal unchanged; only latest dead-letter eligible (including permanent failures after operator fixes receiver; blocked URLs cannot be retried until safe, immutable URL might require new routing P2). Auto retry = new attempt on same generation. Use stable consumer idempotency key across generations, distinct attempt and delivery IDs. Replay creates new retry budget and uses original policy unless explicitly overridden in future. Do not replay delivered jobs in P0/P1. Pause respected; preview flags paused as ineligible. One active generation per event/dest enforced by partial unique index, predecessor unique. All manual replay uses replay batch size 1 with idempotency key, bulk uses same machinery. Preview builds exact candidate snapshot (max 500 items), persists item predecessor IDs; confirm with batch ID within 10 min, lock batch first then destinations in sorted order then prior job rows in sorted order, revalidate latest dead-letter/enablement; insert new jobs, record skipped reasons, and update batch status atomically. Avoid lock cycles with scheduler (no scheduler lock needed by replay); retry transaction on SQLSTATE 40001/40P01 within bounded limit. Repeated confirm returns existing results; duplicate preview with same key+same normalized selection returns existing; differing input 409. Progress computed by joins rather than increment counters; no double-count. 
```mermaid
flowchart LR
 F[Failed destination] --> I[Inspect attempts]
 I --> P[Preview exact eligible failed jobs]
 P --> C{Confirm and revalidate}
 C -->|Eligible| Q[New generation queued]
 C -->|Changed/disabled| S[Skipped with reason]
 Q --> W[Normal worker path]
 W --> X{Outcome}
 X -->|2xx| R[Recovered]
 X -->|Exhausted| D[Needs attention]
```

## Crash and failure analysis
| Scenario | Durable state / next action | Loss or duplicate? |
|---|---|---|
| A crash before commit | transaction rolls back (event and fan-out); client retries | unaccepted event can be lost if client never retries, no acknowledged loss |
| B commit before response | event/jobs committed; duplicate ingest finds same ID | no duplicate jobs; response uncertain |
| C worker crash after claim | running attempt and token; reaper marks unknown and retries budget | not lost; delivery may never actually have been sent; consumes attempt |
| D receiver processed then worker dies | same as C, outcome unknowable | duplicate HTTP/side effect possible; stable receiver key |
| E 500 | outcome, latency, capped response, next_due in transaction | retry then terminal or success; receiver may have committed before 500 |
| F no response | timeout or abandoned lease; bounded capacity, retry/backoff | outcome unknown, duplicates possible |
| G two workers | serialized short claim transactions plus row lock and current token | no concurrent valid claims; expired executor may still send |
| H prolonged outage | dead-letter with payload/attempt history preserved | no delivery promise; operator replays after repair |
| DB outage before ACK | no success response; commit may be uncertain | retry same key |
| DB outage after ACK | jobs persistent, worker stalls until DB available | no loss unless underlying DB durability fails |
| Destination disabled during HTTP | active attempt allowed to finish; no further claims | paused backlog visible |
| Worker wake notification lost | scheduled/continuous scan discovers committed jobs | delay not loss |

## Deployment
```mermaid
flowchart LR
 O[Browser and event producers] --> V[Vercel Next.js Node runtime]
 V --> S[(Supabase Postgres)]
 V -. best effort wake .-> T[Trigger.dev bounded tick]
 T --> S
 T -->|HTTPS| V
 T --> X[Approved external receivers]
 L[Local Node or paid Render worker alternative] --> S
```
Primary zero-cost demo: Vercel Hobby if permitted for personal noncommercial take-home; Supabase Free DB, external Trigger.dev scheduled ticks every 5 min plus bounded best-effort trigger on ingest and simulator recovery; same worker core in apps/worker. Scheduled task retries disabled at platform level for tick; database owns per-job retry; overlapping ticks safe. One reusable tick drains up to 20s, stops claiming with <6s remaining, waits for in-flight jobs, then exits; if backlog remains best-effort chain tick with cap (e.g. 5) or next schedule. Budget and quota expiry pauses delivery but data retained. Retry due means earliest eligible timestamp, not precise execution SLA. With 5-min fallback, a lost wake hint can delay by schedule + platform lag; demo uses continuous local runner against local DB or paid worker for seconds-level guarantee. Do NOT rely on free Render sleeping service, Vercel request lifecycle or Vercel Hobby cron to keep worker alive. 
Alternative: paid Render Starter worker ~$7/month, continuous poll; Supabase Free may pause with sufficiently low activity and lacks production backup guarantee; paid Supabase from $25/month when genuine production reliability required. Vercel paid if needed; no claim always-on free SLA.
Config: pooled DATABASE_URL for web/worker; direct or session connection for migration; PROJECT_ID, session secret, bootstrap admin password hash, APP_URL, key encryption key, Trigger.dev credentials (if used). Secrets never in NEXT_PUBLIC. Separate staging/test DB and demo environment. Health: API DB connectivity, worker last successful tick heartbeat stored in singleton/project, oldest due age, active lease count, DB error status. Banner stale when heartbeat older than two expected tick intervals. No liveness probe that claims delivery.

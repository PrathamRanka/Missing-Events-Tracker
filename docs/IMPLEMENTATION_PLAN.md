# 10–12 hour implementation plan (after approval)
Time estimates aggressive for one experienced developer using AI assistance; 11h plan + 1h buffer, not guarantee. No application code yet. Work in thin vertical slices; prioritize P0 safety over breadth.

| Phase | Time | Dependencies | Deliverable / acceptance gate |
|---|---:|---|---|
| 0 Setup | 0.5h | approved HLD | pnpm workspace, strict TS, Next.js, Node worker, local Postgres via Docker Compose, env example; migration runs cleanly |
| 1 Durable ingest | 1.5h | 0 | schema, seeds, auth, capped JSON & dedup, routing transaction, basic routes; concurrent identical keys and rollback/commit-ACK tests pass |
| 2 Delivery core | 2h | 1 | claim lock/leases/reaper, policy, signed SSRF-safe HTTP transport, per-dest limits; two workers, crash and stale finalization tests |
| 3 Playground | 1h | 2 | real receiver, fail-N counter, sample sender; 100 events and isolation visible via API |
| 4 Event UI | 1.5h | 3 | Overview, explorer, detail timeline, destination list/config, simulator UI; show live data and failed/unknown states |
| 5 Manual recovery | 0.75h | 4 | new generation + history; repeated replay idempotency and recovery tested |
| 6 Deployment + security gate | 1.25h | 5 | session/key scopes, SSRF verification or external allowlist, Vercel/DB/worker tick deployment, CI; actual hosted roundtrip and cold/wake checks |
| 7 P1 preview + bulk | 1h | 6 | snapshot/confirm, skipped rows, progress; concurrent confirms and partial failure tests |
| 8 QA + demo | 1.5h | all completed | load script, Playwright smoke, crash demonstration, docs and demo narrative; no fake metrics |
| Buffer | 1h | | deployment or reliability debugging |
Total 12h. If phase 2 or deployment slips, cut activity page, full settings, advanced filters, richer bulk progress first. If bulk is explicitly graded core, reserve phase 7 by simplifying destination UI and summary. Keep minimal bulk preview if time allows; disclose limitations rather than claim complete. Never cut core persistence, auth, SSRF protection, crash consistency, simulator or attempt history.

## Repository layout
```text
The-Missing-Events/
  README.md
  package.json                  # pnpm scripts (future)
  pnpm-workspace.yaml
  .env.example                  # names only; no credentials
  compose.yaml                  # local postgres, web, worker
  .github/workflows/ci.yml
  apps/
    web/
      app/
        layout.tsx              # root, typography and providers
        login/page.tsx
        (dashboard)/
          layout.tsx            # session gate, shell
          overview/page.tsx
          events/page.tsx
          events/[id]/page.tsx
          destinations/page.tsx
          destinations/[id]/page.tsx
          playground/page.tsx
          recovery/page.tsx
          activity/page.tsx     # P1
          settings/page.tsx
        api/v1/
          auth/{login,logout}/route.ts
          events/route.ts
          events/[id]/route.ts
          deliveries/route.ts
          deliveries/[id]/{attempts,replay}/route.ts
          destinations/route.ts
          destinations/[id]/route.ts
          destinations/[id]/test/route.ts
          sources/route.ts
          routing-rules/route.ts
          routing-rules/[id]/route.ts
          replays/preview/route.ts
          replays/[id]/route.ts
          replays/[id]/confirm/route.ts
          summary/route.ts
          activity/route.ts
          playground/send/route.ts
          playground/receivers/[id]/route.ts
          settings/route.ts
          keys/route.ts
          keys/[id]/route.ts
        api/simulator/[id]/route.ts
      components/
        ui/                     # customized shadcn primitives
        shell/                  # sidebar, header, project, stale banner
        status-pill.tsx
        json-viewer.tsx
        data-table.tsx
      features/
        events/                 # filters, list, details, attempt timeline
        destinations/           # form, rule editor, health
        playground/             # templates, receiver editor, send results
        recovery/              # selection, preview, batch progress
        overview/              # summary strip + real metrics
        settings/              # keys/default policy
        activity/              # P1 list
      hooks/use-live-query.ts
      lib/api.ts                # typed fetch wrapper, common errors
      lib/session.ts            # session cookie + login
      lib/http.ts               # origin, byte limit, response mapper
      lib/query-client.ts       # query config
    worker/
      src/index.ts              # continuous poll loop, signal handling
      src/tick.ts               # bounded drain function
      src/trigger/scheduled.ts  # provider adapter, not retry logic
      src/transport.ts          # signed HTTP + DNS/IP pinning + limits
      src/health.ts             # heartbeat
  packages/
    database/
      migrations/001_initial.sql
      src/pool.ts               # pg pool, transaction helper
      src/{events,deliveries,destinations,replay,queries}.ts
      src/seed.ts
    core/
      src/ingest.ts             # transaction orchestration
      src/routing.ts            # exact matching
      src/claim.ts              # locking, scheduling
      src/retry.ts              # pure classify + jitter/backoff
      src/finalize.ts           # token-CAS + reaper
      src/replay.ts             # snapshot + transactional confirmation
      src/simulator.ts          # atomic receiver behaviour
      src/auth.ts               # source keys and signing verification
      src/security.ts           # canonical hash, safe URL, crypto
      src/errors.ts             # domain errors
    schemas/src/index.ts       # Zod + inferred strict TS contract
    shared/src/index.ts        # enum helpers, constants
    config/src/env.ts          # Zod validated environment
  tests/
    unit/                      # Vitest policy and schemas
    integration/               # real Postgres tests, actual local HTTP
    e2e/                       # Playwright
    load/                      # Node script, unique events and timestamps
  docs/
    PRODUCT.md
    ARCHITECTURE.md
    API.md
    DATABASE.md
    DESIGN.md
    IMPLEMENTATION_PLAN.md
    DECISIONS.md
  ai/
    PROMPTS.md                 # future capture of AI usage
    sessions/                  # sanitized prompts; no secrets
    paxel-report.pdf           # only if assignment requires; not produced now
```
Routes are thin auth/validation/service callers; no worker execution in web routes. SQL repositories accept transaction client, never hidden separate transactions. Shared schema types and DTOs inferred, no hand-drift; backend owns all retry/state/metrics. Keep only needed packages; prefer direct pg over ORM complexity for lock queries. State: URL filters, local selection/form state, TanStack Query for server data, no Redux. No separate generic abstractions. 
## Test strategy
Vitest unit: canonical JSON hash object order and conflict, byte/depth validation, matching/dedup multiple rules, retryable status/Retry-After/jitter bounds, 1 initial + 4 retry max, status aggregate, stable signature/idempotency key, IP classification IPv4/IPv6/mapped/redirect checks.
Integration real Postgres 16 (Compose/testcontainers), independent database/schema per suite; controllable injected clock/random where safe, real DB time for leases (short test policy); local HTTP receiver with test-only network allowlist distinct from production. Assertions:
1. Inject failure between event INSERT and jobs -> rollback, never 202. Kill web after commit before response, resend same key -> same ID, complete fanout.
2. Concurrent identical external keys -> one event; altered hash 409; same ID different source allowed; tenant isolation.
3. 100 unique events in 10 seconds via concurrent HTTP script; measure accepted IDs against committed event IDs, exactly expected fanout; test not yet executed.
4. 3 routes, one returns 500/timeout, others 2xx; verify healthy attempts complete while slow endpoint limited to 2; with 20 global slots and >=2 healthy routes no single endpoint starvation.
5. Fail-first-2 -> observed HTTP failures then success; compare next_due_at bounds, no claim early.
6. Exhaust retries exactly max attempts, terminal reason and no due; permanent 400 no retries. 429 Retry-After bounded. Paused queues resume and no attempts counted while paused.
7. Kill worker after claim; expire lease; reaper unknown and retry; kill after receiver counts success before finalize; verify duplicate HTTP, receiver stable key; stale token cannot overwrite new result.
8. Two independent workers race claims; no same active job token or cap violation. Exercise config/claim pause race.
9. Manual replay new generation preserves previous history; retry same idempotency key, concurrent replay same predecessor no duplicate generation.
10. Bulk snapshot, changed destination enabled state, double confirmation, partial receiver failure; batch progress calculated correctly.
11. Oversize streaming, malformed JSON, unauthorized and cross-project retrieval, forged simulator signature, response excerpt cap, unsafe URL and redirect; no raw credentials in logs.
12. Restart/deploy with pending jobs; worker heartbeat stale then healthy; DB unavailable 503; no fake accepted count.
E2E Playwright: login, route config, real send, see attempts, set failure, recovery action, inspect old/new generation, keyboard dialog, empty/error states, mobile. CI GitHub Actions lint/typecheck/Vitest plus integration on PostgreSQL service, Playwright smoke after build, no external paid accounts required. CI red blocks demo. Load test report p50/p95 ingestion latency, accepted/rejected, exact persisted reconciliation, delivery lag, attempts/outcomes, capacity CPU/DB; benchmark environment and config explicit. 
## Scaling estimate (not measured)
Assume fanout 3, mean 200ms successful HTTP latency, global 20 concurrent => ideal 100 attempts/s; per endpoint cap 2 and 5 starts/s means <=5 attempts/s per endpoint (slow 5s => <=0.4/s). 100/10s = 10 events/s => 30 deliveries/s; 3 same endpoints cap aggregate 15/s, so backlog grows during burst but ingestion remains independent; drain at least ~20s for 300 if no failures. 1000/min = 16.7/s events => 50 deliveries/s sustained; with many dests spread, global capacity adequate theoretically; with only 3 destinations backlog grows continuously. 100k/day = 1.16/s avg events, 3.5/s deliveries; burst/retention dominate. 100x initial burst 1k events/s, 3k deliveries/s, exceeds MVP DB/worker. First bottleneck likely receiver/rate caps, then payload disk and attempt writes/connection saturation; measure. 
Upgrade: tune per-dest limits only with consent; increase worker count and global slots while DB permits; connection pool small (web max 2 per instance, worker max 5), cap serverless concurrency; queue delay oldest due metrics, per-tenant quotas + fair rotation if many projects; handle poison via permanent failures and cap retries. Advisory scheduler lock serializes brief claim transactions; benchmark lock waits, shard claim coordination by destination/tenant and use slot rows or scheduler partitions when contention appears. Add durable outbox wakeup broker only when proven needed; PostgreSQL remains ledger. Batch claims/finalization carefully, archive history, read replica for analytics, partition attempts, production backups and restore; rate limit ingress before committing when capacity budget exceeded, never delete accepted backlog silently. No Kafka/K8s until throughput/operations demand.

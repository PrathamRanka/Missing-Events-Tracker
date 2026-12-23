# Architecture decisions and independent HLD review
Status: proposed, awaiting owner approval. Research checked 23 Dec 2026. Costs USD/month indicative, not SLA or guaranteed quotas. 
## Hosting and infrastructure matrix
| Option | Current documented limits and caveats | Decision |
|---|---|---|
| Supabase Free | 500 MB DB, 2 active projects, low-activity pause after ~7 days retaining data, Nano 60 direct/200 pooler clients; 5 GB egress; external DB transactions supported via Supavisor | preferred hosted demo DB, pooled connections for web/worker, direct/session for migrations; shared compute & no production SLA |
| Neon Free | 1 GB/project, 100 CU-hours/project/month, scale-to-zero after 5 min default; pooler accepts up to 10k clients (not backend concurrency); continuous 0.25 CU for 720h = 180 CU-hours if that size is selected, above free compute | good alternative for sparse workloads; continuous polling can consume quotas; direct limit depends on compute |
| Vercel Hobby | function runtime bounded; current published Hobby max duration 300s; legacy cron daily, newer Schedules Hobby 15min minimum cadence; 100 projects? not relevant; usage limits & personal noncommercial eligibility | web/short APIs only, not always-on worker; verify eligibility and quota |
| Cloudflare Workers Free | 100k requests/day, 10ms CPU, 50 subrequests, 6 simultaneous outgoing connections, 5 cron triggers; cron CPU 10ms | not primary Node deployment; runtime/DB client and egress safety complexity |
| Cloudflare Queues Free | 10k operations/day (write/read/delete), 24h retention, 128KB max message; use IDs not payload, retries and duplicates possible | useful future wake hints but dual-write requires outbox; not durable source of truth |
| Render Free | web sleeps after 15 min idle, wakes on inbound requests, ephemeral local disk; free Postgres expires after 30 days per docs | free web not reliable polling worker; paid Starter worker ~$7/month |
| Upstash Redis Free | 250 MB, 10 GB bandwidth, 10k commands/sec; verify account monthly quota before using, polling consumes commands | optional rate-limit cache later; no durable jobs/locks |
| Inngest Free | 50k executions/month, 5 concurrent steps, 30-day runs; pauses execution when quota reached; separate host limits apply | possible scheduled tick host, step accounting makes 1-minute cadence expensive, not primary |
| Trigger.dev Free | $5 credits/month, 20 concurrent runs, 10 schedules, 1-day log/query retention; invocation $0.000025 + machine time | preferred free bounded scheduled task adapter; keep DB retries and traces independent |
| GitHub Actions | CI on hosted or local runners subject to account limits; no uptime use | CI only |
| Sentry | optional exception monitoring, quotas vary, scrub payloads/keys; not needed for demo | defer |
| Resend | not required; no email alert in core journey | defer |
Other service free credits/time-limited trials are not a reliable operational dependency; no need to introduce additional vendor.
Cost illustration: 5-min scheduled ticks = ~8640 runs/month; using small-1x ($0.0000338/s) at 1s idle avg, invocation + compute ~$0.51/month; at 20s average ~$6.06/month before immediate wakes, exceeds $5 credit. Estimate not guarantee, measure actual billed runtime, quota, account eligibility. Best effort on ingest; schedule is recovery net. Continuous demo runner local costs $0 incremental with existing hardware (not hosted SLA). Paid alternative ~$7 worker plus free DB/web subject to their limits; genuine always-on production requires non-pausing DB, backups, monitoring and paid plans as appropriate; Supabase Pro from $25/mo plus worker => ~$32/mo excluding web, egress, taxes. Verify actual pricing and usage before provision. 
Sources:
- https://supabase.com/pricing ; https://supabase.com/kb/troubleshooting/how-to-change-max-database-connections-_BQ8P5 ; https://supabase.com/kb/faqs/platform/free-project-pausing
- https://neon.com/docs/introduction/plans ; https://neon.com/docs/connect/connection-pooling ; https://neon.com/docs/connect/connection-latency
- https://vercel.com/docs/plans/hobby ; https://vercel.com/changelog/cron-jobs-now-support-100-per-project-on-every-plan ; https://examples.vercel.com/docs/schedules/limits
- https://render.com/docs/free ; https://render.com/pricing
- https://developers.cloudflare.com/workers/platform/limits/ ; https://developers.cloudflare.com/queues/platform/limits/ ; https://developers.cloudflare.com/changelog/post/2026-02-04-queues-free-plan/
- https://upstash.com/docs/redis/overall/billing
- https://www.inngest.com/pricing ; https://www.inngest.com/docs/durable-execution/limits
- https://trigger.dev/pricing/ ; https://trigger.dev/product/scheduled-tasks
- https://www.postgresql.org/docs/current/sql-select.html

## ADRs
1. **PostgreSQL event and job ledger.** Alternatives Redis/BullMQ, Cloudflare Queues, broker. Atomic fanout in same commit avoids split-brain dual write; trade-off polling and DB coupling. Delivery table is transactional outbox-like work log; separate outbox unnecessary unless sending durable external messages.
2. **Separate worker core with scheduling adapter.** Node process ideal; free Trigger.dev schedule only wakes bounded tick; no managed per-delivery retries. Trade-off lag under lost wake, quotas. Paid or local continuous execution verifies lower latency. No Vercel always-on functions.
3. **Independent destination state + immutable generations.** Alternative single event status or resetting failed delivery. Preserve last known terminal history, unique active generation. Derived event summary from latest generations; no materialized counters to drift.
4. **Short DB-wide scheduling lock + row leases.** Alternatives unbounded SKIP LOCKED, Redis lock, per-destination slot table. Transaction lock serializes capacity checks and fairness; horizontal scaling bounded by lock, acceptable at initial traffic. Token fences DB finalization, not remote HTTP. No network within transaction.
5. **Stable source and receiver idempotency.** Alternatives dedup by body or global external ID; both wrong. Scope keys by project/source/namespace, reject same-ID hash conflict; stable event+dest for replay. HTTP inherently ambiguous.
6. **Operator recovery preview over provider reconciliation.** Evidence-based impact, selected dead letters only; tangible demo. Not globally unique; reconciliation deferred.
7. **Security-first minimal SaaS.** Single admin/project seeded, source keys, strict tenant checks, immutable destinations, no arbitrary redirects/headers. No multitenant signup/IP allowlist self-service unless fully secured.
8. **No Redis, Kafka, K8s initially.** Avoid infrastructure that adds no correctness. Optional Redis later for distributed rate limits, external broker via outbox for wake/throughput.
9. **Normalized ingestion, not raw provider API.** Native provider verification needs separate raw body adapters, secret management and exact event formats. Label playground sample data; explicitly don't imply direct Stripe integration.
10. **Observability derived from committed data.** Audit config/replay actions, derive attempt activity and counts; avoid redundant event stream/counter drift. Retention and archival out of scope except explicit demo limits.

## Security boundary and launch gates
- Source key per source, random high-entropy secret shown once, hash at rest, prefix public, TLS, revoke. Session admin password stored argon2id/scrypt hash; session project scope, HMAC signature, expiry 8h, HttpOnly/Secure/SameSite, Origin checks for mutations. Login brute force protection (managed rate limit or database throttle; must verify). No public signup. Never use service role key in browser; least privilege, separate migration role, project ID from identity, composite FK and access integration tests.
- Outbound SSRF critical: HTTPS only, no URL userinfo/fragment, normalized host, disallow non-443 ports P0, IP literals, localhost, private/reserved/link-local/loopback/multicast/CGNAT and IPv4-mapped IPv6; resolve all A/AAAA, reject any disallowed address, validate again at actual connection by pinned custom Node DNS lookup; TLS hostname verification stays original host; disable proxy env and redirects; bound DNS+connect+headers/body timeout; safe port & credential handling. Never rely on URL regex alone. If pinned transport not verified in deployed runtime, restrict external to operator-controlled preapproved hosts AND pin/validate (or disable external delivery in public demo; local test-only explicit allowlist). Simulator URL constructed from trusted APP_URL, exact path, same safe public host validation, signed request. Do not allow user-supplied simulator URL.
- HMAC scheme binds timestamp and exact raw bytes; constant-time verification, reject stale signatures; receiver verifies event/destination IDs and stable idempotency key. Simulator additionally validate attempt belongs to target/current active lease; atomic counter increments per actual valid HTTP; no outward payload echo. Signing key encryption authenticated with project/dest IDs as AAD; rotation P2. 
- Payload may contain PII/payment data: only synthetic demo advised; no logging bodies, auth headers, signing secret, raw query strings; reject URLs with query strings in MVP to avoid storing secrets. External response excerpt off by default; simulator response safe allowlisted JSON; any explicit future capture consent and redaction. Escape all UI content, no HTML rendering. No sensitive data in Sentry. TLS and managed disk encryption caveats; retention/access policy must be agreed for production. 
- Max 256KiB raw body, depth, fanout, per-dest rate, global slots, preview cap, timeout, bounded response. No unlimited batch or queue. Demo quota hard cap before ACK as described in correction below. No automatic deletion of accepted data. 
- Observability: structured request ID, project/event/delivery/attempt IDs, timings and codes; no secrets, heartbeat age and oldest due alerts in UI. Threats: unauthorized ingestion, tenant leakage, replay amplification, SSRF, secret disclosure, DoS, key abuse. Security tests are acceptance gates, not claims of certification.

## Independent HLD review (desk review, not executed)
| Original approach | Discovered issue | Correction now required | Residual risk |
|---|---|---|---|
| Commit event then push queue | crash gap loses job | one atomic insert event + delivery rows | database durability/backup |
| SELECT SKIP LOCKED only | per-dest/global capacity races across workers | short transaction advisory lock, destination row recheck, count active leases; no HTTP in transaction | serialized claims may bottleneck |
| Worker marks success after network | expired worker may overwrite newer status | token CAS, lease expiry check; unknown attempt on crash | external duplicate unavoidable |
| Retry resets same job | erases attempts, concurrent replay | new generation, predecessor unique and partial active index, strict latest terminal | receivers may not dedup |
| Only count failed jobs in preview | stale filters, replay active/delivered, misleading recovery | persisted bounded snapshot, revalidate in confirm, skipped reasons, separate ambiguous and pending | selection becomes stale |
| Vercel/background loop or sleeping free worker | silently stalls retries | bounded external scheduled tick + best effort wake; display heartbeats; continuous local/paid option | free quota and lag |
| Store body snippets always | secrets/PII | external excerpts disabled by default; raw body access session only | sensitive input still stored |
| User URL check once | DNS rebinding/redirect SSRF | pinned validated addresses at connection, no redirects, exact trusted simulator | deployed transport needs verification |
| Broad "missing events" claim | cannot detect unreceived events or prove effects | scope accepted ledger, no exactly-once, label unverified business outcome | upstream events missing |
| Global 100-event benchmark | conflates ingestion vs delivery rates | separate accepted reconciliation and drain time; measure both | service quotas |
| Playground batch retry key | derived per-index keys alone allow changing count and silently extending run | use persistent idempotent playground run record below; internal manual test route same run | operation storage |
| Demo quota vague | simultaneous requests can overshoot, free DB fills | project row serialized ingest cap + transactionally updated bytes/count, reject 429/503 before acceptance | storage overhead not exact; monitor |
| Many full pages in 12h | likely schedule exceeds time | thin P0, cut decorative and P2, P1 only after gates | incomplete advanced pages |
| Duplicate failure attempt counted as no-send | crash may precede HTTP and exhaust budget | count claim reservations, unknown reason exposed, manual replay after budget exhaustion | may dead-letter without actual send |
| Pause semantics unclear | disable could hide obligations | preserve route jobs to paused destination; stop future claims, active may finish | queue accumulates |
| Config lock ordering | replay/config/claim cycle | config project then destination, replay batch then sorted destination then delivery; claim scheduler then destination then delivery; reaper delivery only; no path takes project after destination | deadlocks from new code; test |

### Corrections binding on other documents
- Quota: use projects.accepted_event_count bigint default 0 and accepted_payload_bytes bigint default 0; ingestion takes project FOR UPDATE, checks duplicate identity BEFORE quota, then new event max 10k and aggregate raw-envelope 100 MiB, update counters in same transaction. Monitor actual DB size and stop new accepts before 400MB via operational gate, including attempt overhead; quota reject 429 with code PROJECT_CAPACITY (no auto retry hint if requires action). No deletion in MVP.
- Playground idempotency table: project scoped operation keyed on request key + purpose, immutable canonical request hash, returns persisted run identity, no tenant scope from body. Transaction create/check run before event fanout; unique generated identities per index; partial acceptance safe, repeat returns previously accepted + retries rejected. Store no duplicate payload; use hash only. Single destination test uses same mechanism with reserved source, explicit target, audit.
- Latest generation selection inside replay under predecessor row lock and destination lock, unique predecessor prevents second child even if first finishes before second confirmation. Existing same operation returns its result before new eligibility validation.
- Finalize success based on actual HTTP 2xx headers even if response body unavailable, not fake consumer business acknowledgement. Unknown after lease expiry is never retroactively changed. 
- Strict free hosted deployment readiness check: confirm scheduled tick actually fires after all web traffic stops, platform runtime and quota behavior, signed real receiver HTTP, database persistence across restarts; if not verified, deliver continuous local demo plus clearly disclose hosting gap.
- Implementation roadmap may defer full bulk UX, but core bulk API/preview is preferred since assignment requirements include bulk replay; narrow scope to selected <=500 failed deliveries.

## Remaining risk / approval decisions
Three riskiest assumptions: (1) free hosting schedule and quotas suffice for judge demo; (2) receiver honors stable idempotency key, so ambiguous HTTP outcomes don't duplicate side effects; (3) developer can finish safe outbound transport and verified concurrency/recovery within 12h. 
Key tradeoff: PostgreSQL consistency and simple operations versus tight scheduler latency and very high throughput; choose correct persistence over speed and complexity.
Approve: product name, PostgreSQL-only queue, Supabase vs Neon, free scheduled latency vs paid continuous worker, normalized-only ingestion scope, replay only failed latest generations with stable idempotency, demo retention/quota, safe external endpoint policy, and P0/P1 cuts. No code until explicit approval.

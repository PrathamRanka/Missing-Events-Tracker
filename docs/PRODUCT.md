# EventRelay — Product blueprint
**The Missing Events | HLD proposal | 23 December 2026 | Approval required**

## Problem and promise
When Riya's order service goes offline, payments, orders and deployment notifications may be missed or retried inconsistently. EventRelay sits in front of consumers: it durably accepts an envelope, independently delivers to each matching destination, records outcomes, and makes recovery auditable. It cannot recover events never received; producer retries and later provider reconciliation are separate concerns. A receiver's 2xx means HTTP acknowledgement, not verified business completion. No exactly-once or strict-order guarantee.

## Identity and positioning
Working title: EventRelay (not trademark/domain checked); alternatives EventLedger, RelayOps. Positioning: "Know what arrived. Know where it went. Recover what failed." Serious infrastructure, not a webhook inspector. Target: developer/technical store operator, one project in MVP, project-scoped model for future customers. 
North-star flow: configure source and destination -> ingest -> inspect fan-out -> intermittent failure -> automatic retry -> recover exhausted deliveries -> verify outcome. Secondary flow: run real failure test without hosting receiver.
Success criteria: every 202 has committed event and intended jobs; duplicate request returns same event; 100 accepted events within ten seconds under specified test setup; healthy endpoint succeeds while another fails; restart recovers leases; replay preserves history. These are acceptance tests, not measured performance claims.

## Differentiator: Recovery Preview
Select a destination and time interval; show distinct affected events, pending/retrying (not eligible for another concurrent job), dead-lettered latest generations, disabled targets, known successes, ambiguous attempts (receiver might have processed), count eligible to replay and estimated workload at configured rate. Preview persists exact candidate IDs, expires in 10 minutes, reconfirms eligibility atomically; show skipped reasons rather than claiming recovery. After confirmation show queued/running/recovered/still failed/skipped counts and link to attempts. No AI required. Cannot infer which customers actually lost orders from arbitrary payload; display event/payment refs only if supplied. Estimate is lower bound not ETA: ceil(eligible/max starts per second), excludes failures and overhead. Use same idempotency key across retry/replay; warn that receivers ignoring it may duplicate business effects.
Alternatives: automated provider reconciliation (stronger missing-before-ingestion coverage but provider authentication, pagination, history windows and reconciliation correctness exceed time); circuit breaker (excellent scale feature, but per-destination limits/backoff cover MVP); event lineage graph (visual but weaker actionability). Recovery Preview is an operator decision feature tied to measurable truth, not claimed market novelty. Convoy already documents retry previews; our distinction is the explicit impact breakdown + ambiguity + real fault demonstration, not inventing replay.

## Feature matrix
P0 durable normalized ingestion API, three seeded source identities, source keys, fan-out, destination CRUD-lite + pause, retries/dead-letter, attempt history, simulator, manual replay of latest terminal failure, dashboard, authentication, safety gates, load and crash tests.
P1 bounded bulk replay/preview, richer filters, activity view and metrics, configurable settings. Aim for P1 within time only after P0 tests.
P2 provider-specific raw signature adapters, external reconciliation, routing transformations, custom auth types, alerting, circuit breaker, metrics export, archived payloads, organization/member management, billing. Cut all P2. Do not fake functionality.
P0 uses normalized payloads from an API client/adapter; sample Stripe/Shopify/GitHub events are simulations, not verified native provider integrations. A real provider integration needs raw-body signing adapter upstream or a later verified connector.

## Competitive research (public sources checked 23 Dec 2026)
Evidence-limited comparisons: not specified means not verified, not absent.

| Product | Ingest / routing | Retry / guarantees | Visibility / replay / isolation | Lesson |
|---|---|---|---|---|
| Svix | Sending platform, event types/channels and endpoints | Exponential retry schedule; receiver duplicates possible | Delivery info, endpoint controls, throttling, recovery tooling documented; exact replay semantics not evaluated | Stable event identity, delivery schedule, clear endpoint controls |
| Hookdeck | Async gateway; sources/connections/destinations with filters, transformations, dedup | Queued per connection, up to 50 automatic retries | Event/attempt history, manual retry; independent connection records | Stage separation, inspect ignored vs failed |
| Convoy | Incoming/outgoing webhook gateway, subscriptions and filtered routing | Configurable fixed/exponential retry | Per-endpoint delivery attempts, circuit breaker, rate limits, retry preview | Shared data model, isolation, safe batch retry |
| ngrok | Connectivity/gateway for local webhook receiving; signature policies | Not establishing durable delivery/retry semantics here | Real requests and responses inspectable, request replay; local replay bypasses upstream endpoint policies | Real playground + inspection; do not confuse debugging with durable delivery |
| Stripe | Producer sends events to HTTPS endpoints | Live delivery retries for up to three days, duplicates and non-guaranteed ordering documented | Manual resend and delivery diagnostics; provider-specific scope | Dedup by source event ID, acknowledge after commit, no ordering assumption |
| Inngest | Event-triggered durable workflows | Step retries, execution recovery; external side effects still ambiguous | Step trace and keyed concurrency; replay semantics not evaluated | Bound concurrency but own delivery engine |
| Trigger.dev | Scheduled/queued durable tasks | Managed retries/waits, checkpointing | Run tracing and queues; webhook routing not evaluated | Use only as bounded worker wakeup host if necessary |

Sources:
- https://docs.svix.com/introduction and https://docs.svix.com/retries
- https://hookdeck.com/docs and https://hookdeck.com/docs/events
- https://www.getconvoy.io/core-gateway and https://www.getconvoy.io/blog/how-to-self-host-convoy
- https://www.getconvoy.io/changelog/webhook-reliability-retention-history-and-security-fixes
- https://ngrok.com/docs/share-localhost/webhooks and https://ngrok.com/docs/gateway/agent/web-inspection-interface
- https://docs.stripe.com/webhooks
- https://www.inngest.com/docs/durable-execution/guides-and-advanced/error-handling and https://www.inngest.com/docs/functions/concurrency
- https://trigger.dev/docs/introduction and https://trigger.dev/pricing/

## Demo script
Login, choose seeded order and analytics receivers. Set order success, analytics fail-first-2. Send 100 unique sample events via real API (bounded parallel clients); show accepted count reconciled against database, healthy deliveries proceeding, analytics retrying. Change analytics to always fail, use clearly labelled short demo retry profile for a small subset, wait for dead letters. Switch receiver to success, preview and replay selected failures. Show original attempt history and new generation. Stop worker with a claimed job (local crash test), restart and inspect lease-expired unknown attempt. Never claim business data fixed without receiver evidence.

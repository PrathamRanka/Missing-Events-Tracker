# API contract v1 (proposal)
Base /api/v1. JSON requests/responses except simulated receiver. ISO UTC timestamps, UUID IDs. Dashboard auth HttpOnly Secure SameSite=Lax session signed using secret; bootstrap one password-hashed operator/project, login rate limited; authorize project from session not body/query. Browser mutation requires same-origin Origin and session (CSRF protection); no permissive CORS. Source API Bearer key scoped to one enabled source. Session and source API keys not interchangeable. Project access denied as 404 for inaccessible IDs. Worker DB role internal, no public claim/finalize endpoint. 
All responses use direct object except lists {items,next_cursor}; errors {error:{code,message,request_id,details?}}; no stack/secret. 400 malformed JSON/invalid cursor, 401 no/invalid auth, 403 insufficient scope/CSRF, 404 missing or inaccessible, 409 conflicts, 413 raw bytes exceeded, 415 non-JSON/unsupported encoding, 422 schema/invalid config, 429 rate/quota (Retry-After where temporary), 503 DB unavailable/unknown commit. 500 unexpected. GET no-store, no mutation. POST/PATCH validate with Zod strict objects; unknown fields rejected except arbitrary payload. Idempotency-Key required on ingestion if no external ID; required for replay/preview and playground send, same key+different request 409. Configuration changes PATCH set explicit values, repeated same values safe; create rules/dests use unique constraints and 409 for repeated create (GET to resolve). Max body 256 KiB including envelope. Rate limit public ingress target 30/s/source burst 100 (optional Upstash; P0 rely on managed ingress limits and strict key/quota limits, do not claim global rate limiter exists until tested); login and public simulator protected. 
## Common representations
- EventSummary {id,source,event_type,external_event_id,received_at,status,counts:{destinations,delivered,pending,dead_letter,paused}} where derived statuses in DATABASE.
- EventDetail = summary + payload + deliveries[] incl historical generations.
- Delivery {id,event_id,destination_id,generation,predecessor_id,status,attempt_count,max_attempts,next_due_at,terminal_reason,paused,created_at,terminal_at}
- Attempt {id,delivery_id,attempt_number,endpoint_url,started_at,response_at,finished_at,outcome,http_status,latency_ms,error_code,response_excerpt,response_truncated,retry_decision,next_retry_at}
- Destination {id,name,url,kind,enabled,concurrency_limit,min_start_interval_ms,health:{status,last_success,last_failure,pending,dead_letter},created_at}; no secret except create response once.
- ReplayPreview {id,state,expires_at,counts:{distinct_events,pending,dead_letter,paused,ambiguous,eligible},items:[{predecessor_id,event_id,destination_id,eligible,reason?}],minimum_start_seconds_by_destination}; items cap 500; pending/paused counts refer to filter selection at preview time, not executable candidates.
- ReplayStatus {id,state,progress:{queued,processing,retrying,recovered,dead_letter,skipped},items:[{predecessor_id,new_delivery_id,state,reason?}]}. Progress derived from new generations only; finished when all enqueued items terminal, skipped terminal.
- Cursor opaque base64url of validated sort keys; no trust in embedded project; order descending by timestamp,id.

## Public ingestion and retrieval
| Method / route | Auth | Request / validation | Success | Idempotency/errors additional |
|---|---|---|---|---|
| POST /events | source key | {source,event_type,external_event_id?,payload:object}; source must match key, require ID or header, bounded fields/depth | 202 {event_id,accepted_at,route_count,duplicate:false}; 200 same with duplicate:true | same identity + canonical hash returns existing; mismatch 409 |
| GET /events/:id | dashboard or source key | UUID, key source must match event | 200 EventDetail (source key gets summary + original payload only, no destination info) | 404 foreign source/project |
Dashboard destination configuration provides signed outbound requests; no externally public destination mutation endpoints.

## Dashboard endpoints
All session auth except login, all scoped; common error contract applies. Filters date range ISO, source UUID or slug, exact type/status, destination UUID, exact event/external ID search, cursor, limit 1..100 default 50. Default recent 24h, max summary 30d; recovery preview count limited selected filter.
| Method / route | Request / validation | Response | Idempotency and specific errors |
|---|---|---|---|
| POST /auth/login | {password} max length 256; TLS, throttled | 200 session cookie, {project_id} | 401/429 |
| POST /auth/logout | no body | 204 clears cookie | safe repeat |
| GET /events | filters above | 200 EventSummary list | read only |
| GET /events/:id | UUID | 200 EventDetail | 404 |
| GET /deliveries/:id/attempts | cursor, limit | 200 Attempt list | 404 |
| GET /destinations | cursor, limit | 200 Destination list | read only |
| GET /destinations/:id | UUID | 200 Destination + rules, recent attempts summary | 404 |
| POST /destinations | {name,url,kind:'external'} or {name,kind:'simulator'}; https public allowlist; caps | 201 Destination + signing_secret once (simulator secret omitted) | name conflict 409; no arbitrary simulator URL |
| PATCH /destinations/:id | {name?,enabled?,concurrency_limit?,min_start_interval_ms?}; URL/kind immutable | 200 Destination | explicit set |
| DELETE /destinations/:id | no body | 200 disabled Destination | soft disable, no hard delete |
| GET /sources | none | 200 {items:[{id,slug,enabled}]} | seeded three |
| GET /routing-rules | optional source/destination UUID | 200 list of {id,source_id,destination_id,event_type,enabled} | read only |
| POST /routing-rules | {source_id,destination_id,event_type} | 201 rule | duplicate 409; cap fanout 10 |
| PATCH /routing-rules/:id | {enabled} | 200 rule | explicit set |
| GET /deliveries | status/dest/source/filter/latest=true, cursor | 200 Delivery list + event summary | read only |
| POST /deliveries/:id/replay | Idempotency-Key; no body | 202 ReplayStatus; creates confirmed batch size 1 | latest dead-letter only, paused or stale 409; repeated same key returns batch |
| POST /replays/preview | Idempotency-Key, {delivery_ids:[UUID]} OR {filters:{destination_id?,source?,from,to,status?}}; 1..500 candidates; if >500 eligible return 422 narrow filters | 201 ReplayPreview | persists snapshot, 10 min expiry; different key/body 409 |
| POST /replays/:id/confirm | no body; existing batch ID | 202 ReplayStatus | repeated confirm same batch returns prior results; expired 409; per-item skips |
| GET /replays/:id | UUID | 200 ReplayStatus | 404 |
| GET /summary | from,to <=30d | 200 {accepted_events,unrouted_events,deliveries:{queued,processing,retry_wait,delivered,dead_letter,paused},attempts:{completed,success,unknown},worker_heartbeat_at,oldest_due_at,destinations:[...health]} | current latest state for events received in range; attempt metrics based on attempt start in range; no ratio when no attempts |
| GET /activity | cursor, limit, type | 200 {items:[{id,kind,timestamp,event_id?,delivery_id?,summary}],next_cursor} | read only |
| POST /playground/send | Idempotency-Key; {source,event_type,payload?,count:1..100}; session authorizes source | 202 {accepted:[{event_id,duplicate}],rejected:[{index,code}],requested_count} | stable generated identity per run/index, canonical same key/body; partial commits allowed, retry same request; use common ingest service |
| PUT /playground/receivers/:destination_id | {mode, failure_status?,delay_ms?,fail_first_n?,reset_counter?:boolean} | 200 config + request_count | reset action explicit; repeated reset can change count, require confirmation and separate idempotency key if exposed |
| POST /destinations/:id/test | Idempotency-Key; sample envelope | 202 {event_id,delivery_id} | same ingest pipeline with explicit test-only single target, reserved source 'playground-test', auditable; no arbitrary bypass; paused 409 |
| GET /settings | none | 200 {project,default_retry_policy,keys:[{id,prefix,label,source_id,revoked_at}]} | no secrets |
| PATCH /settings | {name?,max_attempts?,base_delay_seconds?}; bounds DB | 200 settings | new deliveries only |
| POST /keys | {source_id,label} | 201 {id,prefix,secret} once | duplicate lost response: revoke and create new; no replay of secret |
| DELETE /keys/:id | no body | 204 revoke | safe repeat |

Playground operation key/body binding: register immutable playground_runs record transactionally with canonical request hash including count and explicit target, reject mismatched key before ingest. Each index uses reserved external ID derived from run UUID/index. Repeat returns existing accepted events and retries rejected items. Each of 100 independent ingest transactions uses common ingestion service. Never return whole batch successful if any rejected.
## Simulated receiver
POST /api/simulator/:destination_id, no session; validates worker HMAC over raw body + timestamp (5 min tolerance), verifies destination and attempt ID/project; only simulator kind and same-origin generated receiver URL. Atomically increment request_count and return chosen behaviour per DB config; actual delivery HTTP roundtrip. Fail first N globally since explicit reset, then success; concurrent requests increment with row-level atomic UPDATE RETURNING; no transaction held during delay. Slow delay up to 10s; worker times out at 5s even if receiver later responds. Response safe JSON {received:true,mode,request_count}, failure status configurable. No arbitrary body or secrets echoed. Test receivers are authenticated like production and predictable; malicious public callers rejected before increment. 

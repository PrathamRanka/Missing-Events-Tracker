# EventRelay — The Missing Events
**Architecture proposal only. No frontend or backend implementation.**

An event ingestion and delivery recovery platform using a durable PostgreSQL ledger, independent destination jobs, retry leases, attempt histories and recovery previews. Never claims exactly-once or detects events that never reached it.

## Review order
1. [Product](docs/PRODUCT.md) — concept, evidence-based competitor comparison and differentiator.
2. [Architecture](docs/ARCHITECTURE.md) — lifecycle, transactions, worker, recovery, deployment and failures.
3. [Database](docs/DATABASE.md) — relational design, proposed DDL, indexes and state invariants.
4. [API](docs/API.md) — public ingestion and dashboard contract.
5. [Design](docs/DESIGN.md) — nine page specifications, visual identity and interaction states.
6. [Implementation plan](docs/IMPLEMENTATION_PLAN.md) — repo structure, 12-hour plan, testing and scaling.
7. [Decisions](docs/DECISIONS.md) — sources, verified infrastructure limits, security gates and HLD review.

## Recommendation
Next.js App Router, strict TypeScript, Tailwind/shadcn, PostgreSQL (Supabase demo), pg, separately deployed Node worker core, Trigger.dev bounded wake/schedule for free demo or local/paid continuous worker, Vitest+Playwright, GitHub Actions. No Redis, Kafka or Kubernetes in P0. Free plans lack a reliable continuous-worker SLA. 

## Approval gate
Review normalized envelope scope, reliability contract, external URL restrictions, free-host latency and quota, replay policy and time-boxed scope. Explicit approval required before coding. No benchmark, migration, deployment or implementation tests have run; DDL and diagrams are proposals and require acceptance testing.


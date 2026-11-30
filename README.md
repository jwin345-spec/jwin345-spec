### Hi, I'm Johnny Antoon

Senior full-stack software engineer with 10+ years across backend and product work: distributed systems, API design, real-time applications and database performance, mostly in **TypeScript, Node.js, React/Next.js and Python**. Lately I've also been building LLM applications and AI agents with tool calling.

I care most about the parts that break in production: retries and idempotency, state that survives crashes, tenant isolation, and queries that stay fast as data grows.

Previously: Manifold.xyz (lead full-stack), VICE Media, Refinery29, Amazon.

**Portfolio with case studies for every project: [johnnyantoon.pages.dev](https://johnnyantoon.pages.dev)**

---

### Flagship

**[deskline](https://github.com/jwin345-spec/deskline)**: Multi-tenant customer-support helpdesk.
Next.js App Router, React 19, PostgreSQL, Tailwind.
- Workspaces are isolated by a tenant-scoped data layer plus row-level security, with role-based permissions defined in one place.
- Ticket inbox with full-text search and an append-only audit log.
- HMAC-signed inbound email webhook that ignores duplicate deliveries.
- Live updates and presence over Server-Sent Events.
- A `SKIP LOCKED` job worker flags SLA breaches.
- Claude-drafted reply suggestions that an agent always reviews before sending.
- Vitest, Playwright end-to-end tests, Docker.

### Full-stack & frontend

**[canvas-collab](https://github.com/jwin345-spec/canvas-collab)**: Real-time collaborative whiteboard. React 19 + Vite, a Node WebSocket server and Yjs CRDTs for conflict-free and offline edits, with live presence, per-user undo, SQLite persistence with snapshot compaction, and JWT room auth.

**[react-async-kit](https://github.com/jwin345-spec/react-async-kit)**: React hooks for long-running async operations: cancellation, stale-response protection, and retry with backoff. In-flight work resumes after a page refresh instead of being submitted twice, and polling pauses when the tab is hidden.

**[live-activity](https://github.com/jwin345-spec/live-activity)**: Real-time activity dashboard over WebSockets. Per-channel sequence numbers with a snapshot-plus-delta protocol, so a client that misses events resyncs instead of showing wrong counters. Reconnects with backoff, drops slow clients to keep memory bounded, and reconciles optimistic actions with the server's result.

**[integration-console](https://github.com/jwin345-spec/integration-console)**: Internal ops console for third-party integrations (Fastify + React). A merged customer timeline, webhook replay that runs the handler exactly once even under concurrent clicks, token health, role-based access, PII redaction and an append-only audit log, tested against PostgreSQL 17 in CI.

### Backend & distributed systems

**[ledger-service](https://github.com/jwin345-spec/ledger-service)**: Double-entry accounting ledger API (Fastify, Kysely, PostgreSQL). Postings must balance, checked in both code and the database. Amounts are integer minor units, writes take idempotency keys, and transactions run SERIALIZABLE with retry.

**[flowqueue](https://github.com/jwin345-spec/flowqueue)**: Durable background job queue for Node.js. PostgreSQL adapter on `FOR UPDATE SKIP LOCKED`, lease tokens that fence out stale workers, backoff with jitter, dead-lettering and graceful shutdown.

**[tenantflags](https://github.com/jwin345-spec/tenantflags)**: Tenant-aware feature flags. Targeting rules and stable percentage rollouts, a Fastify admin API whose writes and audit entries commit together, and HMAC-signed rulesets streamed over SSE to an SDK that evaluates locally and keeps the last good ruleset when the service is down.

**[publish-cache](https://github.com/jwin345-spec/publish-cache)**: Publish-aware caching for content sites. Tag-based purge across an in-process LRU, Redis (atomic Lua scripts) and the CDN, with stale-while-revalidate, single-flight and a signed, idempotent CMS webhook.

**[segment-engine](https://github.com/jwin345-spec/segment-engine)**: Real-time customer segmentation (Python, FastAPI). Segments are defined in a JSON rule language. Events are ingested idempotently and update rolling aggregates, and each change in membership is saved together with its notification so none are lost. Segment exits happen on schedule as time windows expire, and webhooks are HMAC-signed.

**[integration-kit](https://github.com/jwin345-spec/integration-kit)**: Shared infrastructure for third-party APIs (TypeScript):
- OAuth 2.0 with PKCE, where concurrent callers share one token refresh.
- An HTTP client that retries with backoff, honors `Retry-After` and rate-limits itself.
- Webhook intake that verifies signatures, saves each event before acknowledging it, and processes it exactly once.

**[txflow](https://github.com/jwin345-spec/txflow)**: EVM transaction lifecycle manager (TypeScript). Every transaction state is saved to the database. When the network's response is ambiguous, it checks the chain before resending, so nothing is submitted twice. It also handles chain reorganizations, manages nonces, and is tested against a simulated chain.

**[chain-indexer](https://github.com/jwin345-spec/chain-indexer)**: Reorg-safe EVM NFT indexer. A confirmation-aware cursor, rollback to the common ancestor when the chain reorganizes, derived token ownership, and a metadata pipeline that retries and dead-letters without blocking indexing.

### AI & data

**[agentrun](https://github.com/jwin345-spec/agentrun)**: Durable execution service for LLM tool-calling agents (Python, FastAPI, Claude API). Tool arguments are checked against schemas before anything runs. Workers hold leases, and every model and tool step is saved. A crashed run resumes where it stopped without repeating actions that have side effects.

**[flowcraft](https://github.com/jwin345-spec/flowcraft)**: Durable workflow engine for agentic flows that mix LLM calls, tools and human approvals. Each step is checkpointed under a worker lease, approval gates use signed tokens with timeouts, and permanent failures trigger saga compensation.

**[grounded-qa](https://github.com/jwin345-spec/grounded-qa)**: Document Q&A that answers only from retrieved sources and cites them (SQLite FTS5 search, Claude structured output). Citations to passages that were not actually retrieved are removed. Ships with an evaluation harness (recall@k, MRR, answer grading).

**[prompt-regress](https://github.com/jwin345-spec/prompt-regress)**: Regression tests for LLM prompts. Versioned prompt files, JSONL cases that check properties instead of exact strings, deterministic and Claude-graded scorers, a cached async runner, and a CI gate that fails when a case regresses.

**[pg-plan-lint](https://github.com/jwin345-spec/pg-plan-lint)**: A linter for PostgreSQL query plans that runs in CI. It flags sequential scans that need an index, bad row estimates, N+1-style nested loops, sorts and hashes spilling to disk, and queries over their cost budget. Output can be text, JSON or GitHub annotations.

---

### Toolbox

**Languages:** TypeScript · JavaScript · Python · Java · SQL
**Frontend:** React · Next.js · Vite · Tailwind CSS · accessibility (WCAG)
**Backend:** Node.js · Fastify · FastAPI · REST · GraphQL · WebSockets / SSE · background workers
**Data:** PostgreSQL · Redis · DynamoDB · SQLite
**Cloud & tooling:** AWS · Docker · Kubernetes · GitHub Actions · Vitest · Playwright · pytest
**AI:** LLM integration · tool calling · agents · RAG · evals
**Web3:** Ethereum · viem · wallet and transaction workflows

---

### Contact

[Portfolio](https://johnnyantoon.pages.dev) · [LinkedIn](https://www.linkedin.com/in/johnny-antoon-l) · Telegram [@logiccypress](https://t.me/logiccypress)

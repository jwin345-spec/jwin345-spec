### Hi, I'm Johnny Antoon

Senior software engineer with 10+ years across backend and full-stack work: distributed systems, API design, real-time applications and database performance, mostly in **TypeScript, Node.js, React and Python**. Lately I've also been building LLM applications and AI agents with tool calling.

I care most about the parts that break in production: retries and idempotency, state that survives crashes, and queries that stay fast as data grows.

Previously: Manifold.xyz (lead full-stack), VICE Media, Refinery29, Amazon.

---

### Featured projects

**[agentrun](https://github.com/jwin345-spec/agentrun)**: Durable execution service for LLM tool-calling agents.
Python, FastAPI, SQLAlchemy, Claude API. Runs are background jobs that resume after crashes. Workers hold leases, and their writes are rejected once a lease is lost. Tool arguments are checked against schemas before anything runs. A side-effecting tool is never re-run when its outcome is unknown. Every model and tool step is stored for inspection.

**[ledger-service](https://github.com/jwin345-spec/ledger-service)**: Double-entry accounting ledger API.
Fastify, Kysely, PostgreSQL. Postings must balance, checked in both the domain layer and the database. Amounts are integer minor units. Entries are immutable and corrected by reversals. Writes take idempotency keys and run SERIALIZABLE with retry. Design decisions are captured as ADRs.

**[flowqueue](https://github.com/jwin345-spec/flowqueue)**: Durable background job queue for Node.js.
Pluggable storage (in-memory, or PostgreSQL via `FOR UPDATE SKIP LOCKED`). Lease tokens fence out stale workers. Retries use exponential backoff with full jitter, failed jobs go to a dead-letter queue, and shutdown is graceful. Job definitions are typed, and one conformance suite runs against every adapter.

**[canvas-collab](https://github.com/jwin345-spec/canvas-collab)**: Real-time collaborative whiteboard.
React 19 + Vite client and a Node WebSocket server. Yjs CRDTs merge edits without conflicts, including offline edits. Live presence, per-user undo, SQLite persistence with snapshot compaction, JWT room auth.

---

### Toolbox

**Languages:** TypeScript · JavaScript · Python · Java · SQL
**Backend:** Node.js · Fastify · FastAPI · REST · GraphQL · WebSockets · background workers
**Frontend:** React · Next.js · Vite
**Data:** PostgreSQL · Redis · DynamoDB · SQLite
**Cloud & tooling:** AWS · Docker · Kubernetes · GitHub Actions · Vitest · Playwright · pytest
**AI:** LLM integration · tool calling · agents · RAG

---

### Contact

[LinkedIn](https://www.linkedin.com/in/johnny-antoon-l) · jwin345@gmail.com

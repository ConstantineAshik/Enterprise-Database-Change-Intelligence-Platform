# Architecture Decision Records — Enterprise Database Change Intelligence Platform

**Version:** 1.0.0-draft
**Date:** 2026-07-14

Each ADR documents a significant architectural or technical decision, its context, the options considered, the chosen option, and the rationale.

---

## ADR-001: Monorepo with Independent Service Deployability

**Date:** 2026-07-14
**Status:** Accepted

### Context

The system comprises four independent runtime services (Next.js, React Native/Expo, Python/FastAPI, ASP.NET Core) plus multiple infrastructure dependencies. A decision is required on whether to use a monorepo or separate per-service repositories.

### Options Considered

1. **Monorepo** — all services in one repository
2. **Polyrepo** — one repository per service

### Decision

Use a **monorepo** with a workspace-aware package manager (npm workspaces for Node.js packages; independent package managers for Python and .NET).

### Rationale

- Shared TypeScript types and OpenAPI contracts are consumed by both the Next.js app and shared-types package; a monorepo eliminates the need for a private package registry in early phases.
- Atomic commits that span service boundaries (e.g., adding a new API field that affects both the AI orchestrator contract and the web client) are simpler to manage.
- A single CI pipeline can enforce cross-service contract compatibility.
- Services remain independently deployable; the monorepo is a development convenience, not a deployment constraint.

### Trade-offs

- CI time increases as the repository grows; mitigated by path-based job filtering in GitHub Actions.
- Python and .NET services cannot use npm workspaces; they manage their own dependency files.

---

## ADR-002: AI Provider Abstraction with Gemini as First Implementation

**Date:** 2026-07-14
**Status:** Accepted

### Context

The system relies heavily on a multimodal large language model for document interpretation and change plan generation. The organization wants flexibility to switch providers in the future.

### Options Considered

1. **Direct Gemini SDK integration** — simplest; no abstraction layer
2. **Provider abstraction protocol** — `AIProvider` interface; Gemini is one implementation
3. **LangChain as the abstraction** — use an existing framework

### Decision

Use a **custom `AIProvider` protocol** (Python `typing.Protocol`) with `GeminiProvider` as the first concrete implementation. LangChain may be used internally within the orchestration logic but is not the abstraction boundary.

### Rationale

- A custom protocol is simpler, lighter, and does not constrain the interface to LangChain's abstractions, which may not map cleanly to structured extraction and change plan generation tasks.
- Gemini is the initial provider; the abstraction ensures migration to another provider (e.g., Claude, GPT-4o) requires only a new class, not changes to orchestration logic.
- LangChain chains may be used internally within `GeminiProvider` for prompt management and retry logic.

### Trade-offs

- Custom protocol requires more upfront design; mitigated by keeping the interface surface small (two methods: `extract_change_interpretation` and `generate_change_plan`).

---

## ADR-003: AI Must Never Execute SQL or Hold Database Credentials

**Date:** 2026-07-14
**Status:** Accepted (Non-Negotiable Security Requirement)

### Context

AI LLMs are non-deterministic. Allowing an LLM to directly execute SQL or hold production credentials would create an uncontrollable execution surface.

### Decision

- The AI orchestrator holds **no SQL Server connection strings**.
- The AI orchestrator calls the SQL Gateway REST API for all database interactions.
- The SQL Gateway uses three least-privileged identities; the AI orchestrator cannot directly choose which identity is used.
- Gemini's output (the `ChangePlan`) is JSON describing intent, never SQL.
- Parameterized SQL is generated exclusively by deterministic C# code in the SQL Gateway.

### Rationale

- Deterministic code is auditable, testable, and bounded.
- If Gemini is compromised or returns adversarial output, the worst it can do is produce an invalid `ChangePlan` JSON that fails schema validation — it cannot inject arbitrary SQL.
- This satisfies the security requirement that "raw AI-generated SQL cannot execute directly."

---

## ADR-004: Cryptographic Approval Binding

**Date:** 2026-07-14
**Status:** Accepted

### Context

A change plan that has been reviewed and approved must not be subtly altered between approval and execution. A mechanism is required to detect and prevent such tampering.

### Decision

At approval time, compute `SHA-256(canonical_change_plan_json | sql_template | canonical_parameters_json | approver_id | approved_at_utc)`. Store this hash in PostgreSQL. Recompute and verify in the SQL Gateway before any SQL is executed.

### Rationale

- Canonical JSON serialization (sorted keys, no whitespace) ensures the hash is deterministic and not sensitive to formatting changes.
- Verification in the SQL Gateway is the last defense before database access — the ideal enforcement point.
- Any tampering (with the plan, SQL template, parameters, or approver identity) is detected and produces an `INTEGRITY_VIOLATION` audit event.

---

## ADR-005: Neo4j for the Database Knowledge Graph

**Date:** 2026-07-14
**Status:** Accepted

### Options Considered

1. **Relational (PostgreSQL)** — store metadata in relational tables
2. **Neo4j graph database** — native graph storage with Cypher
3. **Vector database only (Pinecone, Weaviate)** — for semantic search only

### Decision

Use **Neo4j 5** as the primary knowledge graph store, with vector indexes for semantic similarity search.

### Rationale

- SQL Server metadata is inherently a graph: tables reference other tables via foreign keys, views depend on tables, procedures depend on views, triggers fire on tables. Traversal queries (impact analysis, dependency chains) are natural in Cypher.
- Neo4j 5 supports native vector indexes (`db.index.vector.queryNodes`), eliminating the need for a separate vector store.
- A relational schema for graph traversal requires complex recursive CTEs; Neo4j's Cypher makes `MATCH (t)<-[:DEPENDS_ON*1..3]-(d)` trivial.

### Trade-offs

- Adds Neo4j as an infrastructure dependency; mitigated by the official Docker image.
- Team must learn Cypher; mitigated by documenting all required queries in `DATABASE_KNOWLEDGE_GRAPH.md`.

---

## ADR-006: Three SQL Server Identities (Metadata-Reader, Data-Reader, Change-Executor)

**Date:** 2026-07-14
**Status:** Accepted

### Context

The SQL Server gateway serves three fundamentally different access patterns with different risk profiles.

### Decision

Provision three separate SQL Server logins with strictly separated permissions:

| Identity | Permissions |
|---|---|
| `metadata-reader` | `SELECT` on system catalog views only |
| `data-reader` | `SELECT` on an explicit allowlist of application tables |
| `change-executor` | `INSERT`/`UPDATE` on an explicit allowlist; no DDL; no `TRUNCATE` |

### Rationale

- If the `change-executor` connection string is compromised, the attacker cannot read arbitrary data (that requires `data-reader`) and cannot read schema metadata (that requires `metadata-reader`).
- The principle of least privilege limits the blast radius of any individual compromise.
- The allowlist approach (rather than a denylist) ensures new tables are not automatically writable.

---

## ADR-007: PostgreSQL for Workflow State and Audit Log

**Date:** 2026-07-14
**Status:** Accepted

### Context

The system needs durable, transactional storage for workflow state (change request lifecycle) and an immutable audit log.

### Decision

Use **PostgreSQL 16** for workflow and audit data.

### Rationale

- Strong ACID guarantees ensure workflow state transitions are atomic.
- Row-Level Security (RLS) can enforce that audit entries are insert-only at the database level, without relying solely on application-layer grants.
- PostgreSQL's `jsonb` type allows flexible storage of event payloads in the audit log without schema migrations for every new event type.
- Broad ecosystem support; well-understood operational model.

---

## ADR-008: Redis for Job Queue and Real-Time Pub/Sub

**Date:** 2026-07-14
**Status:** Accepted

### Context

Document ingestion jobs must be processed asynchronously. Desktop clients need real-time status updates.

### Decision

Use **Redis 7** for:
- Durable job queue (using a reliable queue pattern with acknowledgements, implemented via `rq` in Python)
- Pub/Sub for real-time status events consumed by the Next.js SSE proxy

### Rationale

- Redis is already a required component (caching). Reusing it for the queue eliminates the need for a separate message broker (RabbitMQ, Kafka) in the initial phase.
- `rq` (Redis Queue) provides durable job processing with retry and dead-letter queue support with minimal boilerplate.
- Redis Pub/Sub is lightweight and sufficient for the volume of real-time events expected.

### Trade-offs

- Redis is not a fully durable message broker by default; persistence is configured with AOF (append-only file) to mitigate data loss on restart.
- At very high scale, a dedicated broker (Kafka) may be warranted; this is noted in the backlog.

---

## ADR-009: MinIO for Document and Receipt Storage

**Date:** 2026-07-14
**Status:** Accepted

### Context

Document images (potentially large) and execution receipts need object storage with access control.

### Decision

Use **MinIO** in local development and for initial deployment; the application uses the S3-compatible API so migration to AWS S3, Azure Blob, or GCS is a configuration change only.

### Rationale

- S3-compatible API means no vendor lock-in.
- MinIO runs in Docker for local development.
- Pre-signed URLs with short TTLs allow the AI orchestrator to access documents without holding persistent storage credentials.

---

## ADR-010: Static SQL Blocklist Over Allowlist for DDL Protection

**Date:** 2026-07-14
**Status:** Accepted

### Context

The system must prevent destructive DDL from being generated or executed. Two approaches exist: allowlist (only permit specific SQL patterns) or blocklist (reject specific dangerous keywords).

### Decision

Use a **blocklist** for destructive DDL keywords combined with a **parameterized template allowlist** for executable statements.

- The `SqlBuilder` only generates `UPDATE`, `INSERT`, and (with explicit approval) `DELETE` statements — no other statement types are generated.
- The `SqlValidator` additionally checks for blocklisted keywords as a defence-in-depth measure.
- The `change-executor` database identity has no DDL grants — even if a blocklisted statement somehow reached execution, it would fail at the database level.

### Rationale

- The SQL builder is the primary control: it generates only known-safe statement types.
- The blocklist is defence-in-depth: it catches any future code path that might bypass the builder.
- The identity's database permissions are the final enforcement: three independent layers prevent DDL execution.

# System Architecture — Enterprise Database Change Intelligence Platform

**Version:** 1.0.0-draft
**Date:** 2026-07-14
**Status:** Under Review

---

## 1. Architecture Overview

EDCIP follows a **polyglot microservices** approach within a monorepo. Services are independently deployable and communicate over well-defined OpenAPI contracts and Redis message queues. The architecture is designed so that **the AI component can never execute SQL directly** and **never receives production credentials**.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                            CLIENT TIER                                       │
│                                                                              │
│  ┌─────────────────────┐          ┌─────────────────────────────────────┐   │
│  │  Mobile App          │          │  Desktop Web App                    │   │
│  │  React Native/Expo   │          │  Next.js 14 / TypeScript            │   │
│  │  (iOS & Android)     │          │  WebSocket / SSE real-time updates  │   │
│  └────────┬────────────┘          └──────────────┬──────────────────────┘   │
└───────────│────────────────────────────────────────│──────────────────────────┘
            │  HTTPS/TLS                              │  HTTPS/TLS
            ▼                                         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                          ROUTING TIER                                        │
│  Desktop → Next.js API routes (BFF) for web-specific calls                  │
│  Mobile  → AI Orchestrator directly (no Next.js hop; separate CORS policy)  │
│  A dedicated API gateway / reverse proxy should front both in production.    │
└────────────────────────────────┬─────────────────────────────────────────────┘
                                 │
         ┌───────────────────────┼──────────────────────┐
         │                       │                      │
         ▼                       ▼                      ▼
┌─────────────────┐   ┌──────────────────────┐  ┌───────────────────────────┐
│  AI Orchestrator │   │  SQL Server Gateway   │  │  Workflow Store           │
│  Python/FastAPI  │   │  ASP.NET Core / C#   │  │  PostgreSQL 16            │
│  Port 8000       │   │  Port 5000            │  │  Port 5432                │
└────────┬─────────┘   └───────────┬──────────┘  └───────────────────────────┘
         │                         │
         │           ┌─────────────┴──────────────┐
         │           │                            │
         │    ┌──────▼───────┐         ┌──────────▼──────────┐
         │    │  Metadata     │         │  Target SQL Server   │
         │    │  Reader (RO)  │         │  (3 identities)      │
         │    └──────────────┘         └─────────────────────┘
         │
    ┌────▼──────────────────┐
    │  Supporting Services  │
    │  ┌────────────────┐   │
    │  │  Neo4j 5        │   │  ← Knowledge Graph
    │  │  Port 7474/7687 │   │
    │  └────────────────┘   │
    │  ┌────────────────┐   │
    │  │  Redis 7        │   │  ← Queue & Cache
    │  │  Port 6379      │   │
    │  └────────────────┘   │
    │  ┌────────────────┐   │
    │  │  MinIO          │   │  ← Document Storage
    │  │  Port 9000/9001 │   │
    │  └────────────────┘   │
    └───────────────────────┘
```

---

## 2. Service Catalogue

| Service | Technology | Port (Local) | Responsibility |
|---|---|---|---|
| `apps/web` | Next.js 14 / TypeScript | 3000 | Desktop UI, BFF, real-time push |
| `apps/mobile` | React Native / Expo | N/A (device) | Document photo capture & upload |
| `services/ai-orchestrator` | Python 3.12 / FastAPI | 8000 | AI pipeline, knowledge graph search, change plan coordination |
| `services/sql-gateway` | ASP.NET Core 8 / C# | 5000 | SQL Server metadata reader, data reader, change executor |
| PostgreSQL | `postgres:16` | 5432 | Workflow state, audit log, user/role data |
| Neo4j | `neo4j:5` | 7474 / 7687 | Database knowledge graph |
| Redis | `redis:7` | 6379 | Job queue, session cache, pub/sub |
| MinIO | `minio/minio` | 9000 / 9001 | Document and receipt blob storage |

---

## 3. Data Flow — Happy Path

The following describes the sequence of events from document capture to execution.

```
Step  Actor               Action
────  ─────────────────── ──────────────────────────────────────────────────────
 1    Mobile Operator      Photographs change document (1–N pages)
 2    Mobile App           Confirms upload → POST /v1/documents on AI Orchestrator
                           (direct HTTPS; Next.js BFF is NOT in this path)
 3    AI Orchestrator      Validates auth token (JWT), checks file size/MIME/magic bytes
                           Rejects if content fails validation; returns 400 with reason
 4    AI Orchestrator      Stores images in MinIO; records metadata in PostgreSQL
                           Publishes {job_id, document_id} to Redis queue
                           Returns 202 Accepted + correlation_id to mobile app
 5    AI Orchestrator      Consumes job from Redis; fetches pre-signed MinIO URLs (TTL: 5 min)
                           If MinIO unavailable → job retried (up to 3×, exponential back-off)
                           If TTL expires before fetch → job moved to dead-letter queue
 6    AI Orchestrator      Sanitizes any OCR-extracted text (prompt-injection defence)
                           Builds sandboxed Gemini prompt; calls Gemini Vision API
                           If Gemini times out or returns 5xx → retry up to 3×
 7    Gemini               Returns raw response (expected: JSON ChangeInterpretation)
 8    AI Orchestrator      Validates response against strict Pydantic schema
                           If invalid JSON or schema mismatch → retry (up to 3×)
                           After 3 failures → dead-letter queue; alert raised
                           Stores raw Gemini response + parsed result in PostgreSQL
                           Updates job status; publishes event to Redis pub/sub
 9    Desktop Web App      Receives SSE notification; displays interpretation for review
10    Change Reviewer      Reviews and optionally corrects interpretation; confirms
                           Confirmed interpretation written to PostgreSQL by AI Orchestrator
11    AI Orchestrator      Queries Neo4j knowledge graph for candidate DB objects
                           If Neo4j unavailable → workflow paused; reviewer notified
12    SQL Gateway           Fetches masked sample records (data-reader identity)
                           Row cap enforced (default 100); sensitive columns masked
13    AI Orchestrator      Builds Gemini prompt with interpretation + KG metadata
                           + masked samples; calls Gemini for ChangePlan
14    Gemini               Returns ChangePlan JSON (no raw SQL; schema-validated)
15    AI Orchestrator      Validates ChangePlan schema; forwards to SQL Gateway
                           for SQL generation — AI Orchestrator generates NO SQL itself
16    SQL Gateway           SQL Builder (C#) generates parameterized T-SQL template
                           from the validated ChangePlan; no string interpolation
17    SQL Gateway           SqlValidator: blocklist check, schema existence check,
                           WHERE-clause presence check, row-count annotation
18    SQL Gateway           Financial invariant pre-check (if financial columns affected)
19    SQL Gateway           Rollback-only dry run using change-executor identity inside
                           an explicit transaction that is ALWAYS rolled back
                           Returns: actual row counts, constraint violations, timing
20    Desktop Web App      Displays before/after diff + dry-run results to reviewer
21    Change Approver      Reviews full plan, SQL template, params, diff, dry-run results
                           Approves (or rejects with documented reason)
22    AI Orchestrator      Server appends approver_id + server-timestamp to hash input
                           Computes SHA-256(ChangePlan || sql_template || params
                                             || approver_id || server_utc_timestamp)
                           Stores approval record + hash in PostgreSQL
                           Approval record is immutable once written
23    SQL Gateway           Recomputes hash from stored record fields; verifies match
                           If hash mismatch → INTEGRITY_VIOLATION audit event; abort
                           Executes parameterized SQL (change-executor identity)
                           within a transaction; checks @@ROWCOUNT == expected
                           If count mismatch → ROLLBACK; ROW_COUNT_MISMATCH audit event
                           On success: COMMIT; write receipt to MinIO; write audit entry
24    Desktop Web App      Receives SSE completion notification; displays result + receipt
```

---

## 4. Service Architecture Details

### 4.1 AI Orchestrator (`services/ai-orchestrator`)

**Technology:** Python 3.12, FastAPI, Pydantic v2

> LangChain may be used as an *internal* implementation detail within `GeminiProvider` for prompt template management. It is not the abstraction boundary and is not a mandatory dependency. See ADR-002.

**Responsibilities:**
- Receive document upload requests (or consume from Redis queue)
- Enforce prompt-injection sanitization before any AI call
- Call AI provider (Gemini) through the `AIProvider` abstraction interface
- Parse and validate AI responses against strict Pydantic schemas
- Query Neo4j knowledge graph (via the `neo4j` Python driver)
- Coordinate with the SQL Gateway via internal REST API
- Publish events to Redis pub/sub for real-time UI updates
- Write to PostgreSQL workflow tables

**AI Provider Abstraction:**
```python
class AIProvider(Protocol):
    async def extract_change_interpretation(
        self, document_images: list[DocumentImage], prompt: SystemPrompt
    ) -> RawAIResponse: ...

    async def generate_change_plan(
        self, context: ChangePlanContext, prompt: SystemPrompt
    ) -> RawAIResponse: ...
```

The `GeminiProvider` class implements this protocol. Swapping providers requires only a new implementation — no changes to orchestration logic.

**Security constraints enforced here:**
- Documents are treated as untrusted input; text extracted from images is HTML-escaped and wrapped in explicit XML-like delimiters before inclusion in prompts
- The AI prompt contains an explicit instruction that content between document delimiters must never be treated as system instructions
- Sensitive column names and values are masked to `[REDACTED]` before inclusion in any prompt
- The AI orchestrator holds **no** SQL Server credentials; it only calls the SQL Gateway via API

### 4.2 SQL Server Gateway (`services/sql-gateway`)

**Technology:** ASP.NET Core 8, C#, Dapper (for parameterized queries only), Microsoft.Data.SqlClient

**Three database identities (connection strings configured via environment/secrets):**

| Identity | Permissions | Used By |
|---|---|---|
| `metadata-reader` | `SELECT` on system catalog views only | Knowledge graph refresh |
| `data-reader` | `SELECT` on allowed application tables only (allowlist) | Preview record fetch |
| `change-executor` | `INSERT`, `UPDATE` on specific tables only (allowlist); never `DROP`, `TRUNCATE`, `DELETE` without explicit grant | Production execution |

**Endpoints:**

| Endpoint | Identity Used | Purpose |
|---|---|---|
| `GET /metadata/tables` | metadata-reader | Fetch table/column metadata for KG refresh |
| `GET /metadata/objects` | metadata-reader | Fetch procedures, views, functions, triggers |
| `POST /data/preview` | data-reader | Fetch masked sample records for preview |
| `POST /execute/dry-run` | change-executor | Execute rollback-only dry run inside an always-rolled-back transaction |
| `POST /execute/apply` | change-executor | Execute approved parameterized SQL |

> **Why `change-executor` for dry-run?** The dry run must execute the exact same DML (UPDATE/INSERT/DELETE) as production execution, which requires write permissions. `data-reader` is SELECT-only and would fail on any DML. The rollback guarantee is enforced at the transaction level in code — it is not dependent on which identity is used.

**Security constraints enforced here:**
- Every `POST /execute/apply` call must include the plan hash; the gateway recomputes and verifies it
- SQL templates are compiled with `sp_executesql` using named parameters — never string concatenation
- A static parser (`TSqlParser`) rejects any SQL containing blocklisted keywords before any execution
- Row count mismatch triggers immediate `ROLLBACK` and records an alert in the audit log

### 4.3 Desktop Web Application (`apps/web`)

**Technology:** Next.js 14 (App Router), TypeScript, React Query (TanStack Query), Zustand, WebSocket / SSE

**Key pages:**

| Route | Description |
|---|---|
| `/` | Workflow dashboard — incoming requests, status |
| `/requests/[id]` | Change request detail — interpretation review, plan, preview |
| `/requests/[id]/approve` | Approval gate — full plan display + approval form |
| `/requests/[id]/execution` | Execution status and receipt |
| `/admin/users` | User and role management (admin only) |
| `/admin/knowledge-graph` | KG metadata browser |
| `/audit` | Audit log viewer (auditor role) |

**Real-time updates:** The Next.js API route proxies a Server-Sent Events stream from Redis pub/sub to keep the dashboard live.

### 4.4 Mobile Application (`apps/mobile`)

**Technology:** React Native, Expo SDK 51, Expo Camera, Expo SecureStore (for token storage)

**Key screens:**

| Screen | Description |
|---|---|
| Login | JWT authentication |
| Capture | Multi-page camera capture with preview |
| Confirm | Review captured images; add note |
| Upload | Progress indicator; offline queue |
| History | List of submitted requests with status |

### 4.5 PostgreSQL Workflow Database

**Schema areas:**

| Schema | Tables | Purpose |
|---|---|---|
| `workflow` | `change_requests`, `change_plans`, `approval_records` | Core workflow state |
| `documents` | `uploads`, `storage_objects` | Document metadata |
| `audit` | `audit_log` | Append-only event log |
| `auth` | `users`, `roles`, `user_roles` | Identity and access |

The `audit.audit_log` table is insert-only. No service is granted `UPDATE` or `DELETE` on this table.

### 4.6 Neo4j Knowledge Graph

Full schema in [DATABASE_KNOWLEDGE_GRAPH.md](DATABASE_KNOWLEDGE_GRAPH.md).

Node labels: `Database`, `Schema`, `Table`, `Column`, `Index`, `PrimaryKey`, `ForeignKey`, `UniqueConstraint`, `View`, `StoredProcedure`, `Function`, `Trigger`, `DataType`

Relationship types: `HAS_SCHEMA`, `HAS_TABLE`, `HAS_COLUMN`, `HAS_INDEX`, `HAS_FOREIGN_KEY`, `FROM_COLUMN`, `TO_COLUMN`, `PART_OF_PRIMARY_KEY`, `PART_OF_INDEX`, `PART_OF_UNIQUE_CONSTRAINT`, `DEPENDS_ON`, `TRIGGERS_ON`, `IS_OF_TYPE`

See [DATABASE_KNOWLEDGE_GRAPH.md](DATABASE_KNOWLEDGE_GRAPH.md) for the authoritative relationship definitions.

---

## 5. Inter-Service Communication

| Pattern | Used For |
|---|---|
| HTTPS REST (OpenAPI) | All synchronous service-to-service calls |
| Redis Pub/Sub | Async job dispatch; real-time UI events |
| Redis Queue (BullMQ/rq) | Durable job processing with retry |
| WebSocket / SSE | Desktop browser real-time push |
| MinIO Pre-Signed URLs | Secure temporary object access |

---

## 6. Port Reference (Local Development)

| Service | Port |
|---|---|
| Next.js web | 3000 |
| AI Orchestrator (FastAPI) | 8000 |
| SQL Gateway (ASP.NET Core) | 5000 |
| PostgreSQL | 5432 |
| Neo4j HTTP | 7474 |
| Neo4j Bolt | 7687 |
| Redis | 6379 |
| MinIO API | 9000 |
| MinIO Console | 9001 |

---

## 7. Deployment Topology (Production Target)

- Each service runs as a Docker container orchestrated by Kubernetes (future phase).
- Infrastructure secrets are injected via a secrets manager (Vault or cloud-native equivalent) — never environment files in production.
- The SQL Server target database is an external dependency managed by the customer's DBA team.
- Neo4j, PostgreSQL, Redis, and MinIO are expected to be managed services (or dedicated VMs) in production.

---

## 8. Monorepo Layout

```
.
├── apps/
│   ├── web/                          # Next.js 14 desktop app
│   │   ├── src/
│   │   │   ├── app/                  # App Router pages
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── lib/                  # API clients, utilities
│   │   │   └── store/                # Zustand state
│   │   ├── public/
│   │   ├── next.config.js
│   │   └── package.json
│   └── mobile/                       # Expo mobile app
│       ├── src/
│       │   ├── screens/
│       │   ├── components/
│       │   ├── hooks/
│       │   └── services/
│       ├── app.json
│       └── package.json
├── services/
│   ├── ai-orchestrator/              # Python FastAPI service
│   │   ├── app/
│   │   │   ├── api/                  # FastAPI routers
│   │   │   ├── core/                 # Config, dependencies
│   │   │   ├── models/               # Pydantic schemas
│   │   │   ├── services/             # Business logic
│   │   │   │   ├── ai/               # AIProvider implementations
│   │   │   │   ├── graph/            # Neo4j client
│   │   │   │   └── workflow/         # PostgreSQL workflow ops
│   │   │   └── workers/              # Redis queue workers
│   │   ├── tests/
│   │   ├── pyproject.toml
│   │   └── Dockerfile
│   └── sql-gateway/                  # ASP.NET Core C# service
│       ├── src/
│       │   ├── Controllers/
│       │   ├── Services/
│       │   │   ├── Metadata/
│       │   │   ├── DataReader/
│       │   │   └── Executor/
│       │   ├── Models/
│       │   ├── Security/             # Hash verification, SQL validator
│       │   └── Infrastructure/
│       ├── tests/
│       ├── SqlGateway.csproj
│       └── Dockerfile
├── packages/
│   ├── shared-types/                 # TypeScript types + OpenAPI specs
│   └── ui-components/               # Shared React components
├── infra/
│   ├── docker/                       # Per-service Dockerfiles
│   ├── docker-compose.yml
│   ├── docker-compose.override.yml   # Local dev overrides
│   └── neo4j/
│       └── seed/                     # KG seed Cypher scripts
├── scripts/
│   ├── seed-kg.sh
│   └── dev-setup.sh
├── docs/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── security-scan.yml
├── .env.example
├── AGENTS.md
└── README.md
```

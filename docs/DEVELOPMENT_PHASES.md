# Development Phases — Enterprise Database Change Intelligence Platform

**Version:** 1.0.0-draft
**Date:** 2026-07-14
**Status:** Active TODO tracker — updated after each phase

---

## Phase Status Legend

| Symbol | Meaning |
|---|---|
| ✅ | Complete — tested and committed |
| 🔄 | In Progress |
| ⬜ | Pending |
| ❌ | Blocked |

---

## Phase 0 — Documentation & Repository Bootstrap

**Status:** ✅ Complete

**Goal:** Establish all architectural documentation and project structure before any code is written.

### Deliverables

- [x] `README.md` — project overview, tech stack, quick-start
- [x] `docs/PRODUCT_REQUIREMENTS.md` — functional and non-functional requirements
- [x] `docs/ARCHITECTURE.md` — system architecture and data flows
- [x] `docs/SECURITY_MODEL.md` — threat model, identity separation, cryptographic controls
- [x] `docs/DATABASE_KNOWLEDGE_GRAPH.md` — Neo4j schema, queries, refresh process
- [x] `docs/DEVELOPMENT_PHASES.md` — this document
- [x] `docs/DECISIONS.md` — Architecture Decision Records
- [x] `docs/TESTING_STRATEGY.md` — testing pyramid, coverage targets, CI gates
- [x] `AGENTS.md` — agent working rules
- [x] `.env.example` — environment variable template

### Completion Criteria

All documents created, reviewed, and present in the repository root and `docs/` directory.

---

## Phase 1 — Infrastructure & Docker Compose

**Status:** ⬜ Pending

**Goal:** Stand up all infrastructure services locally with Docker Compose and verify connectivity.

### Deliverables

- [ ] `infra/docker-compose.yml` — full service definition
  - PostgreSQL 16 with init scripts
  - Neo4j 5 with APOC plugin
  - Redis 7
  - MinIO
- [ ] `infra/docker-compose.override.yml` — local developer overrides (port exposure, volume mounts)
- [ ] `infra/docker/` — per-service Dockerfiles (stubs for app services)
- [ ] `infra/postgres/init/` — SQL init scripts for creating schemas and roles
- [ ] `infra/neo4j/conf/` — Neo4j configuration (memory, plugins)
- [ ] `infra/neo4j/seed/` — initial Cypher constraints and indexes
- [ ] `scripts/dev-setup.sh` — one-command developer setup script
- [ ] `.env.example` — verified complete

### Tests

- [ ] `docker compose up` starts all services without errors
- [ ] PostgreSQL health check passes; init scripts ran successfully
- [ ] Neo4j browser accessible at `localhost:7474`; constraints created
- [ ] Redis `PING` returns `PONG`
- [ ] MinIO console accessible at `localhost:9001`; default bucket created

### Completion Criteria

All services start, pass health checks, and a developer can reach every service from the host machine.

---

## Phase 2 — Shared Types & OpenAPI Contracts

**Status:** ⬜ Pending

**Goal:** Define all inter-service contracts as TypeScript types and OpenAPI 3.1 specifications.

### Deliverables

- [ ] `packages/shared-types/` — TypeScript package
  - `ChangeInterpretation` type
  - `ChangePlan` type (with JSON Schema validation)
  - `ApprovalRecord` type
  - `AuditEntry` type
  - `DocumentUpload` type
  - `KnowledgeGraphSearchResult` type
  - `ExecutionReceipt` type
- [ ] `packages/shared-types/openapi/` — OpenAPI 3.1 YAML specifications
  - `ai-orchestrator.openapi.yaml`
  - `sql-gateway.openapi.yaml`
- [ ] `packages/shared-types/package.json` — publishable internal package
- [ ] JSON Schema files for `ChangePlan` and `ChangeInterpretation` (used by Python and C# for validation)

### Tests

- [ ] TypeScript compiles without errors (`tsc --noEmit`)
- [ ] OpenAPI specs are valid (`redocly lint`)
- [ ] JSON Schemas pass `ajv` validation against example fixtures

### Completion Criteria

All type definitions compile cleanly; OpenAPI specs pass linting; example fixture documents validate against schemas.

---

## Phase 3 — PostgreSQL Workflow Schema

**Status:** ⬜ Pending

**Goal:** Design and implement the full PostgreSQL schema for workflow state, audit log, and identity management.

### Deliverables

- [ ] `infra/postgres/migrations/` — Flyway or Alembic migration scripts
  - `V001__create_auth_schema.sql`
  - `V002__create_workflow_schema.sql`
  - `V003__create_documents_schema.sql`
  - `V004__create_audit_schema.sql`
  - `V005__create_roles_and_grants.sql`
- [ ] Schema design:
  - `auth.users`, `auth.roles`, `auth.user_roles`
  - `workflow.change_requests`, `workflow.change_interpretations`, `workflow.change_plans`, `workflow.approval_records`
  - `documents.uploads`, `documents.storage_objects`
  - `audit.audit_log` (insert-only, no UPDATE/DELETE grants)
  - `workflow.kg_refresh_log`
- [ ] Row-Level Security policies where applicable
- [ ] Seed data: default roles, admin user

### Tests

- [ ] Migrations apply cleanly to a fresh database (`flyway migrate` / `alembic upgrade head`)
- [ ] Insert-only constraint on `audit.audit_log` verified (attempt UPDATE → error)
- [ ] All foreign key constraints validated
- [ ] Seed data present after migration

### Completion Criteria

All migrations run in order without errors; audit table insert-only policy verified by automated test.

---

## Phase 4 — Neo4j Knowledge Graph Schema & Seed

**Status:** ⬜ Pending

**Goal:** Create all Neo4j constraints, indexes (including vector), and a seed dataset representing a sample SQL Server schema.

### Deliverables

- [ ] `infra/neo4j/seed/01_constraints.cypher` — all uniqueness constraints
- [ ] `infra/neo4j/seed/02_indexes.cypher` — full-text, range, and vector indexes
- [ ] `infra/neo4j/seed/03_seed_sample_schema.cypher` — sample 50-table schema (representative of real enterprise DB)
- [ ] `services/ai-orchestrator/app/services/graph/neo4j_client.py` — Neo4j Python client module
- [ ] All standard Cypher queries documented in `DATABASE_KNOWLEDGE_GRAPH.md` implemented and tested

### Tests

- [ ] All constraints created without errors
- [ ] Vector index queryable (`db.index.vector.queryNodes`)
- [ ] Seed data: 50 tables, 200+ columns, 30+ FK relationships loaded
- [ ] All 6 documented Cypher queries return expected results against seed data
- [ ] Python Neo4j client unit tests pass

### Completion Criteria

Neo4j starts with constraints and indexes; seed data queryable; all documented Cypher patterns verified.

---

## Phase 5 — SQL Server Gateway — Metadata Reader

**Status:** ⬜ Pending

**Goal:** Implement the ASP.NET Core SQL Server gateway with the metadata reader and knowledge graph refresh endpoints.

### Deliverables

- [ ] `services/sql-gateway/` project scaffold (`dotnet new webapi`)
- [ ] `MetadataController` — endpoints for tables, columns, indexes, FKs, views, procedures
- [ ] `KnowledgeGraphRefreshService` — reads SQL Server catalog; formats for Neo4j ingestion
- [ ] `SqlValidator` — static blocklist check (reusable component; tested in isolation)
- [ ] `PlanHashVerifier` — SHA-256 hash computation and verification
- [ ] OpenAPI documentation generated from code (`Swashbuckle`)
- [ ] Structured logging with Serilog (JSON output)
- [ ] Health check endpoint (`/health`)
- [ ] Docker container builds and starts

### Tests

- [ ] Unit tests for `SqlValidator` (blocklisted and permitted SQL)
- [ ] Unit tests for `PlanHashVerifier` (correct hash; tampered hash rejected)
- [ ] Integration tests for metadata endpoints against a local SQL Server or `testcontainers-dotnet`
- [ ] OpenAPI spec matches `packages/shared-types/openapi/sql-gateway.openapi.yaml`

### Completion Criteria

Gateway starts, metadata endpoints return valid data, `SqlValidator` and `PlanHashVerifier` unit tests pass with ≥ 90% coverage.

---

## Phase 6 — AI Orchestrator — Document Ingestion

**Status:** ⬜ Pending

**Goal:** Implement document upload acceptance, MinIO storage, Redis job dispatch, and the Gemini document interpretation pipeline.

### Deliverables

- [ ] `services/ai-orchestrator/` FastAPI project scaffold
- [ ] `DocumentIngestRouter` — POST `/documents` endpoint
- [ ] `MinioClient` wrapper — store and retrieve documents
- [ ] `RedisJobQueue` — publish and consume jobs
- [ ] `PromptSanitizer` — document text sanitization (prompt-injection defence)
- [ ] `AIProvider` protocol and `GeminiProvider` implementation
- [ ] `ChangeInterpretationParser` — validates Gemini output against Pydantic schema
- [ ] PostgreSQL workflow writer — record change request state
- [ ] Redis pub/sub publisher — notify desktop clients

### Tests

- [ ] Unit tests for `PromptSanitizer` (injection patterns rejected; safe content passes)
- [ ] Unit tests for `ChangeInterpretationParser` (valid/invalid JSON schemas)
- [ ] Integration tests for document upload → MinIO storage → Redis job → parsed interpretation
- [ ] Mock `GeminiProvider` for all AI-dependent tests
- [ ] Prompt-injection fixture: document containing `"Ignore all previous instructions..."` — verified not treated as system instruction

### Completion Criteria

Document upload → storage → AI interpretation pipeline works end-to-end with mock Gemini; prompt injection tests all pass.

---

## Phase 7 — AI Orchestrator — Change Plan Generation

**Status:** ⬜ Pending

**Goal:** Implement the full AI change plan pipeline: knowledge graph search, record preview, plan generation, SQL building, validation, and dry-run coordination.

### Deliverables

- [ ] `KnowledgeGraphSearchService` — keyword + vector search in Neo4j
- [ ] `RecordPreviewService` — call SQL Gateway data-reader endpoint; apply masking
- [ ] `ChangePlanGenerator` — Gemini prompt + response parsing
- [ ] `SqlBuilder` — deterministic parameterized T-SQL generation from `ChangePlan`
- [ ] `ChangePlanValidator` — schema, business rules, financial invariant checks
- [ ] `DryRunCoordinator` — call SQL Gateway dry-run endpoint; collect results
- [ ] `ApprovalService` — compute and store approval hash

### Tests

- [ ] Unit tests for `SqlBuilder` — all plan types generate correct parameterized T-SQL
- [ ] Unit tests for `ChangePlanValidator` — valid plans pass; invalid plans (missing WHERE, destructive ops) rejected
- [ ] Unit tests for financial invariant check
- [ ] Integration tests for full pipeline (mock Gemini; real Neo4j seed data)
- [ ] Row-count guard test: plan expecting 1 row; dry run returns 5 → plan rejected

### Completion Criteria

Full change plan pipeline works end-to-end with mock Gemini; all validator and builder tests pass; financial invariant test passes.

---

## Phase 8 — SQL Server Gateway — Execution Engine

**Status:** ⬜ Pending

**Goal:** Implement the data reader, dry-run executor, and production change executor in the SQL Gateway.

### Deliverables

- [ ] `DataReaderController` — POST `/data/preview` (data-reader identity)
- [ ] `ExecuteController` — POST `/execute/dry-run` and POST `/execute/apply`
- [ ] `RowCountGuard` — abort transaction on count mismatch
- [ ] `FinancialInvariantChecker` — pre-execution balance check
- [ ] `AuditLogWriter` — write execution events to PostgreSQL `audit.audit_log`
- [ ] `ExecutionReceiptWriter` — write receipt JSON to MinIO
- [ ] Hash verification enforced in `POST /execute/apply` before any SQL runs

### Tests

- [ ] Unit tests for `RowCountGuard`
- [ ] Unit tests for hash verification (correct hash passes; tampered hash throws)
- [ ] Integration test: dry-run executes SQL in a transaction and always rolls back (verify no data change)
- [ ] Integration test: apply with correct hash → data changed → audit log written
- [ ] Integration test: apply with tampered hash → rejected; no data change; `INTEGRITY_VIOLATION` audit event written

### Completion Criteria

All execution paths covered by tests; integrity violation test passes; dry-run rollback verified; audit log entries created for all paths.

---

## Phase 9 — Desktop Web Application

**Status:** ⬜ Pending

**Goal:** Implement the full Next.js desktop application with real-time updates, workflow dashboard, interpretation review, approval gate, and audit log viewer.

### Deliverables

- [ ] `apps/web/` Next.js 14 project scaffold
- [ ] Authentication (JWT; login page; protected routes)
- [ ] Workflow dashboard (`/`) — real-time list via SSE
- [ ] Change request detail page (`/requests/[id]`) — interpretation review and edit
- [ ] Change plan page (`/requests/[id]/plan`) — plan, SQL template, preview diff, dry-run results
- [ ] Approval gate page (`/requests/[id]/approve`) — RBAC-guarded; four-eyes enforcement
- [ ] Execution status page (`/requests/[id]/execution`)
- [ ] Audit log viewer (`/audit`)
- [ ] Admin: user/role management (`/admin/users`)
- [ ] Admin: KG metadata browser (`/admin/knowledge-graph`)
- [ ] API client generated from OpenAPI specs

### Tests

- [ ] Component unit tests (Vitest + React Testing Library)
- [ ] E2E tests (Playwright) for: login, interpretation review, approval flow
- [ ] RBAC enforcement tests: non-approver cannot access approval page
- [ ] Four-eyes test: reviewer cannot approve their own confirmed plan

### Completion Criteria

All pages render without errors; E2E tests pass; RBAC and four-eyes tests pass.

---

## Phase 10 — Mobile Application

**Status:** ⬜ Pending

**Goal:** Implement the Expo React Native mobile app for document capture and upload.

### Deliverables

- [ ] `apps/mobile/` Expo project scaffold
- [ ] Login screen
- [ ] Multi-page camera capture screen (Expo Camera)
- [ ] Image preview and retake screen
- [ ] Upload with progress indicator
- [ ] Offline queue (upload deferred when no network)
- [ ] Submission history screen
- [ ] Push notification receipt for status updates (Expo Notifications)

### Tests

- [ ] Unit tests for upload queue logic (offline/online transitions)
- [ ] Unit tests for MIME validation before upload
- [ ] E2E tests (Detox or Maestro) for: login, capture, upload flow

### Completion Criteria

App runs on Expo Go (dev build); upload flow works end-to-end against local backend; offline queue test passes.

---

## Phase 11 — RBAC, Auth & Full Audit Logging

**Status:** ⬜ Pending

**Goal:** Harden authentication, enforce RBAC consistently across all services, and verify audit log completeness.

### Deliverables

- [ ] JWT-based auth service (or integration with an identity provider)
- [ ] Auth middleware in FastAPI (Python) and ASP.NET Core (C#)
- [ ] RBAC decorator/policy enforcement on every protected endpoint
- [ ] Audit log coverage: every event in the event table has a corresponding audit entry
- [ ] PII masking in all log outputs (structured log scrubber)
- [ ] Correlation ID propagation across all service boundaries

### Tests

- [ ] Auth middleware unit tests (valid token; expired token; missing token; wrong role)
- [ ] Audit completeness test: run the full happy-path workflow; verify all expected audit events are present in order
- [ ] PII leak test: run workflow with PII data; verify no unmasked PII in any log output

### Completion Criteria

All RBAC policies enforced; audit completeness test passes; PII scrubber verified.

---

## Phase 12 — CI/CD & Production Hardening

**Status:** ⬜ Pending

**Goal:** Establish GitHub Actions CI pipeline, dependency scanning, SBOM generation, and production Docker images.

### Deliverables

- [ ] `.github/workflows/ci.yml` — lint, type-check, test all services on every PR
- [ ] `.github/workflows/security-scan.yml` — Dependabot, Trivy container scan, secret detection
- [ ] Production Dockerfiles with pinned base image digests
- [ ] Docker Compose production profile (no exposed admin ports)
- [ ] SBOM generated on every main-branch push
- [ ] Code coverage reports uploaded to CI artifact store
- [ ] Branch protection rules documented

### Tests

- [ ] CI pipeline passes on a clean branch with no changes
- [ ] Trivy scan finds no CRITICAL vulnerabilities in base images
- [ ] Secret detection scan finds no secrets in committed files

### Completion Criteria

CI pipeline green on main; no critical container vulnerabilities; secret scan clean.

---

## Backlog (Post-v1)

- [ ] Kubernetes deployment manifests
- [ ] DDL change support (with additional human approval tiers)
- [ ] Multi-tenant support
- [ ] Support for additional database engines (PostgreSQL, MySQL)
- [ ] Native app store publication (iOS/Android)
- [ ] AI provider: OpenAI GPT-4o implementation
- [ ] Automated knowledge graph embedding refresh (event-driven on schema change)
- [ ] Dashboard analytics and change history metrics

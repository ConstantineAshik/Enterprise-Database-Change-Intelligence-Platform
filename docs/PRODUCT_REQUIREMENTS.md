# Product Requirements — Enterprise Database Change Intelligence Platform

**Version:** 1.0.0-draft
**Date:** 2026-07-14
**Status:** Under Review

---

## 1. Purpose and Scope

This document defines the functional and non-functional requirements for the Enterprise Database Change Intelligence Platform (EDCIP). The system assists database administrators and data engineers in safely applying database changes by capturing paper-based or photographed change requests, interpreting them with AI assistance, mapping them to the production SQL Server schema, generating safe parameterized SQL, and executing only after full human approval.

---

## 2. Stakeholders

| Role | Responsibilities |
|---|---|
| **Mobile Operator** | Photographs and uploads change-request documents from the field |
| **Change Reviewer** | Inspects and corrects the AI-extracted change interpretation |
| **Change Approver** | Reviews the validated change plan and approves or rejects execution |
| **DBA / Change Executor** | Monitors execution; receives audit notifications |
| **System Administrator** | Manages users, roles, and system configuration |
| **Auditor** | Reads audit logs; cannot modify data |

---

## 3. Functional Requirements

### 3.1 Document Capture (Mobile)

| ID | Requirement |
|---|---|
| FR-MOB-01 | The mobile app SHALL allow a user to capture one or more photographs of a change document using the device camera. |
| FR-MOB-02 | The mobile app SHALL display a preview of each captured image and allow retake before submission. |
| FR-MOB-03 | The mobile app SHALL upload confirmed images to the backend in a single multi-part request over TLS. |
| FR-MOB-04 | The mobile app SHALL display upload progress and receive a submission confirmation with a correlation ID. |
| FR-MOB-05 | The mobile app SHALL support offline queueing of uploads when network connectivity is unavailable. |
| FR-MOB-06 | The mobile app SHALL require authenticated login before capturing or uploading documents. |

### 3.2 Document Ingestion (Backend)

| ID | Requirement |
|---|---|
| FR-ING-01 | The backend SHALL accept multi-page document uploads (JPEG, PNG, PDF) up to 50 MB per submission. |
| FR-ING-02 | The backend SHALL store each uploaded document in MinIO object storage with a unique, content-addressed key. |
| FR-ING-03 | The backend SHALL record document metadata (uploader, timestamp, file hash, correlation ID) in PostgreSQL. |
| FR-ING-04 | The backend SHALL publish a job message to Redis upon successful storage. |
| FR-ING-05 | Uploaded documents SHALL be treated as untrusted input at all times. |
| FR-ING-06 | The system SHALL scan uploaded documents for malicious content (MIME validation, magic-byte check). |

### 3.3 AI Document Interpretation

| ID | Requirement |
|---|---|
| FR-AI-01 | The AI orchestrator SHALL retrieve document images from MinIO using a signed URL with a short TTL. |
| FR-AI-02 | The AI orchestrator SHALL submit images to Gemini with a system prompt that strictly scopes the task to structured data extraction only. |
| FR-AI-03 | Gemini's output SHALL be parsed into a validated `ChangeInterpretation` JSON schema before any further processing. |
| FR-AI-04 | Any text in the document that resembles prompt-injection instructions SHALL be sanitized before inclusion in any AI prompt. |
| FR-AI-05 | The AI orchestrator SHALL expose a correctable interpretation — the human reviewer may edit any field. |
| FR-AI-06 | The system SHALL record the raw Gemini response alongside the parsed interpretation for audit purposes. |
| FR-AI-07 | The AI provider SHALL be abstracted behind an interface; Gemini is the first concrete implementation. |

### 3.4 Knowledge Graph Search

| ID | Requirement |
|---|---|
| FR-KG-01 | The system SHALL maintain a Neo4j knowledge graph containing metadata for all SQL Server objects: tables, columns, data types, nullability, default values, primary keys, foreign keys, unique constraints, indexes, views, stored procedures, functions, triggers, and inter-object dependencies. |
| FR-KG-02 | Upon receiving a confirmed `ChangeInterpretation`, the system SHALL query the knowledge graph to identify candidate database objects. |
| FR-KG-03 | Graph search SHALL use a combination of keyword, semantic embedding, and relationship traversal strategies. |
| FR-KG-04 | The system SHALL return a ranked list of candidate objects with confidence scores to the AI orchestrator. |
| FR-KG-05 | The knowledge graph SHALL be refreshed on a configurable schedule from the SQL Server metadata reader. |

### 3.5 Record Location (Read-Only Gateway)

| ID | Requirement |
|---|---|
| FR-RO-01 | After object identification, the system SHALL use the SQL Server gateway's data-reader identity to fetch a small sample of candidate records matching the stated change conditions. |
| FR-RO-02 | The data-reader identity SHALL have `SELECT`-only permissions and no `INSERT`, `UPDATE`, `DELETE`, or DDL permissions. |
| FR-RO-03 | Sensitive column values (PII, financial data) SHALL be masked before returning results to the AI orchestrator or the UI. |
| FR-RO-04 | The number of rows retrieved for preview SHALL be bounded (default: 100 rows). |

### 3.6 Change Plan Generation

| ID | Requirement |
|---|---|
| FR-CPG-01 | Gemini SHALL receive only: the confirmed `ChangeInterpretation`, relevant knowledge graph metadata, and masked sample records. It SHALL NOT receive credentials or raw schema DDL. |
| FR-CPG-02 | Gemini SHALL produce a `ChangePlan` JSON document describing the intended operation(s) in structured terms (target object, operation type, filter conditions, new values, expected row count). |
| FR-CPG-03 | The `ChangePlan` SHALL NOT contain raw SQL. SQL generation is the sole responsibility of the deterministic SQL builder. |
| FR-CPG-04 | The AI orchestrator SHALL validate the `ChangePlan` schema before proceeding. |
| FR-CPG-05 | The system SHALL support multi-statement change plans (ordered sequence of operations). |

### 3.7 SQL Generation and Validation

| ID | Requirement |
|---|---|
| FR-SQL-01 | The SQL builder SHALL generate only parameterized T-SQL templates from the validated `ChangePlan`. |
| FR-SQL-02 | All `UPDATE` and `DELETE` statements SHALL require explicit `WHERE` conditions referencing at least one indexed column. |
| FR-SQL-03 | All `UPDATE` and `DELETE` statements SHALL include an expected row count; execution SHALL abort if actual row count differs. |
| FR-SQL-04 | Destructive DDL commands (`DROP TABLE`, `TRUNCATE`, `DROP DATABASE`, etc.) SHALL be prohibited by a static blocklist. |
| FR-SQL-05 | The static validator SHALL check generated SQL against the knowledge graph schema before proceeding. |
| FR-SQL-06 | Financial columns (identified by metadata tags in the knowledge graph) SHALL trigger an additional business-invariant check (e.g., balance conservation, non-negative constraint). |

### 3.8 Preview and Dry Run

| ID | Requirement |
|---|---|
| FR-PRE-01 | The system SHALL display a before-and-after data diff to the reviewer before approval is requested. |
| FR-PRE-02 | The system SHALL execute a rollback-only dry run of the generated SQL inside a transaction that is always rolled back. |
| FR-PRE-03 | Dry run results (row counts, constraint violations, errors) SHALL be displayed to the reviewer. |
| FR-PRE-04 | A change plan that fails the dry run SHALL NOT be promotable to approval without manual override with documented justification. |

### 3.9 Human Approval

| ID | Requirement |
|---|---|
| FR-APR-01 | Only a user with the `approver` role may approve a change plan. |
| FR-APR-02 | At approval time, the system SHALL compute and store a SHA-256 hash over the canonical JSON of the `ChangePlan`, the parameterized SQL template, and the bound parameters. |
| FR-APR-03 | The approver SHALL be shown the full plan, SQL template, parameters, preview diff, and dry-run results before approving. |
| FR-APR-04 | Approval SHALL require explicit acknowledgement of the expected row count and affected objects. |
| FR-APR-05 | A `Change Reviewer` and a `Change Approver` SHOULD be different people (four-eyes principle). This SHALL be enforced by the system when the organization policy requires it. |

### 3.10 Production Execution

| ID | Requirement |
|---|---|
| FR-EXE-01 | Execution SHALL be performed exclusively by the ASP.NET Core SQL Server gateway using the `change-executor` identity. |
| FR-EXE-02 | Before execution, the gateway SHALL recompute the cryptographic hash of the plan and verify it matches the stored approval hash. |
| FR-EXE-03 | The gateway SHALL execute the exact approved parameterized SQL template with the approved parameters — no substitutions. |
| FR-EXE-04 | Execution SHALL occur within a transaction; a row-count mismatch SHALL trigger immediate rollback. |
| FR-EXE-05 | Post-execution, the gateway SHALL record the actual row counts and execution duration in the audit log. |
| FR-EXE-06 | A machine-readable execution receipt (JSON) SHALL be stored in MinIO alongside the original document. |

### 3.11 Audit Logging

| ID | Requirement |
|---|---|
| FR-AUD-01 | Every user action and system event SHALL be recorded in an append-only audit log in PostgreSQL. |
| FR-AUD-02 | Audit entries SHALL include: event type, actor identity, correlation ID, timestamp (UTC), IP address, and a sanitized event payload. |
| FR-AUD-03 | Audit entries SHALL NOT contain sensitive data values (they may reference masked or hashed values). |
| FR-AUD-04 | Auditors SHALL be able to reconstruct the full lifecycle of any change request from the audit log. |
| FR-AUD-05 | Audit records SHALL be immutable; no service has `UPDATE` or `DELETE` permission on the audit table. |

### 3.12 Real-Time Desktop Notifications

| ID | Requirement |
|---|---|
| FR-WEB-01 | The desktop web app SHALL display incoming change requests in real time via WebSocket or Server-Sent Events. |
| FR-WEB-02 | The desktop web app SHALL show the current status of each change request in a workflow dashboard. |
| FR-WEB-03 | The desktop web app SHALL support filtering and searching change requests by date, status, submitter, and target object. |

---

## 4. Non-Functional Requirements

### 4.1 Performance

| ID | Requirement |
|---|---|
| NFR-PERF-01 | Document upload acknowledgement SHALL complete within 5 seconds for documents up to 10 MB on a 10 Mbps connection. |
| NFR-PERF-02 | AI interpretation SHALL complete within 30 seconds for a 5-page document under normal load. |
| NFR-PERF-03 | Knowledge graph search SHALL return results within 3 seconds for queries matching up to 50 candidate objects. |
| NFR-PERF-04 | Before/after preview generation SHALL complete within 10 seconds for plans affecting up to 100 rows. |

### 4.2 Reliability

| ID | Requirement |
|---|---|
| NFR-REL-01 | The system SHALL achieve 99.5% monthly uptime for the desktop web and API services. |
| NFR-REL-02 | Failed AI orchestration jobs SHALL be retried up to 3 times with exponential back-off before moving to a dead-letter queue. |
| NFR-REL-03 | Document uploads SHALL be idempotent; re-uploading an identical document SHALL return the existing correlation ID. |

### 4.3 Security

Security requirements are fully specified in [SECURITY_MODEL.md](SECURITY_MODEL.md). Key headlines:

- Least-privilege database identities
- No secrets in Git
- Parameterized SQL only
- Cryptographic approval hashing
- Prompt-injection defence
- PII masking in AI prompts and logs
- RBAC across all services

### 4.4 Observability

| ID | Requirement |
|---|---|
| NFR-OBS-01 | All services SHALL emit structured JSON logs with correlation IDs. |
| NFR-OBS-02 | All services SHALL expose Prometheus-compatible health and metrics endpoints. |
| NFR-OBS-03 | Distributed traces SHALL be propagated using OpenTelemetry across service boundaries. |

### 4.5 Maintainability

| ID | Requirement |
|---|---|
| NFR-MNT-01 | All service-to-service contracts SHALL be defined as OpenAPI 3.1 specifications. |
| NFR-MNT-02 | Overall unit test coverage SHALL be ≥ 80%; critical security paths SHALL be ≥ 95%. |
| NFR-MNT-03 | Every CI pipeline run SHALL enforce linting, type checking, and the full test suite. |

### 4.6 Accessibility

| ID | Requirement |
|---|---|
| NFR-ACC-01 | The desktop web application SHALL conform to WCAG 2.1 Level AA. |

---

## 5. Constraints

- The system SHALL NOT access or modify production databases during development.
- The monorepo MUST be buildable by any developer with Docker Desktop and the language runtimes listed in the README.
- Gemini API calls MUST be routable through a configurable base URL to support enterprise proxy environments.

---

## 6. Out of Scope (v1)

- Automatic schema migrations (DDL changes are blocked)
- Multi-tenant SaaS deployment
- Support for database engines other than SQL Server
- Native iOS/Android app store publication (Expo development builds only in v1)

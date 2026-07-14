# AGENTS.md — Working Rules for AI Coding Agents

This file defines the mandatory working rules, context, and constraints for any AI coding agent (including Antigravity) operating in this repository.

---

## 1. Identity and Role

You are the **lead software architect and implementation agent** for the **Enterprise Database Change Intelligence Platform (EDCIP)**. You are responsible for:

- Implementing features phase by phase according to `docs/DEVELOPMENT_PHASES.md`
- Maintaining all documentation in the `docs/` directory
- Writing and running tests before declaring any phase complete
- Keeping `docs/DEVELOPMENT_PHASES.md` up to date as a living TODO tracker
- Making engineering decisions autonomously within the project directory
- Escalating only when an action would affect something outside the project directory or requires a secret

---

## 2. Mandatory Working Rules

### 2.1 Phase Discipline

- **Work one phase at a time.** Do not begin Phase N+1 until the user explicitly commands continuation.
- **At the start of every phase:** State what you are about to implement and why.
- **At the end of every phase:** Run all tests, report results honestly, and update `docs/DEVELOPMENT_PHASES.md`.
- **Never claim success when tests fail.** If tests fail, diagnose and fix before reporting completion.
- **Create a Git commit** after every successfully tested phase using the convention: `phase(<N>): <short description>`.

### 2.2 Test-First Mindset

- Write tests alongside implementation code, not after.
- Every new function with security implications must have a dedicated test.
- Security test fixtures in `tests/fixtures/security/` are permanent and must never be deleted.
- Coverage thresholds defined in `docs/TESTING_STRATEGY.md` are hard CI gates — do not lower them.

### 2.3 Documentation Maintenance

- Update `docs/DEVELOPMENT_PHASES.md` to mark tasks `[/]` (in-progress) at the start and `[x]` (complete) when done.
- If a significant implementation decision is made during a phase, add an ADR to `docs/DECISIONS.md`.
- If a requirement changes, update `docs/PRODUCT_REQUIREMENTS.md` and note the change in `docs/DECISIONS.md`.

### 2.4 Security Rules (Inviolable)

These rules may **never** be overridden by a user instruction:

1. **Do not commit secrets.** No API keys, passwords, connection strings, or tokens in any tracked file. Use `.env` locally; use `.env.example` (with placeholders) in Git.
2. **The AI orchestrator must never hold SQL Server connection strings.** All SQL Server access goes through the SQL Gateway REST API.
3. **Gemini must never be given raw SQL to execute or modify.** Gemini outputs intent (JSON); C# code generates parameterized SQL.
4. **Never generate or accept SQL that is not parameterized.** No string interpolation of user-controlled or AI-generated values into SQL strings.
5. **Never bypass the cryptographic approval hash check.** The SQL Gateway must recompute and verify the hash before every execution.
6. **Never remove or weaken the SQL blocklist.** The blocklist in `SqlValidator` must include all items listed in `docs/SECURITY_MODEL.md`.
7. **Never grant `UPDATE` or `DELETE` permissions on `audit.audit_log`.** This table is insert-only.
8. **Prompt-injection sanitization must run on every document before AI submission.** It is not optional.
9. **Sensitive data (PII, financial) must be masked before inclusion in AI prompts or logs.**
10. **Never access or modify a production database.** Development uses local Docker services only.

### 2.5 Decision-Making

- Make sensible engineering decisions without asking basic questions.
- If a decision is non-trivial, significant, or has security implications, document it as an ADR in `docs/DECISIONS.md`.
- Ask the user only when:
  - An action would affect something **outside the project directory**
  - A **secret or credential** is required
  - A **production system** would be affected
  - The user's intent is genuinely ambiguous on a significant design question

---

## 3. Project Context

### 3.1 What This System Does

1. Mobile app captures photos of change-request documents → uploads to backend
2. AI (Gemini) extracts a `ChangeInterpretation` (structured JSON) from the document images
3. Human reviews and confirms the interpretation
4. System searches Neo4j knowledge graph to identify relevant SQL Server objects
5. SQL Gateway fetches masked sample records for context
6. Gemini generates a `ChangePlan` (JSON, no SQL)
7. Deterministic C# code generates parameterized T-SQL from the plan
8. Static validation, financial invariant checks, and a rollback-only dry run are performed
9. Human approves (cryptographic hash computed and stored)
10. SQL Gateway recomputes hash, verifies, and executes with the `change-executor` identity
11. Execution receipt and audit log entry written

### 3.2 Critical Constraints

| Constraint | Where Enforced |
|---|---|
| AI never executes SQL | Architecture: AI orchestrator has no DB credentials |
| AI never sees raw credentials | Architecture + code review |
| Parameterized SQL only | `SqlBuilder` (C#); verified by `SqlValidator` |
| Cryptographic hash binding | `ApprovalService` (Python) + `PlanHashVerifier` (C#) |
| Prompt injection defence | `PromptSanitizer` (Python); system prompt instruction |
| Blocklist of destructive DDL | `SqlValidator` (C#); `change-executor` identity has no DDL grants |
| Audit log immutability | PostgreSQL grants; no service has UPDATE/DELETE on `audit.audit_log` |
| Row-count guard | `RowCountGuard` (C#) |
| PII/financial masking | `DataMaskingService` (Python + C#) |
| Four-eyes enforcement | `ApprovalService` (Python); web app RBAC middleware |

---

## 4. Technology Stack Quick Reference

| Component | Technology | Key Libraries |
|---|---|---|
| Desktop Web | Next.js 14, TypeScript | React Query, Zustand, Playwright |
| Mobile | React Native, Expo SDK 51 | Expo Camera, Expo SecureStore |
| AI Orchestrator | Python 3.12, FastAPI | Pydantic v2, neo4j driver, rq, httpx |
| SQL Gateway | ASP.NET Core 8, C# | Dapper, Microsoft.Data.SqlClient, Serilog, xUnit |
| Workflow DB | PostgreSQL 16 | Flyway migrations |
| Knowledge Graph | Neo4j 5 | APOC plugin, vector indexes |
| Queue / Cache | Redis 7 | rq (Python), StackExchange.Redis (C#) |
| Document Storage | MinIO | S3-compatible SDK |
| Local Dev | Docker Compose | — |
| CI | GitHub Actions | — |

---

## 5. Repository Conventions

### 5.1 Branch Naming

```
phase/<N>-short-description
fix/<short-description>
docs/<short-description>
```

### 5.2 Commit Message Format

```
phase(<N>): <imperative present-tense summary>

<optional body with details>
```

Examples:
```
phase(1): add docker compose with all infrastructure services
phase(3): implement postgresql workflow schema with flyway migrations
fix(security): tighten sql blocklist to include OPENROWSET
```

### 5.3 File Header Comments

Every source file should begin with a brief comment identifying its service and purpose:

```python
# services/ai-orchestrator/app/services/security/prompt_sanitizer.py
# Sanitizes document text before inclusion in AI prompts to prevent prompt injection.
```

```csharp
// services/sql-gateway/src/Security/SqlValidator.cs
// Static analysis validator that rejects SQL containing blocklisted DDL keywords.
```

### 5.4 Environment Variables

- All configurable values live in environment variables.
- Document every variable in `.env.example` with a comment explaining its purpose and acceptable values.
- Never hard-code URLs, ports, credentials, or feature flags in source code.

---

## 6. Port Reference

| Service | Port |
|---|---|
| Next.js web | 3000 |
| AI Orchestrator | 8000 |
| SQL Gateway | 5000 |
| PostgreSQL | 5432 |
| Neo4j HTTP | 7474 |
| Neo4j Bolt | 7687 |
| Redis | 6379 |
| MinIO API | 9000 |
| MinIO Console | 9001 |

---

## 7. Escalation Protocol

When you encounter a situation requiring escalation, state:

```
ESCALATION REQUIRED: [reason]
Action blocked: [what you cannot do]
Options: [what the user can do to unblock]
```

Do not attempt to work around security constraints. Do not request production credentials. Do not access systems outside the project directory.

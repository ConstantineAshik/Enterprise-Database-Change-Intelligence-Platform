# Enterprise Database Change Intelligence Platform

> **Status:** Pre-development — architecture and documentation phase complete.

An enterprise-grade, AI-assisted system that converts paper or photographed database-change documents into validated, audited, human-approved SQL changes — without ever granting the AI direct access to production credentials or the ability to execute SQL.

---

## Table of Contents

- [Overview](#overview)
- [Key Capabilities](#key-capabilities)
- [Repository Structure](#repository-structure)
- [Technology Stack](#technology-stack)
- [Quick Start (Local Development)](#quick-start-local-development)
- [Documentation](#documentation)
- [Development Phases](#development-phases)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

---

## Overview

A mobile operator photographs one or more pages of a database-change request document. After the mobile app confirms the upload, the backend stores the document in MinIO object storage, publishes a job to Redis, and an AI orchestration service picks it up.

**Gemini** (via an AI provider abstraction layer) analyzes the document images and extracts a structured change request. A human reviewer confirms or corrects the interpretation on the desktop web application.

The system then queries a **Neo4j knowledge graph** containing rich metadata for thousands of SQL Server objects (tables, columns, keys, views, stored procedures, functions, triggers, dependencies). Relevant objects are identified and a separate **read-only gateway** retrieves sample records for context.

Gemini produces a **structured change plan** (JSON, never raw SQL). The system validates the plan against business rules, generates **parameterized T-SQL templates**, performs static analysis, renders a before-and-after diff preview, executes a **rollback-only dry run** against a shadow schema, and awaits human approval.

After cryptographic signing of the approved plan, the **ASP.NET Core execution gateway** — and only it — runs the exact approved parameterized SQL against the target SQL Server database using the least-privileged `change-executor` identity.

---

## Key Capabilities

| Capability | Description |
|---|---|
| 📷 Document Ingestion | Mobile photo capture → MinIO → AI extraction |
| 🧠 AI Interpretation | Gemini extracts structured change requests from document images |
| 🕸️ Knowledge Graph Search | Neo4j graph of all SQL Server metadata; semantic + structural search |
| 📋 Change Plan Generation | AI produces JSON plan; deterministic code generates parameterized T-SQL |
| ✅ Multi-Layer Validation | Static analysis, business rules, expected row-count checks, financial guards |
| 👀 Before/After Preview | Data diff rendered before any approval |
| 🔄 Dry Run | Rollback-only transaction dry run against shadow schema |
| 🔐 Human Approval Gate | Cryptographic hash ties approval to exact plan + SQL template + parameters |
| ⚡ Safe Execution | Only ASP.NET Core gateway executes SQL; AI never touches production |
| 🗒️ Audit Trail | Every action is logged immutably with user, timestamp, and correlation ID |
| 🛡️ RBAC | Role-based access control across all services |

---

## Repository Structure

```
.
├── apps/
│   ├── web/                  # Next.js + TypeScript desktop application
│   └── mobile/               # React Native + Expo mobile application
├── services/
│   ├── ai-orchestrator/      # Python + FastAPI AI orchestration service
│   └── sql-gateway/          # ASP.NET Core + C# SQL Server gateway
├── packages/
│   ├── shared-types/         # Shared TypeScript types and OpenAPI contracts
│   └── ui-components/        # Shared React UI component library
├── infra/
│   ├── docker/               # Dockerfiles for each service
│   ├── docker-compose.yml    # Local development orchestration
│   └── k8s/                  # Kubernetes manifests (future)
├── scripts/                  # Developer utility scripts
├── docs/                     # Architecture and design documentation
├── .github/
│   └── workflows/            # GitHub Actions CI/CD pipelines
├── .env.example              # Environment variable template (no secrets)
├── AGENTS.md                 # Agent working rules and context
└── README.md
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Desktop UI | Next.js 14, TypeScript, React Query |
| Mobile App | React Native, Expo SDK 51 |
| AI Orchestration | Python 3.12, FastAPI, LangChain |
| SQL Server Gateway | ASP.NET Core 8, C#, Dapper |
| Workflow Database | PostgreSQL 16 |
| Knowledge Graph | Neo4j 5 |
| Queue & Cache | Redis 7 |
| Document Storage | MinIO |
| Local Dev | Docker Compose |
| AI Provider | Google Gemini (abstracted) |
| CI/CD | GitHub Actions |

---

## Quick Start (Local Development)

> Prerequisites: Docker Desktop, Node.js 20+, Python 3.12+, .NET 8 SDK, Git.

```bash
# 1. Clone the repository
git clone <repo-url>
cd enterprise-db-change-platform

# 2. Copy and configure environment variables
cp .env.example .env
# Edit .env with your local development values (no production secrets!)

# 3. Start infrastructure services
docker compose up -d postgres neo4j redis minio

# 4. Start application services (each in its own terminal or use the compose profile)
docker compose --profile app up

# 5. Access the applications
#   Desktop web:    http://localhost:3000
#   AI service:     http://localhost:8000/docs
#   SQL gateway:    http://localhost:5000/swagger
#   MinIO console:  http://localhost:9001
#   Neo4j browser:  http://localhost:7474
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for a full service diagram and port reference.

---

## Documentation

| Document | Purpose |
|---|---|
| [docs/PRODUCT_REQUIREMENTS.md](docs/PRODUCT_REQUIREMENTS.md) | Functional and non-functional requirements |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, service boundaries, data flows |
| [docs/SECURITY_MODEL.md](docs/SECURITY_MODEL.md) | Threat model, identity separation, security controls |
| [docs/DATABASE_KNOWLEDGE_GRAPH.md](docs/DATABASE_KNOWLEDGE_GRAPH.md) | Neo4j schema, indexing, and query patterns |
| [docs/DEVELOPMENT_PHASES.md](docs/DEVELOPMENT_PHASES.md) | Phased delivery plan and TODO tracker |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Architecture Decision Records (ADRs) |
| [docs/TESTING_STRATEGY.md](docs/TESTING_STRATEGY.md) | Testing pyramid, coverage targets, CI gates |
| [AGENTS.md](AGENTS.md) | Working rules and context for AI coding agents |

---

## Development Phases

See [docs/DEVELOPMENT_PHASES.md](docs/DEVELOPMENT_PHASES.md) for the full phased plan.

| Phase | Title | Status |
|---|---|---|
| 0 | Documentation & Repository Bootstrap | ✅ Complete |
| 1 | Infrastructure & Docker Compose | ⬜ Pending |
| 2 | Shared Types & OpenAPI Contracts | ⬜ Pending |
| 3 | PostgreSQL Workflow Schema | ⬜ Pending |
| 4 | Neo4j Knowledge Graph Schema & Seed | ⬜ Pending |
| 5 | SQL Server Gateway — Metadata Reader | ⬜ Pending |
| 6 | AI Orchestrator — Document Ingestion | ⬜ Pending |
| 7 | AI Orchestrator — Change Plan Generation | ⬜ Pending |
| 8 | SQL Server Gateway — Execution Engine | ⬜ Pending |
| 9 | Desktop Web Application | ⬜ Pending |
| 10 | Mobile Application | ⬜ Pending |
| 11 | RBAC, Auth & Audit Logging | ⬜ Pending |
| 12 | CI/CD & Production Hardening | ⬜ Pending |

---

## Contributing

1. Branch from `main` using the convention `phase/<N>-short-description`.
2. Follow the working rules in [AGENTS.md](AGENTS.md).
3. Every phase ends with a passing test suite and a signed Git commit.
4. PRs require at least one human reviewer and a passing CI pipeline.

---

## Security

- No secrets are ever committed to Git. Use `.env` locally and a secrets manager in production.
- Gemini receives only sanitized, masked metadata — never raw credentials or unrestricted DB access.
- All executable SQL is parameterized and hashed at approval time.
- See [docs/SECURITY_MODEL.md](docs/SECURITY_MODEL.md) for the full threat model.

**To report a vulnerability**, open a private security advisory on GitHub.

---

## License

Proprietary — All Rights Reserved.

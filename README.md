# Meridian — Multi-Tenant Enterprise Booking OS & Governed AI Copilot

> **Public Architecture Showcase (Zero Source Code)** — Clean Architecture, Mathematical Concurrency Guarantees, Fail-Closed Multi-Tenant Security & Zero Technical Debt.

[![Release](https://img.shields.io/badge/release-v3.0.0-0f766e.svg)]()
[![CI Gate](https://img.shields.io/badge/CI%20Verification-274%2F274%20Passing-15803d.svg)]()
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2016-45%20FORCE%20RLS%20Tables-1d4ed8.svg)]()
[![OpenAPI](https://img.shields.io/badge/OpenAPI%203.1-124%20Paths%20%7C%200%20Broken%20Refs-334155.svg)]()

**Meridian** is a production-grade, multi-tenant enterprise scheduling, immutable financial ledger, omnichannel messaging, and governed AI operations platform engineered as a strict TypeScript monorepo (`NestJS 11 + Fastify 5`, `Next.js 15 / React 19`, `PostgreSQL 16`, `Redis 7`, `PgBouncer`, `Nginx TLS 1.3`).

This repository exposes the **system architecture, sanitized Architecture Decision Records (ADRs), security invariants, and verified engineering metrics** while keeping proprietary source code in a private repository (`meridian-platform`).

---

## Verified Engineering Scorecard (`v3.0.0`)

| Engineering Pillar | Verified Metric | Enforcement Mechanism |
| :--- | :--- | :--- |
| **Automated Test Coverage** | **`274 / 274` Passing** (`262` Vitest in `90` files + `12` Real Chromium E2E) | Full GitHub Actions CI (`ubuntu-24.04`, `5m 35s`) |
| **Multi-Tenant DB Isolation** | **`45` `FORCE RLS` Tables** + `6` Control-Plane Tables, `16` Pure-LF Migrations | `app_runtime` (`NOSUPERUSER NOBYPASSRLS`) + 100-tenant 5-socket pool proof |
| **Financial & Audit Integrity** | **`8` Immutability Triggers** + Multi-Currency `bigint` `MoneyAmount` | `REVOKE UPDATE/DELETE` + `SQLSTATE 55000` triggers + zero float math |
| **Zero Double-Booking** | **`0` Overlaps** under `>= 100 RPS` contention | PostgreSQL `btree_gist` exclusion constraints (`23P01 -> 409`) |
| **Contract-First APIs** | **`112` Public Paths (`132` ops)** + **`12` Internal Paths** | OpenAPI `3.1.0` validator (`0` broken `$refs`) |
| **Edge & Frontend Security** | **Per-Request Nonce CSP**, `0` Browser Storage, Dual-Stage SSRF | Playwright E2E (`1440x900` & `360x800` RTL/LTR), `0` console/CSP errors |
| **Infrastructure & Modularity** | **`291` Infra Checks Green**, `OVER_450 = 0` (`618` files scanned) | `dependency-cruiser` (`0` violations) + live `app_backup` DR restore drill |

---

## High-Level System Architecture

```mermaid
flowchart TB
  subgraph Edge["Edge & Client Plane"]
    WebClients["White-Label Web / Customer PWA / Staff UI / Admin Plane"]
    Bots["Telegram & Bale Messengers"]
    Nginx["Nginx 1.27 TLS 1.3<br/>X-Forwarded-Host Stripping & /metrics Lockout"]
  end

  subgraph Apps["Stateless Application Plane (Horizontally Scalable)"]
    Web["@platform/web<br/>Next.js 15 App Router · Nonce CSP · Zero Storage"]
    Gateway["@platform/channel-gateway<br/>Zero-DB · Zero-Master-Key · 4-Step Jalali FSM"]
    API["@platform/api<br/>NestJS 11 + Fastify 5 · 23 Bounded Modules"]
    Worker["@platform/worker<br/>Outbox · Reminders · GCal Sync · Webhooks · MV Refresh"]
  end

  subgraph Data["Data, Ephemeral & Governance Plane"]
    PgBouncer["PgBouncer<br/>pool_mode=transaction"]
    PG[("PostgreSQL 16<br/>45 FORCE RLS Tables · 8 Immutability Triggers<br/>btree_gist · pg_trgm · mv_daily_tenant_metrics")]
    Redis[("Redis 7<br/>maxmemory-policy=noeviction<br/>Rate Limits · Nonces · MFA Replay")]
    AI["External OpenAI-Compatible LLM<br/>Dual-Stage SSRF + IP-Pinned TLS + PII Redaction"]
  end

  WebClients --> Nginx --> Web --> API
  Bots --> Nginx --> Gateway
  Gateway -- "HMAC-SHA256 + Timestamp + Atomic Nonce" --> API
  API --> Redis
  API --> PgBouncer --> PG
  Worker --> PgBouncer
  API -- "Advisory-Lock Budget Gate" --> AI
```

---

## Multi-Tenant Isolation & Transaction Pooling Flow

```mermaid
sequenceDiagram
  autonumber
  participant Client as Staff / Customer Request
  participant Guard as JWT + CSRF + RBAC Guards
  participant Pool as PgBouncer (transaction mode)
  participant PG as PostgreSQL 16 (app_runtime)

  Client->>Guard: HttpOnly __Host- Cookie + X-CSRF-Token
  Guard->>Pool: BEGIN transaction
  Pool->>PG: SET LOCAL app.current_tenant_id = '<tenant_uuid>'
  Note over PG: FORCE ROW LEVEL SECURITY active<br/>app_runtime has NOSUPERUSER & NOBYPASSRLS
  PG->>PG: Composite FK (tenant_id, id) + btree_gist overlap check
  PG-->>Pool: COMMIT (SET LOCAL automatically discarded)
  Pool-->>Client: RFC 9457 Response + W3C traceparent
```

---

## Governed AI Operations Copilot Pipeline

```mermaid
flowchart LR
  Req["Tenant Staff / Customer Query"] --> Kill["Kill Switch & RBAC Gate"]
  Kill --> Redact["Pre-Egress PII Redactor<br/>(Mobile, Email, National ID, Card)"]
  Redact --> RAG["PG16 pg_trgm Tenant-Isolated RAG<br/>(Under FORCE RLS, Zero pgvector)"]
  RAG -- "No Grounded Match" --> Fallback["Deterministic Receptionist Handoff"]
  RAG -- "Grounded Citations" --> Budget["pg_advisory_xact_lock<br/>Worst-Case Reserve + Immutable ai_usage_ledger"]
  Budget -- "Budget Exceeded" --> Reject["HTTP 403 ai-budget-exceeded"]
  Budget -- "Within Cap" --> SSRF["Dual-Stage SSRF Guard + Allowlist<br/>+ IP-Pinned TLS + Circuit Breaker"]
  SSRF --> Reconcile["Append-Only :reconcile Delta Row"]
```

---

## Architecture Decision Records (Sanitized Public Summaries)

| # | ADR | Core Engineering Guarantees |
| :-: | :--- | :--- |
| 01 | [Multi-Tenant `FORCE RLS`, `btree_gist` & PgBouncer Transaction Pooling](docs/adr/01-multi-tenant-force-rls-gist-pgbouncer.md) | 45 `FORCE RLS` tables, least-privilege roles, mathematical overlap exclusion, 100-tenant pool proof |
| 02 | [Zero-Downtime Multi-Currency Expand/Contract & Immutable Ledger](docs/adr/02-multi-currency-immutable-ledger.md) | Integer `bigint` `MoneyAmount`, PG16 metadata-only expansion, `NOT VALID` constraints, append-only ledger |
| 03 | [Zero-DB, Topology-Agnostic Omnichannel Channel Gateway](docs/adr/03-zero-db-channel-gateway.md) | Zero DB drivers/master keys at edge, `HMAC-SHA256` internal bridge, atomic nonce replay defense |
| 04 | [SaaS Control Plane, White-Label Domains & Dual-Stage SSRF Webhooks](docs/adr/04-saas-control-plane-whitelabel-webhooks.md) | Isolated admin plane, RFC 6238 TOTP MFA, DNS TXT custom domains, dual-stage SSRF + circuit breaker |
| 05 | [Governed AI Operations Copilot & Serialized FinOps Budget Cutoff](docs/adr/05-governed-ai-copilot-finops-lock.md) | Tenant-isolated `pg_trgm` RAG, explainable No-Show risk, PII redaction, advisory-lock budget lock |

---

## Load SLO Profiles (`k6`) & Production Topologies

- **Topologies:** Single-Node hardened Compose (`read_only`, `cap_drop: ALL`), Split-Edge (`nginx` + `channel-gateway` isolated from core DB), and High-Scale overlay (`PgBouncer` transaction pooling + multi-replica `api`/`worker`).
- **Load SLO Suites:**
  - **Read SLO:** `>= 500 RPS` sustained (`p95 < 200ms`, `p99 < 500ms`, `failed < 0.5%`, `5xx == 0`).
  - **Booking Contention:** `>= 100 RPS` hot-slot contention (`p95 < 200ms`, `5xx == 0`, **`double_booking_count == 0`**).
  - **Mixed Campaign:** Concurrent `500 Read + 100 Write RPS` with W3C `traceparent` propagation.

## UI Showcase Plan

See [assets/screenshots/README.md](assets/screenshots/README.md) for the 6-screen desktop (`1440x900`) and mobile RTL (`360x800`) synthetic demo capture blueprint (`noor-clinic`).
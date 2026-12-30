<div align="center">

<h1 align="center">Meridian | Multi-Tenant Enterprise Booking OS & Governed AI Copilot</h1>

<h3 align="center"><i>Public Architecture Showcase — Fail-Closed Multi-Tenant Security, Immutable Ledger & Zero Technical Debt</i></h3>

<p align="center">
  <a href="https://mahdi-portfolio-cyan.vercel.app/"><strong>Portfolio &amp; Engineering Profile</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v4.1.0-0f766e?style=for-the-badge" alt="Release v4.1.0" />
  <img src="https://img.shields.io/badge/Tests-384%2F384%20Passing-15803d?style=for-the-badge" alt="Tests 384/384 Passing" />
  <img src="https://img.shields.io/badge/CI-ubuntu--24.04%20%2B%20CodeQL%20v4-1d4ed8?style=for-the-badge" alt="CI ubuntu-24.04 + CodeQL v4" />
  <img src="https://img.shields.io/badge/FORCE%20RLS-55%20Tables-0f172a?style=for-the-badge" alt="FORCE RLS 55 Tables" />
  <img src="https://img.shields.io/badge/Source-Private%20%7C%20Showcase%20Public-475569?style=for-the-badge" alt="Source Private / Showcase Public" />
</p>

</div>

> **Executive Summary:** **Meridian** (`v4.1.0`) is a multi-tenant enterprise scheduling, immutable multi-currency ledger, omnichannel messaging, Enterprise OIDC SSO / Partner API, and FinOps-governed AI operations platform engineered as a strict TypeScript monorepo (`NestJS 11.2 + Fastify 5.12`, `Next.js 15.5 / React 19.2`, `PostgreSQL 16.16`, `PgBouncer 1.23.1`, `Redis 7`, `Nginx 1.27 TLS 1.3`). This public repository publishes the verified system architecture, sanitized Architecture Decision Records (ADRs), security invariants, live `k6`/DR/launch-kit verification evidence, and synthetic UI captures while keeping proprietary application source code strictly inside a private commercial repository.

<div align="center">
  <br />
  <a href="#ui-showcase"><strong>🖼️ Live UI Showcase</strong></a>
  &nbsp; | &nbsp;
  <a href="#english-version"><strong>🇺🇸 Read Documentation in English</strong></a>
  &nbsp; | &nbsp;
  <a href="#persian-version"><strong>🇮🇷 مطالعه مستندات معماری به زبان فارسی</strong></a>
  <br /><br />
</div>

<a name="ui-showcase"></a>

## Live Product Showcase (`noor-clinic` Synthetic Demo)

Captured directly from the production Next.js 15 build (`next start` with per-request Nonce CSP) backed by live PostgreSQL 16 `FORCE RLS` and synthetic `seed:demo` fixtures ([capture specification](assets/screenshots/README.md)):

| White-Label Booking Portal — Desktop (`1440×900`) | Mobile RTL Responsive View (`360×800`) |
| :---: | :---: |
| ![Public Booking Portal Desktop](assets/screenshots/01-public-booking-portal.png) | ![Public Booking Portal Mobile RTL](assets/screenshots/01b-public-booking-mobile-rtl.png) |
| **Operational Timeline (`/dashboard/bookings`)** | **Governed AI & Explainable No-Show (`/dashboard/ai`)** |
| ![Operational Timeline](assets/screenshots/02-operational-timeline.png) | ![Governed AI Copilot](assets/screenshots/03-governed-ai-copilot.png) |
| **Multi-Currency Reports (`/dashboard/reports`)** | **Encrypted Vault & Enterprise Settings (`/dashboard/settings`)** |
| ![Financial Reports](assets/screenshots/04-financial-reports.png) | ![Enterprise Settings Vault](assets/screenshots/05-enterprise-settings-vault.png) |

<details>
<summary><strong>View Isolated SaaS Super-Admin Control Plane (<code>/admin</code>)</strong></summary>
<br />

![Super-Admin Control Plane](assets/screenshots/06-super-admin-plane.png)

</details>

<a name="english-version"></a>

---

## 1. Verified Engineering Scorecard (`v4.1.0`)

> **Verified Against Private Baseline `v4.1.0` (`2026-12`)** · Deep-dive evidence: [Section 6B (`v4.0.0`)](#v4-0-0-en) · [Section 6C (`v4.1.0`)](#v4-1-0-en) · [v4.0.0 Production Verification](docs/releases/v4.0.0-production-verification.md) · [v4.1.0 Turnkey Launch Kit](docs/releases/v4.1.0-turnkey-launch-kit.md)

| Engineering Pillar | Verified `v4.1.0` Metric | Enforcement Mechanism & Proof |
| :--- | :--- | :--- |
| **Automated Test Coverage** | **`384 / 384` Passing** across **`137` test files** (`357` Vitest in `123` files + `27` Chromium WCAG 2.2 AA E2E in `14` spec files) | GitHub Actions (`ubuntu-24.04`) + `@axe-core/playwright` (`fa / en / ar`, Light/Dark, `360x800` & `1440x900`) |
| **Multi-Tenant DB Isolation** | **`61` Tables** (**`55` `FORCE RLS`** + `6` Control-Plane), **`23` Pure-LF Migrations** (`0001..0023`) | `app_runtime` (`NOSUPERUSER NOBYPASSRLS`) + live `k6` PgBouncer proof (`cross_tenant_leaks = 0` across `2,900` requests) |
| **Financial & Audit Integrity** | **`10` Immutability Triggers** + Multi-Currency `bigint` `MoneyAmount` | `REVOKE UPDATE/DELETE` + `SQLSTATE 55000` on 5 append-only tables (`ledger_entries`, `audit_logs`, `platform_audit_logs`, `ai_usage_ledger`, `loyalty_transactions`) |
| **Zero Double-Booking & Tail SLO** | **`0` Overlaps** · **`reads p95 = 6.89ms`** (`< 200ms` SLO) · **`writes p95 = 24.43ms`** (**`337×`** speedup) | `2` `btree_gist` exclusions + sorted `pg_advisory_xact_lock` eliminating GiST `40P01` deadlocks (`8,230ms -> 24.43ms`, `0.00%` 5xx) |
| **Contract-First APIs** | **OpenAPI `3.3.0`:** **`157` Paths / `185` Ops** (`145` Public Paths / `173` Ops + `12` Internal Paths / `12` Ops) | Contract validator (`0` broken `$refs`), RFC 9457 `ProblemDetails`, isolated Partner API & OIDC SSO planes |
| **Security, SAST & Supply Chain** | **`CodeQL@v4` `0` Errors** · **`0` SCA Advisories / `0` Waivers** · **Per-Request Nonce CSP** · `0` Browser Storage | `zod@4.6.7` `pnpm audit --prod --audit-level=high`, Enterprise OIDC SSO (`7/7` L2 Red-Team closed), `0023` `NULL`-ciphertext lookup |
| **DR Drills & Turnkey Launch Kit** | **`403` Infra Checks Green** · **`OVER_450 = 0`** (`778` code files) · Live `VERIFY_RESTORE=true` & `3-2-1-1-0` S3 | `18/18` row & MD5 parity, `sec_acls = 0\|t\|f\|f`, tampered-dump `EXIT 1`, synthetic `2.587s` RTO (`361.45 KiB` seed); `tmpfs` dual-channel Alertmanager + AEAD `AES-256-GCM` dual-S3 + Ubuntu `24.04 LTS` bootstrap |

### Release Evolution Milestones (`v3.0.0` Historical Baseline -> `v4.1.0`)

| Milestone | Key Verified Scope | Test & Infra Gate Snapshot |
| :--- | :--- | :--- |
| **`v3.0.0` (Historical Baseline)** | Core multi-tenant booking OS, immutable multi-currency ledger, Zero-DB channel gateway, SaaS `/admin` plane, Governed AI Copilot (`45` `FORCE RLS`, `16` migrations, `8` triggers, `112` public / `12` internal paths) | `274 / 274` (`262` Vitest in `90` files + `12` Chromium E2E) · `291` infra checks |
| **`v4.0.0` (Production Go-Live Baseline)** | Partner API Keys, Enterprise OIDC SSO (`7/7` Red-Team closed), 7-flag Admin parity, trilingual `fa / en / ar` RTL UI, live 10-container `k6` SLO + GiST deadlock fix (`5` prod defects fixed), live Linux/Windows `VERIFY_RESTORE=true` DR drill (`3` P0/DR defects fixed, conditional Go-Live sign-off) | `384 / 384` (`357` Vitest + `27` WCAG 2.2 AA E2E across `137` files) · `346` infra checks · `0` SCA waivers |
| **`v4.1.0` (Current Active Showcase)** | AAA Turnkey Production Launch Kit: `tmpfs` dual-channel Telegram+Email Alertmanager + `Watchdog`, `3-2-1-1-0` streaming `AES-256-GCM` dual-S3 backup pipeline (metadata-only alerts), CSPRNG secret generator, hardened Ubuntu `24.04 LTS` bootstrap (`0` new npm deps) | `384 / 384` + live Alertmanager/Mailpit & dual-S3/GCM Docker proofs · **`403` infra checks** · `0` SCA waivers |

---

## 2. Technology Stack & Specifications (`v4.1.0`)

### Core Backend & Web
| Layer | Technologies & Versions (`v4.1.0`) | Architectural Responsibility |
| :--- | :--- | :--- |
| **Core REST API (`@platform/api`)** | NestJS `11.2.15`, Fastify `5.12.10`, Zod `4.6.7`, Pino `9.6.0`, `ioredis 6.2.0` | Bounded domain modules, RBAC, Partner API Keys, Enterprise OIDC SSO, real-time SSE timeline, recurring series, loyalty/retention, immutable ledger, Governed AI Copilot |
| **Web Portal & Admin (`@platform/web`)** | Next.js `15.5.29` (App Router, runtime-JS `next.config.mjs`), React `19.2.9`, Tailwind CSS `3.4.17`, offline `Vazirmatn` | Trilingual `fa / en / ar` RTL/LTR UI (Gregorian Arabic formatting), white-label portal, Customer PWA, Staff Workstation, AI Console, isolated `/admin` (7-flag parity) |
| **Async Worker (`@platform/worker`)** | Node.js `>= 22` (`node:22-alpine`), `pg@8.13.3`, `nodemailer` | Outbox dispatch, hold sweeper, FIFO waitlist, retention campaigns, owner AI insights, GCal two-way sync, webhooks, MV refresh, internal `/metrics` & OTLP |
| **Edge Bot Gateway (`@platform/channel-gateway`)** | Fastify `5.12.10`, `undici@7.30.5`, Zod `4.6.7` | Stateless **Zero-DB / Zero-Master-Key** Telegram & Bale gateway (4-step Jalali FSM) + internal `/metrics` & OTLP |
| **Domain Kernel (`@platform/domain-kernel`)** | Pure TypeScript `5.7.3` (zero runtime dependencies) | Multi-currency `bigint` `MoneyAmount`, `TimeRange`, `PhoneE164`, safe template renderer |

### Data & Multi-Tenant Isolation
| Component | Specification (`v4.1.0`) | Enforced Invariants |
| :--- | :--- | :--- |
| **Primary Database** | PostgreSQL `16.16` (`btree_gist`, `pg_trgm`, `pgcrypto`) + Drizzle ORM `0.45.4` | `55` `FORCE RLS` + `6` control-plane (`61` tables), `23` Pure-LF migrations, `10` immutability triggers, `2` GiST exclusions + sorted `pg_advisory_xact_lock` |
| **Connection Pooling** | PgBouncer `1.23.1` (`pool_mode=transaction`) | Transaction-scoped `SET LOCAL app.current_tenant_id`, `tmpfs mode=1777`, `cl_waiting=0` under live `k6` load |
| **Ephemeral Store** | Redis `7` (`maxmemory-policy=noeviction`) | Atomic nonces (`SET NX`), rate limits, MFA/OIDC state replay defense, SSE Pub/Sub fan-out |
| **Read Models** | `mv_daily_tenant_metrics` behind `SECURITY DEFINER` function | Direct table reads revoked from `PUBLIC` & `app_runtime`; fail-closed tenant scoping & RLS-safe post-restore refresh |

### Governed AI & Security
| Domain | Mechanism | Verification |
| :--- | :--- | :--- |
| **Auth, MFA, OIDC SSO & Partner API** | `@node-rs/argon2`, `jose` JWT, `__Host-` `HttpOnly` cookies, Double-Submit CSRF, RFC 6238 TOTP, PKCE `S256` OIDC (`RS256`/`ES256`/`EdDSA` JWKS, Anti-ATO), scoped Partner API Keys | Separate tenant/customer/admin/partner planes, `REVOKE DELETE` on `partner_api_keys`, `0023` `NULL`-ciphertext lookup, `7/7` L2 Red-Team findings closed |
| **Edge & Browser Defense** | Nginx `1.27` TLS 1.3 (`proxy_hide_header` dedup, `/metrics*` & `/v1/internal/` `404`), per-request CSPRNG Nonce CSP (`strict-dynamic`) | `localStorage=0`, `sessionStorage=0`, `0` WCAG 2.2 AA (`@axe-core/playwright`) & CSP errors across `fa / en / ar` |
| **Governed AI Copilot** | PG16 `pg_trgm` RLS-isolated RAG, pre-egress PII redactor, explainable No-Show risk, Owner AI Insights, `pg_advisory_xact_lock` budget lock | Red-team PG16 tests + 28-case FA/EN Golden-Set: `0` cross-tenant leaks, `2x 200 / 8x 403` budget cutoff, Stage-1/2 SSRF (`422`) |
| **Secret Vault & Offsite DR Crypto** | Write-only `AES-256-GCM` tenant vault, dual-stage SSRF guard + IP-pinned TLS + circuit breaker, streaming AEAD `AES-256-GCM` dual-S3 backup | `redirect: manual`, private/metadata IPv4/IPv6 blocked, `HMAC-SHA256` webhooks, GCM 1-byte tamper & wrong-key fail-closed (`EXIT 1`) |

### DevOps, SRE & Verification
| Pillar | Tooling (`v4.1.0`) | Gate Result |
| :--- | :--- | :--- |
| **Monorepo & Contracts** | `pnpm@9.15.4`, `turbo@2.4.4`, `Node.js >= 22` (`node:22-alpine`), OpenAPI `3.3.0`, `dependency-cruiser` | `157` total paths / `185` ops (`0` broken `$refs`), `0` boundary violations, `OVER_450 = 0` (`778` code files) |
| **CI/CD, SAST & SCA** | GitHub Actions (`ubuntu-24.04`), `CodeQL@v4` (fail-closed SARIF), Dependabot, `pnpm audit --prod --audit-level=high` | `384 / 384` tests (`137` files), `CodeQL@v4` `0` errors, `0` SCA high/critical advisories / `0` waivers |
| **Live Load, DR & Launch Kit** | Non-root `read_only` containers (`cap_drop: ALL`), `k6`, `VERIFY_RESTORE=true`, `tmpfs` Alertmanager (Telegram+Email), Ubuntu `24.04 LTS` bootstrap | **`403` infra checks green**; `reads p95 = 6.89ms`, `writes p95 = 24.43ms` (`0` deadlocks); `18/18` DR MD5 parity (`2.587s` synthetic RTO) |

---

## 3. System Architecture & Sequence Diagrams

### High-Level System Architecture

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

### Multi-Tenant Isolation & Transaction Pooling Flow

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

### Governed AI Operations Copilot Pipeline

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

## 4. Architecture Decision Records (Sanitized Public Summaries)

| # | ADR | Core Enforced Invariants |
| :-: | :--- | :--- |
| 01 | [Multi-Tenant `FORCE RLS`, `btree_gist` & PgBouncer Transaction Pooling](docs/adr/01-multi-tenant-force-rls-gist-pgbouncer.md) | 45 `FORCE RLS` tables, least-privilege roles, mathematical overlap exclusion, 100-tenant pool proof |
| 02 | [Zero-Downtime Multi-Currency Expand/Contract & Immutable Ledger](docs/adr/02-multi-currency-immutable-ledger.md) | Integer `bigint` `MoneyAmount`, PG16 metadata-only expansion, `NOT VALID` constraints, append-only ledger |
| 03 | [Zero-DB, Topology-Agnostic Omnichannel Channel Gateway](docs/adr/03-zero-db-channel-gateway.md) | Zero DB drivers/master keys at edge, `HMAC-SHA256` internal bridge, atomic nonce replay defense |
| 04 | [SaaS Control Plane, White-Label Domains & Dual-Stage SSRF Webhooks](docs/adr/04-saas-control-plane-whitelabel-webhooks.md) | Isolated admin plane, RFC 6238 TOTP MFA, DNS TXT custom domains, dual-stage SSRF + circuit breaker |
| 05 | [Governed AI Operations Copilot & Serialized FinOps Budget Cutoff](docs/adr/05-governed-ai-copilot-finops-lock.md) | Tenant-isolated `pg_trgm` RAG, explainable No-Show risk, PII redaction, advisory-lock budget lock |

---

## 5. Load SLO Profiles (`k6`) & Production Topologies

- **Deployment Topologies:**
  - **Single-Node Hardened Compose:** Non-root containers with `read_only: true`, `cap_drop: ALL`, `no-new-privileges`, Redis `noeviction`, and Nginx TLS 1.3.
  - **Split-Edge Relay:** Isolates `nginx` + `@platform/channel-gateway` on a dedicated edge node communicating with the core API solely over HMAC-signed HTTPS.
  - **High-Scale Overlay:** Activates `PgBouncer` (`pool_mode=transaction`) with horizontal multi-replica `api` and `worker` instances (`deploy.replicas: 2`).
- **Load SLO Thresholds (`k6`):**
  - **Read SLO:** `>= 500 RPS` sustained (`p95 < 200ms`, `p99 < 500ms`, `failed < 0.5%`, `5xx == 0`).
  - **Booking Contention:** `>= 100 RPS` hot-slot contention (`p95 < 200ms`, `5xx == 0`, **`double_booking_count == 0`**).
  - **Mixed Campaign:** Concurrent `500 Read + 100 Write RPS` with end-to-end W3C `traceparent` propagation.

---

## 6. Repository Structure

```text
meridian-architecture/
├── LICENSE                                                # Proprietary All Rights Reserved notice
├── README.md                                              # Bilingual architecture documentation (EN + FA)
├── assets/
│   └── screenshots/
│       ├── README.md                                      # Synthetic demo capture blueprint (noor-clinic)
│       ├── 01-public-booking-portal.png                   # Desktop 1440x900 white-label portal
│       ├── 01b-public-booking-mobile-rtl.png              # Mobile 360x800 RTL responsive view
│       ├── 02-operational-timeline.png                    # Multi-provider operational timeline
│       ├── 03-governed-ai-copilot.png                     # Explainable No-Show risk & AI governance
│       ├── 04-financial-reports.png                       # Multi-currency reports (mv_daily_tenant_metrics)
│       ├── 05-enterprise-settings-vault.png               # AES-256-GCM vault, MFA & webhooks
│       └── 06-super-admin-plane.png                       # Isolated SaaS Super-Admin console
└── docs/
    ├── adr/
    │   ├── 01-multi-tenant-force-rls-gist-pgbouncer.md
    │   ├── 02-multi-currency-immutable-ledger.md
    │   ├── 03-zero-db-channel-gateway.md
    │   ├── 04-saas-control-plane-whitelabel-webhooks.md
    │   └── 05-governed-ai-copilot-finops-lock.md
    └── releases/
        ├── v4.0.0-production-verification.md              # v4.0.0 k6 SLO, GiST deadlock fix & live DR dossier
        └── v4.1.0-turnkey-launch-kit.md                   # v4.1.0 dual-channel Alertmanager, AEAD S3 & Ubuntu 24.04
```

---

<a name="v4-0-0-en"></a>

## 6B. `v4.0.0` — Enterprise Production Go-Live Baseline (Phases 16B–17C)

> **Verified Against Private Baseline `v4.0.0` (`2026-12`)** · Full public evidence dossier: [v4.0.0 Production Verification (`k6` SLO, GiST Hardening & Live DR Model)](docs/releases/v4.0.0-production-verification.md)

Building strictly additively on the `v3.0.0` baseline above (preserving every historical invariant), `v4.0.0` expands Meridian to full multi-region enterprise governance, live production-topology load proof, and live disaster-recovery verification:

| Enterprise Dimension | Verified `v4.0.0` Metric | Proof & Hardening Mechanism |
| :--- | :--- | :--- |
| **Schema, RLS & Immutability** | **`23` Pure-LF Migrations** (`0001..0023`) · **`55` `FORCE RLS`** + `6` Control-Plane Tables · **`10` Immutability Triggers** · **`2` GiST Exclusions** | Zero superuser SQL · `SQLSTATE 55000` on `ledger_entries`, `audit_logs`, `platform_audit_logs`, `ai_usage_ledger`, `loyalty_transactions` |
| **OpenAPI & Supply Chain** | **OpenAPI `3.3.0`: `145` Public Paths (`173` ops)** + `12` Internal Ops · **`0` SCA Advisories / `0` Waivers** · **`CodeQL@v4` `0` Errors** | `zod@4.6.7` zero-waiver `pnpm audit --prod --audit-level=high` + fail-closed SARIF gate (`ubuntu-24.04`) |
| **Enterprise Security & Global UX** | **Partner API Keys & Scopes** · **Enterprise OIDC SSO** (`7/7` L2 Red-Team Closed) · **7-Flag Admin Parity** · **Trilingual `fa / en / ar` RTL UI** | `REVOKE DELETE` on `partner_api_keys` · PKCE `S256`, asymmetric `RS256`/`ES256`/`EdDSA` JWKS, IP/TLS-pinned SSRF guard, Anti-ATO `(tenant_id, provider_id, sub)` linking, `0023` `NULL`-ciphertext lookup · Gregorian Arabic formatting · **`382 / 382`** (`355` Vitest + `27` Chromium WCAG 2.2 AA E2E at `v3.3.0`; **`357` Vitest** post-17A regression tests) |
| **Live Production Topology & `k6` SLO (Phase 17A)** | **`10/10` Hardened Containers Healthy** · **`19,721 / 19,721` `k6` Checks (`100%`)** · **`reads p95 = 6.89ms`** (`< 200ms` SLO) · **`cross_tenant_leaks = 0`** (`0/2,900`) | Live `Docker + PgBouncer (pool_mode=transaction) + Nginx TLS 1.3` (`8,540` reqs, `0.00%` 5xx) · **5 production defects fixed**, including PG16 GiST `40P01` deadlock eliminated via deterministic sorted `pg_advisory_xact_lock`, cutting contested write `p95` **`337×`** (`8,230ms -> 24.43ms`, `double_booking_count = 0`) |
| **Live Staging DR Drill (Phase 17B)** | **`VERIFY_RESTORE=true` Linux (`3.239s`) & Windows (`4.349s`)** · **`18/18` Row & MD5 Parity** · **`sec_acls = 0\|t\|f\|f`** · **Tampered Dump `EXIT 1`** | **3 P0/DR defects fixed** (preserved `app_migrator` ownership & ACLs instead of `--no-owner --no-privileges`, `MATERIALIZED VIEW DATA` TOC filter + `refresh_daily_tenant_metrics()`, real on-disk `sha256sum -c`) · Standalone synthetic RTO **`2.587s`** *(measured on a `361.45 KiB` synthetic seed; requires quarterly production-volume re-baseline)* |

- **Go-Live Sign-Off Posture (Honest Scope):** **`GO-LIVE READY (Conditionally Pending Operator Pre-Launch Checklist & CI/CodeQL Green)`** — external live Telegram/Bale/PSP/Email/LLM egress, CA-issued TLS 1.3 certificates & DNS, production KMS keys, off-site encrypted backups/WAL PITR (`RPO <= 5 min`), and Alertmanager notification receivers are explicitly maintained in an unchecked Operator Pre-Launch Checklist for deployment with real production credentials.

---

<a name="v4-1-0-en"></a>

## 6C. `v4.1.0` — AAA Turnkey Production Launch Kit (Phase 18)

> **Verified Against Private Baseline `v4.1.0` (`2026-12`)** · Full public evidence dossier: [v4.1.0 AAA Turnkey Launch Kit Architecture & Live Docker Verification](docs/releases/v4.1.0-turnkey-launch-kit.md)

`v4.1.0` packages turnkey SRE operations, encrypted offsite disaster recovery, and hardened Ubuntu `24.04 LTS` host automation with **`0` new npm dependencies** (`0` SCA waivers preserved) and **`403` automated static infrastructure validation checks**:

- **Dual-Channel `Alertmanager` (`Telegram` + `Email SMTP`):** Routes `alerts.yml` burn-rate and runtime health rules independently to Primary Telegram (`parse_mode=HTML`, bilingual FA/EN template) and Secondary SMTP TLS Email (`continue: true`), with `inhibit_rules` suppressing warning noise during active critical incidents and an isolated `Watchdog` dead-man's-switch route. Rendered strictly in-memory via RAM `tmpfs` (`/run/alertmanager`, `read_only`, `cap_drop: ALL`, `user: 65534:65534`, zero secrets on disk) and live-verified via `prom/alertmanager:v0.27.0` (`amtool check-config` `SUCCESS`), `axllent/mailpit`, and a local Telegram HTTP sink.
- **`3-2-1-1-0` Encrypted Dual-Offsite S3 Backup Pipeline:** Streaming native `node:crypto` AEAD **`AES-256-GCM`** (`22B` authenticated AAD header + random `12B` IV + `16B` GCM AuthTag) uploading verified dumps to **Primary S3 (Object Lock / WORM enabled)** and **Secondary independent S3**, with metadata-only status notifications (**zero `.dump` files or secrets ever transmitted via Telegram**). Live-verified against dual S3 buckets: 1-byte ciphertext tamper and wrong-key decryption both fail closed (`EXIT 1`, zero partial plaintext left on disk), while Secondary bucket decrypt achieves bit-for-bit SHA-256 parity.
- **CSPRNG Production Secret Generator & Hardened Ubuntu `24.04 LTS` Bootstrap:** Zero-dependency CSPRNG generator refusing in-repo writes and blind overwrites (`chmod 0600`, generating 32-byte Base64 envelope & backup master keys plus URL-safe DB/Redis credentials) paired with an idempotent, `--dry-run`-verified Ubuntu `24.04 LTS` hardening script (`UFW` default-deny incoming allowing SSH/`80`/`443` only, `Fail2ban` SSH jail, `unattended-upgrades`, Docker JSON log rotation `50m × 5`, kernel `sysctl` tuning, and Certbot ACME TLS 1.3 Nginx reload hook).

---

## 7. License

All Rights Reserved — Copyright (c) 2026 Mahdi Mohebi Nia. See [./LICENSE](./LICENSE) for full terms covering this public architecture showcase and documentation.

---
<a name="persian-version"></a>

<div dir="rtl">

## 🇮🇷 راهنمای فارسی (مستندات معماری مِریدین — `v4.1.0`)

**مِریدین (Meridian)** در نسخه **`v4.1.0`** یک پلتفرم سازمانی چندمستأجری (Multi-Tenant) برای نوبت‌دهی، دفتر کل مالی چندارزی تغییرناپذیر، گیت‌وی پیام‌رسان بدون دیتابیس (Zero-DB)، احراز هویت Enterprise OIDC SSO و Partner API، و دستیار هوشمند عملیاتی تحت حاکمیت FinOps است که بر پایه مونو‌ریپوی سخت‌گیرانه TypeScript (`NestJS 11.2 + Fastify 5.12`، `Next.js 15.5 / React 19.2`، `PostgreSQL 16.16`، `PgBouncer 1.23.1`، `Redis 7` و `Nginx 1.27 TLS 1.3`) مهندسی شده است. سورس‌کد تجاری محصول در مخزن تجاری خصوصی نگهداری می‌شود و این مخزن عمومی صرفاً معماری، تصمیمات معماری پاک‌سازی‌شده (ADR)، شواهد زنده `k6`/DR/Launch Kit و [گالری تصاویر رابط کاربری زنده](#ui-showcase) را ارائه می‌کند.

---

### ۱. کارنامه مهندسی راستی‌آزمایی‌شده (`v4.1.0`)

> **راستی‌آزمایی‌شده در برابر خط مبنای خصوصی `v4.1.0` (`2026-12`)** · جزئیات تکمیلی: [بخش ۶ب (`v4.0.0`)](#v4-0-0-fa) · [بخش ۶پ (`v4.1.0`)](#v4-1-0-fa) · [گزارش اثبات `v4.0.0`](docs/releases/v4.0.0-production-verification.md) · [معماری کیت لانچ `v4.1.0`](docs/releases/v4.1.0-turnkey-launch-kit.md)

| ستون مهندسی | شاخص تأییدشده در `v4.1.0` | سازوکار اجرا و شواهد |
| :--- | :--- | :--- |
| **پوشش آزمون خودکار** | **`384 / 384` سبز** در **`137` فایل تست** (`357` تست Vitest در `123` فایل + `27` تست واقعی Chromium WCAG 2.2 AA E2E در `14` فایل) | GitHub Actions روی `ubuntu-24.04` + `@axe-core/playwright` (`fa · en · ar`، روشن/تاریک، `360×800` و `1440×900`) |
| **ایزولاسیون چندمستأجری دیتابیس** | **`61` جدول** (**`55` جدول `FORCE RLS`** + `6` جدول کنترل‌پلین)، **`23` مهاجرت Pure-LF** (`0001..0023`) | نقش `app_runtime` (`NOSUPERUSER NOBYPASSRLS`) + اثبات زنده `k6` از PgBouncer (`cross_tenant_leaks = 0` در `2,900` درخواست) |
| **یکپارچگی مالی و ممیزی** | **`10` تریگر تغییرناپذیری** + `MoneyAmount` چندارزی مبتنی بر `bigint` | `REVOKE UPDATE/DELETE` + تریگر `SQLSTATE 55000` روی ۵ جدول append-only (`ledger_entries`، `audit_logs`، `platform_audit_logs`، `ai_usage_ledger`، `loyalty_transactions`) |
| **حذف رزرو مضاعف و SLO زنده** | **`0` تداخل** · **`reads p95 = 6.89ms`** (`< 200ms`) · **`writes p95 = 24.43ms`** (بهبود **`337×`**) | `2` قید `btree_gist` + قفل مرتب‌شده `pg_advisory_xact_lock` برای حذف بن‌بست `40P01` (`8,230ms` به `24.43ms`، `0.00%` خطای 5xx) |
| **قراردادهای API-First** | **OpenAPI `3.3.0`:** **`157` مسیر / `185` عملیات** (`145` مسیر عمومی / `173` عملیات + `12` داخلی / `12` عملیات) | اعتبارسنج قرارداد (`0` ارجاع `$ref` شکسته)، خطاهای RFC 9457 و پلین‌های ایزوله Partner API و OIDC SSO |
| **امنیت، SAST و زنجیره تأمین** | **`CodeQL@v4` با `0` خطا** · **`0` هشدار SCA / `0` waiver** · **Nonce CSP** · `0` ذخیره مرورگر | `zod@4.6.7` در `pnpm audit --prod --audit-level=high`، بستن `7/7` یافته Red-Team OIDC SSO و تابع کم‌افشای `0023` |
| **تمرین DR و کیت لانچ** | **`403` چک زیرساخت سبز** · **`OVER_450 = 0`** (`778` فایل کد) · `VERIFY_RESTORE=true` زنده و بکاپ `3-2-1-1-0` | برابری `18/18` جدول و MD5، `sec_acls = 0·t·f·f`، رد دامپ دستکاری‌شده (`EXIT 1`)، RTO مصنوعی `2.587s` روی seed `361.45 KiB`؛ Alertmanager دوکاناله `tmpfs` + S3 دوگانه `AES-256-GCM` + سخت‌سازی اوبونتو `24.04 LTS` |

#### جدول تکامل نسخه‌ها (خط مبنای تاریخی `v3.0.0` تا `v4.1.0`)

| نسخه / نقطه عطف | دامنه فنی راستی‌آزمایی‌شده | تصویر وضعیت گیت‌ها |
| :--- | :--- | :--- |
| **`v3.0.0` (خط مبنای تاریخی)** | هسته چندمستأجری نوبت‌دهی، دفتر کل چندارزی تغییرناپذیر، گیت‌وی Zero-DB، کنترل‌پلین `/admin` و دستیار AI حاکمیتی (`45` جدول `FORCE RLS`، `16` مهاجرت، `8` تریگر، `112` مسیر عمومی / `12` داخلی) | `274 / 274` (`262` Vitest در `90` فایل + `12` E2E) · `291` چک زیرساخت |
| **`v4.0.0` (آماده‌سازی پروداکشن)** | Partner API Keys، Enterprise OIDC SSO (`7/7` Red-Team بسته‌شده)، ۷ فلگ ادمین، رابط سه‌زبانه `fa · en · ar` RTL، بوت زنده ۱۰ کانتینر `k6` + رفع بن‌بست GiST (`5` نقص پروداکشن)، تمرین زنده DR لینوکس/ویندوز (`3` نقص P0/DR، امضای مشروط Go-Live) | `384 / 384` (`357` Vitest + `27` WCAG 2.2 AA E2E در `137` فایل) · `346` چک زیرساخت · `0` waiver امنیتی |
| **`v4.1.0` (نسخه فعال ویترین)** | کیت آماده لانچ AAA: Alertmanager دوکاناله Telegram+Email با `tmpfs` و `Watchdog`، پایپ‌لاین بکاپ `3-2-1-1-0` با `AES-256-GCM` و دو S3 (اعلان صرفاً متادیتا)، مولد اسرار CSPRNG و اسکریپت سخت‌سازی اوبونتو `24.04 LTS` (`0` وابستگی npm جدید) | `384 / 384` + اثبات زنده Alertmanager/Mailpit و S3/GCM در Docker · **`403` چک زیرساخت** · `0` waiver امنیتی |

---

### ۲. پشته فناوری و مشخصات لایه‌ها (`v4.1.0`)

#### هسته بک‌اند و وب
| لایه | فناوری‌ها و نسخه‌ها (`v4.1.0`) | مسئولیت معماری |
| :--- | :--- | :--- |
| **هسته REST API (`@platform/api`)** | NestJS `11.2.15`، Fastify `5.12.10`، Zod `4.6.7`، Pino `9.6.0`، `ioredis 6.2.0` | ماژول‌های دامنه‌ای، RBAC، Partner API Keys، Enterprise OIDC SSO، SSE زنده، رزرو تکرارشونده، وفاداری/کمپین، دفتر کل و AI Copilot |
| **پورتال وب و ادمین (`@platform/web`)** | Next.js `15.5.29` (App Router، `next.config.mjs`)، React `19.2.9`، Tailwind CSS `3.4.17`، فونت آفلاین `Vazirmatn` | رابط سه‌زبانه `fa · en · ar` RTL/LTR (تقویم میلادی عربی)، پورتال White-Label، PWA مراجع، ایستگاه کاری، AI و پنل ایزوله `/admin` |
| **پردازشگر ناهمزمان (`@platform/worker`)** | Node.js `>= 22` (`node:22-alpine`)، `pg@8.13.3`، `nodemailer` | دیسپچ Outbox، لغو Hold، صف انتظار FIFO، کمپین نگهداری، بینش AI مالک، تقویم گوگل، وب‌هوک، رفرش MV و `/metrics`/OTLP |
| **گیت‌وی لبه (`@platform/channel-gateway`)** | Fastify `5.12.10`، `undici@7.30.5`، Zod `4.6.7` | گیت‌وی بدون دیتابیس (**Zero-DB / Zero-Master-Key**) برای تلگرام و بله (FSM جلالی) + `/metrics` و OTLP |
| **هسته دامنه (`@platform/domain-kernel`)** | TypeScript خالص `5.7.3` (صفر وابستگی زمان اجرا) | شئ ارزشی `MoneyAmount` (`bigint`)، `TimeRange`، `PhoneE164` و رندرر امن قالب پیام |

#### داده و ایزولاسیون چندمستأجری
| جزء | مشخصات فنی (`v4.1.0`) | قواعد اجباری |
| :--- | :--- | :--- |
| **پایگاه‌داده اصلی** | PostgreSQL `16.16` (`btree_gist`، `pg_trgm`، `pgcrypto`) + Drizzle ORM `0.45.4` | `55` جدول `FORCE RLS` + `6` جدول کنترل‌پلین (`61` جدول)، `23` مهاجرت Pure-LF، `10` تریگر تغییرناپذیری و `2` قید GiST با `pg_advisory_xact_lock` |
| **استخر اتصال** | PgBouncer `1.23.1` (`pool_mode=transaction`) | تنظیم `SET LOCAL app.current_tenant_id` در سطح تراکنش، `tmpfs mode=1777` و `cl_waiting=0` زیر بار `k6` |
| **ذخیره‌ساز اپمرال** | Redis `7` (`maxmemory-policy=noeviction`) | Nonce یک‌بارمصرف (`SET NX`)، محدودیت نرخ، ضدتکرار MFA/OIDC و توزیع رویداد SSE Pub/Sub |
| **مدل خواندن تحلیلی** | `mv_daily_tenant_metrics` پشت تابع `SECURITY DEFINER` | مسدودسازی خواندن مستقیم برای `PUBLIC` و `app_runtime`؛ محدودسازی Fail-Closed و رفرش امن پس از DR |

#### هوش مصنوعی حاکمیتی و امنیت
| حوزه | سازوکار فنی | شواهد راستی‌آزمایی |
| :--- | :--- | :--- |
| **احراز هویت، MFA، OIDC SSO و Partner API** | `@node-rs/argon2`، `jose` JWT، کوکی `__Host-` `HttpOnly`، CSRF دوگانه، TOTP RFC 6238، OIDC PKCE `S256` (JWKS نامتقارن، ضد ATO) و Partner API Keys | تفکیک کامل پلین‌ها، `REVOKE DELETE` روی `partner_api_keys`، تابع `0023` بدون افشای ciphertext و بستن `7/7` یافته Red-Team |
| **دفاع لبه و مرورگر** | Nginx `1.27` TLS 1.3 (یکتاسازی هدرها، قفل `404` روی `/metrics*` و `/v1/internal/`)، Nonce CSP (`strict-dynamic`) | `localStorage=0`، `sessionStorage=0` و `0` خطای WCAG 2.2 AA (`@axe-core/playwright`) و CSP در `fa · en · ar` |
| **دستیار هوشمند حاکمیتی** | RAG بومی PG16 با `pg_trgm` تحت `FORCE RLS`، سانسور PII، ریسک No-Show، بینش مالک و قفل بودجه `pg_advisory_xact_lock` | تست Red-Team + ۲۸ آزمون Golden-Set فارسی/انگلیسی: `0` نشت، قطع دقیق بودجه (`2x 200 / 8x 403`) و مسدودسازی SSRF (`422`) |
| **گاوصندوق و رمزنگاری بکاپ خارج از سایت** | گاوصندوق write-only با `AES-256-GCM`، گارد SSRF دومرحله‌ای + TLS پین‌شده به IP + Circuit Breaker، بکاپ جریانی AEAD `AES-256-GCM` روی دو S3 | `redirect: manual`، مسدودسازی رنج‌های خصوصی/متادیتا، وب‌هوک `HMAC-SHA256` و رد fail-closed دستکاری ۱ بایت / کلید اشتباه (`EXIT 1`) |

#### دواپس، SRE و راستی‌آزمایی
| ستون | ابزارها (`v4.1.0`) | نتیجه گیت |
| :--- | :--- | :--- |
| **مونو‌ریپو و قراردادها** | `pnpm@9.15.4`، `turbo@2.4.4`، `Node.js >= 22` (`node:22-alpine`)، OpenAPI `3.3.0`، `dependency-cruiser` | `157` مسیر / `185` عملیات (`0` `$ref` شکسته)، `0` نقض مرزی و `OVER_450 = 0` در `778` فایل کد |
| **CI/CD، SAST و SCA** | GitHub Actions (`ubuntu-24.04`)، `CodeQL@v4` (SARIF fail-closed)، Dependabot و `pnpm audit --prod --audit-level=high` | `384 / 384` تست سبز (`137` فایل)، `CodeQL@v4` با `0` خطا و `0` آسیب‌پذیری / `0` waiver |
| **بار زنده، DR و کیت لانچ** | کانتینرهای غیرریشه‌ای `read_only` (`cap_drop: ALL`)، `k6`، `VERIFY_RESTORE=true`، Alertmanager `tmpfs` (تلگرام+ایمیل) و سخت‌سازی اوبونتو `24.04 LTS` | **`403` چک زیرساخت سبز**؛ `reads p95 = 6.89ms`، `writes p95 = 24.43ms` (`0` بن‌بست)؛ برابری `18/18` جدول DR (`2.587s` RTO مصنوعی) |

---

### ۳. تشریح جریان‌های معماری سیستم

هر ۳ نمودار بخش انگلیسی (بالای سند) رفتار زنده سیستم را در سه لایه کلیدی نشان می‌دهند:
1. **معماری کلان سه لایه (Edge / Stateless Apps / Data & Governance):** تمامی ترافیک وب و پیام‌رسان از Nginx 1.27 (TLS 1.3 با حذف هدرهای غیرمطمئن و قفل `/metrics`) عبور می‌کند؛ گیت‌وی `@platform/channel-gateway` هیچ دسترسی به دیتابیس یا کلید رمزنگاری ندارد و صرفاً از طریق پل داخلی امضاشده با `HMAC-SHA256` و Nonce اتمیک با هسته `@platform/api` صحبت می‌کند.
2. **جریان ایزولاسیون چندمستأجری با PgBouncer:** پس از عبور درخواست از گاردهای JWT، CSRF و RBAC، هر تراکنش با `SET LOCAL app.current_tenant_id` آغاز می‌شود تا `FORCE RLS` در PostgreSQL 16 (با نقش کم‌دسترسی `app_runtime`) و قیدهای `btree_gist` از نشت داده و رزرو تکراری جلوگیری کنند و هنگام `COMMIT` هیچ اثری در اتصال PgBouncer نماند.
3. **پایپ‌لاین حاکمیتی AI Copilot:** هر درخواست پس از عبور از Kill Switch و سانسور PII، صرفاً روی اسناد تنانت جاری با `pg_trgm` جست‌وجو می‌شود؛ در نبود سند مرتبط، به‌صورت قطعی به منشی انسانی ارجاع داده می‌شود و در صورت وجود سند، پیش از فراخوانی مدل خارجی زیر قفل `pg_advisory_xact_lock` سقف بودجه ماهانه رزرو، مقصد با گارد SSRF دومرحله‌ای بررسی و اختلاف هزینه به‌صورت append-only (`:reconcile`) ثبت می‌شود.

---

### ۴. تصمیمات معماری کلیدی (ADRهای پاک‌سازی‌شده)

| # | سند تصمیم معماری (ADR) | قواعد کلیدی اجرایی |
| :-: | :--- | :--- |
| 01 | [ایزولاسیون `FORCE RLS`، قیدهای `btree_gist` و PgBouncer](docs/adr/01-multi-tenant-force-rls-gist-pgbouncer.md) | ۴۵ جدول `FORCE RLS`، تفکیک نقش‌های کم‌دسترسی، حذف ریاضی رزرو مضاعف، اثبات ۱۰۰ تنانت |
| 02 | [تکامل چندارزی بدون توقف و دفتر کل تغییرناپذیر](docs/adr/02-multi-currency-immutable-ledger.md) | محاسبات صحیح `bigint` با `MoneyAmount`، مهاجرت متادیتایی PG16، دفتر کل append-only |
| 03 | [گیت‌وی کانال‌های پیام‌رسان Zero-DB و مستقل از توپولوژی](docs/adr/03-zero-db-channel-gateway.md) | صفر درایور دیتابیس در لبه، پل داخلی `HMAC-SHA256`، دفاع ضدتکرار Nonce اتمیک |
| 04 | [کنترل‌پلین ایزوله SaaS، دامنه‌های اختصاصی و وب‌هوک ضد SSRF](docs/adr/04-saas-control-plane-whitelabel-webhooks.md) | پنل ادمین ایزوله، MFA استاندارد RFC 6238، راستی‌آزمایی DNS TXT، SSRF دومرحله‌ای + Circuit Breaker |
| 05 | [دستیار هوشمند حاکمیتی و قفل بودجه سریال FinOps](docs/adr/05-governed-ai-copilot-finops-lock.md) | RAG ایزوله‌شده `pg_trgm`، امتیاز ریسک توضیح‌پذیر No-Show، سانسور PII، قفل بودجه Advisory |

---

### ۵. پروفایل‌های بار (`k6`) و توپولوژی‌های استقرار

- **توپولوژی‌های آماده استقرار:** تک‌نود سخت‌سازی‌شده (`read_only` و `cap_drop: ALL`)، توپولوژی Split-Edge (جداسازی گیت‌وی پیام‌رسان از هسته دیتابیس) و لایه High-Scale با `PgBouncer` و نسخه‌های متعدد `api`/`worker`.
- **آستانه‌های SLO در `k6`:**
  - **سناریوی خواندن (`Read SLO`):** نرخ پایدار `>= 500 RPS` با `p95 < 200ms`، `p99 < 500ms`، خطای `< 0.5%` و `5xx == 0`.
  - **رقابت رزرو (`Booking Contention`):** نرخ `>= 100 RPS` روی اسلات مشترک با `p95 < 200ms`، `5xx == 0` و **`double_booking_count == 0`**.
  - **موج ترکیبی (`Mixed Campaign`):** هم‌زمان `500 Read + 100 Write RPS` همراه با ردیابی `traceparent`.

---

### ۶. ساختار مخزن ویترین عمومی

</div>

```text
meridian-architecture/
├── LICENSE                                                # اعلامیه حقوقی مالکیت معنوی (All Rights Reserved)
├── README.md                                              # مستندات دوزبانه معماری (انگلیسی + فارسی)
├── assets/
│   └── screenshots/
│       ├── README.md                                      # مشخصات ثبت اسکرین‌شات‌های دموی noor-clinic
│       ├── 01-public-booking-portal.png                   # پورتال رزرو عمومی White-Label (1440x900)
│       ├── 01b-public-booking-mobile-rtl.png              # نمای واکنش‌گرای موبایل RTL (360x800)
│       ├── 02-operational-timeline.png                    # تایم‌لاین عملیاتی چندپزشکه
│       ├── 03-governed-ai-copilot.png                     # ریسک توضیح‌پذیر No-Show و حاکمیت AI
│       ├── 04-financial-reports.png                       # گزارش‌های مالی چندارزی (mv_daily_tenant_metrics)
│       ├── 05-enterprise-settings-vault.png               # گاوصندوق AES-256-GCM، MFA و وب‌هوک‌ها
│       └── 06-super-admin-plane.png                       # کنترل‌پلین ایزوله سوپرادمین SaaS
└── docs/
    ├── adr/
    │   ├── 01-multi-tenant-force-rls-gist-pgbouncer.md    # ADR-01: ایزولاسیون RLS، btree_gist و PgBouncer
    │   ├── 02-multi-currency-immutable-ledger.md          # ADR-02: چندارزی بدون توقف و دفتر کل تغییرناپذیر
    │   ├── 03-zero-db-channel-gateway.md                  # ADR-03: گیت‌وی پیام‌رسان Zero-DB
    │   ├── 04-saas-control-plane-whitelabel-webhooks.md   # ADR-04: کنترل‌پلین SaaS، دامنه‌ها و وب‌هوک SSRF
    │   └── 05-governed-ai-copilot-finops-lock.md          # ADR-05: دستیار AI حاکمیتی و قفل بودجه FinOps
    └── releases/
        ├── v4.0.0-production-verification.md              # گزارش اثبات v4.0.0 (k6 SLO، رفع بن‌بست GiST و DR)
        └── v4.1.0-turnkey-launch-kit.md                   # معماری کیت لانچ v4.1.0 (Alertmanager، S3 و Ubuntu 24.04)
```

<div dir="rtl">

---

<a name="v4-0-0-fa"></a>

### ۶ب. نسخه `v4.0.0` — خط مبنای آماده‌سازی پروداکشن سازمانی (فازهای 16B تا 17C)

> **راستی‌آزمایی‌شده در برابر خط مبنای خصوصی `v4.0.0` (`2026-12`)** · مستند فنی تکمیلی: [گزارش اثبات پروداکشن `v4.0.0` (بنچمارک `k6`، رفع بن‌بست GiST و مدل زنده DR)](docs/releases/v4.0.0-production-verification.md)

نسخه `v4.0.0` با حفظ کامل اینورینت‌های تاریخی نسخه `v3.0.0`، پلتفرم مِریدین را به استاندارد کامل پروداکشن سازمانی ارتقا داد:

| محور مهندسی | شاخص تأییدشده در `v4.0.0` | شواهد و سازوکار سخت‌سازی |
| :--- | :--- | :--- |
| **اسکیما، ایزولاسیون و تغییرناپذیری** | **`23` مهاجرت Pure-LF** (`0001..0023`) · **`55` جدول `FORCE RLS`** + `6` جدول کنترل‌پلین · **`10` تریگر تغییرناپذیری** · **`2` قید GiST** | صفر SQL نیازمند سوپریوزر · اجرای `SQLSTATE 55000` روی ۵ جدول مالی/ممیزی/وفاداری/AI |
| **قرارداد OpenAPI و زنجیره تأمین** | **OpenAPI `3.3.0`: `145` مسیر عمومی (`173` عملیات)** + `12` مسیر داخلی · **`0` هشدار SCA / `0` waiver** · **`CodeQL@v4` با `0` خطا** | مهاجرت کامل `zod@4.6.7` + گیت fail-closed روی `ubuntu-24.04` |
| **امنیت سازمانی و تجربه سه‌زبانه** | **Partner API Keys** · **Enterprise OIDC SSO** (`7/7` یافته Red-Team بسته‌شده) · **۷ فلگ ادمین** · **رابط سه‌زبانه `fa · en · ar` RTL** | `REVOKE DELETE` روی `partner_api_keys` · PKCE `S256`، JWKS نامتقارن (`RS256`·`ES256`·`EdDSA`)، پین IP/TLS ضد SSRF، اتصال ضد ATO، تابع کم‌افشای `0023` · تقویم میلادی عربی · **`382 / 382`** آزمون سبز در `v3.3.0` (`355` Vitest + `27` Chromium WCAG 2.2 AA E2E و `357` Vitest پس از تست رگرسیون فاز 17A) |
| **بوت زنده پروداکشن و بنچمارک `k6` (فاز 17A)** | **`10/10` کانتینر سخت‌سازی‌شده سالم** · **`19,721 / 19,721` چک `k6` (`100%`)** · **`reads p95 = 6.89ms`** · **`cross_tenant_leaks = 0`** (`0/2,900`) | توپولوژی زنده `Docker + PgBouncer (transaction) + Nginx TLS 1.3` (`0.00%` خطای 5xx) · رفع **۵ نقص واقعی پروداکشن** از جمله حذف بن‌بست GiST (`40P01`) با `pg_advisory_xact_lock` مرتب‌شده و بهبود **`337×`** در `p95` نوشتن پرتصادم (`8,230ms` به `24.43ms`) |
| **تمرین زنده DR در استیجینگ (فاز 17B)** | **اجرای `VERIFY_RESTORE=true` در لینوکس (`3.239s`) و ویندوز (`4.349s`)** · **برابری `18/18` جدول (ردیف + MD5)** · **`sec_acls = 0·t·f·f`** · **رد دامپ دستکاری‌شده (`EXIT 1`)** | رفع **۳ نقص حیاتی P0/DR** (حفظ مالکیت `app_migrator` و ACLها بدون `--no-owner --no-privileges`، فیلتر TOC `MATERIALIZED VIEW DATA` + رفرش MV، و چک واقعی `sha256sum -c`) · RTO اندازه‌گیری‌شده روی داده مصنوعی **`2.587s`** *(مربوط به seed مصنوعی `361.45 KiB`؛ نیازمند بازسنجی فصلی روی حجم داده واقعی پروداکشن)* |

- **وضعیت امضای Go-Live (شفاف و مشروط):** **`GO-LIVE READY (مشروط به تکمیل چک‌لیست پیش از لانچ اپراتور و سبز بودن نهایی CI/CodeQL)`** — اتصال‌های زنده بیرونی (تلگرام/بله/درگاه‌های پرداخت/LLM)، گواهی CA TLS 1.3 و DNS، کلیدهای KMS تولید، بکاپ خارج از سایت/WAL PITR و مقصد Alertmanager منحصراً با اعتبارنامه‌های واقعی در محیط استقرار توسط اپراتور انجام می‌شوند.

---

<a name="v4-1-0-fa"></a>

### ۶پ. نسخه `v4.1.0` — کیت آماده لانچ پروداکشن AAA (فاز 18)

> **راستی‌آزمایی‌شده در برابر خط مبنای خصوصی `v4.1.0` (`2026-12`)** · مستند فنی تکمیلی: [معماری کیت آماده لانچ `v4.1.0` و شواهد زنده Docker](docs/releases/v4.1.0-turnkey-launch-kit.md)

نسخه `v4.1.0` ابزارهای عملیاتی کامل لانچ روی اوبونتو `24.04 LTS` را با **`0` وابستگی npm جدید** (`0` waiver امنیتی) و **`403` چک خودکار اعتبارسنجی زیرساخت** اضافه می‌کند:

- **Alertmanager دوکاناله (`Telegram` + `Email SMTP`):** ارسال مستقل هشدارهای نرخ سوخت بودجه خطا و سلامت سیستم به تلگرام (کانال اصلی با قالب دوزبانه) و ایمیل SMTP TLS (کانال ثانویه) با `inhibit_rules` برای مهار نویز هشدارهای warning در حضور critical و مسیر مستقل `Watchdog`. پیکربندی صرفاً در حافظه رم (`tmpfs /run/alertmanager` با `read_only` و `cap_drop: ALL` و کاربر `65534:65534`) رندر شده و به‌صورت زنده با `prom/alertmanager:v0.27.0`، `axllent/mailpit` و شبیه‌ساز Telegram HTTP اثبات شده است.
- **پایپ‌لاین بکاپ دوگانه رمزنگاری‌شده `3-2-1-1-0` (AEAD `AES-256-GCM`):** رمزنگاری جریانی با `node:crypto` بومی (هدر AAD ۲۲ بایتی + IV تصادفی ۱۲ بایتی + AuthTag ۱۶ بایتی)، آپلود هم‌زمان به باکت S3 اولیه (دارای Object Lock) و باکت S3 ثانویه مستقل، و ارسال صرفاً متادیتای وضعیت (**هرگز فایل `.dump` یا کلید رمزنگاری به تلگرام ارسال نمی‌شود**). در آزمون زنده S3: دستکاری ۱ بایت و کلید اشتباه هر دو با `EXIT 1` (بدون فایل ناقص) رد شدند و رمزگشایی از باکت ثانویه برابری ۱۰۰٪ SHA-256 را اثبات کرد.
- **مولد اسرار CSPRNG و اسکریپت سخت‌سازی Ubuntu `24.04 LTS`:** تولیدکننده اسرار بدون وابستگی که از نوشتن داخل ریپو یا بازنویسی کور جلوگیری می‌کند (`chmod 0600`) به‌همراه اسکریپت ایدمپوتنت و `--dry-run`-تاییدشده سخت‌سازی سرور (`UFW` با مسدودسازی پیش‌فرض ورودی جز SSH/`80`/`443`، `Fail2ban`، `unattended-upgrades`، چرخش لاگ داکر `50m × 5`، تنظیمات `sysctl` و هوک تمدید Certbot TLS 1.3).

---

### ۷. مجوز و مالکیت معنوی

تمامی حقوق محفوظ است (All Rights Reserved — Copyright © 2026 Mahdi Mohebi Nia). برای مشاهده متن کامل شرایط مطالعه و محدودیت‌های استفاده، فایل [./LICENSE](./LICENSE) را بررسی کنید. برای مشاهده مجدد تصاویر محصول، به [گالری بالای صفحه](#ui-showcase) برگردید.

</div>
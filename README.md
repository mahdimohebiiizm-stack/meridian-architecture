<!-- Banner placeholder once hero-banner.png is added -->
<div align="center">

<h1 align="center">Meridian | Multi-Tenant Enterprise Booking OS & Governed AI Copilot</h1>

<h3 align="center"><i>Public Architecture Showcase — Fail-Closed Multi-Tenant Security, Immutable Ledger & Zero Technical Debt</i></h3>

<p align="center">
  <a href="https://mahdi-portfolio-cyan.vercel.app/"><strong>Portfolio &amp; Engineering Profile</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v3.0.0-0f766e?style=for-the-badge" alt="Release v3.0.0" />
  <img src="https://img.shields.io/badge/Tests-274%2F274%20Passing-15803d?style=for-the-badge" alt="Tests 274/274 Passing" />
  <img src="https://img.shields.io/badge/CI-ubuntu--24.04%20Verified-1d4ed8?style=for-the-badge" alt="CI ubuntu-24.04 Verified" />
  <img src="https://img.shields.io/badge/FORCE%20RLS-45%20Tables-0f172a?style=for-the-badge" alt="FORCE RLS 45 Tables" />
  <img src="https://img.shields.io/badge/Source-Private%20%7C%20Showcase%20Public-475569?style=for-the-badge" alt="Source Private / Showcase Public" />
</p>

</div>

> **Executive Summary:** **Meridian** is a multi-tenant enterprise scheduling, immutable multi-currency ledger, omnichannel messaging, and FinOps-governed AI operations platform engineered as a strict TypeScript monorepo (`NestJS 11 + Fastify 5`, `Next.js 15 / React 19`, `PostgreSQL 16`, `Redis 7`, `PgBouncer`, `Nginx TLS 1.3`). This public repository publishes the verified system architecture, sanitized Architecture Decision Records (ADRs), security invariants, load SLO profiles, and live synthetic UI captures while keeping proprietary application source code in the private repository (`meridian-platform`).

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

## 1. Verified Engineering Scorecard (`v3.0.0`)

| Engineering Pillar | Verified Metric | Enforcement Mechanism |
| :--- | :--- | :--- |
| **Automated Test Coverage** | **`274 / 274` Passing** (`262` Vitest in `90` files + `12` Real Chromium E2E) | Full GitHub Actions CI (`ubuntu-24.04`, `5m 35s`) |
| **Multi-Tenant DB Isolation** | **`45` `FORCE RLS` Tables** + `6` Control-Plane Tables, `16` Pure-LF Migrations | `app_runtime` (`NOSUPERUSER NOBYPASSRLS`) + 100-tenant 5-socket pool proof |
| **Financial & Audit Integrity** | **`8` Immutability Triggers** + Multi-Currency `bigint` `MoneyAmount` | `REVOKE UPDATE/DELETE` + `SQLSTATE 55000` triggers + zero float arithmetic |
| **Zero Double-Booking** | **`0` Overlaps** under `>= 100 RPS` hot-slot contention | PostgreSQL `btree_gist` exclusion constraints (`23P01 -> 409`) |
| **Contract-First APIs** | **`112` Public Paths (`132` ops)** + **`12` Internal Paths** (`124` total) | OpenAPI `3.1.0` contract validator (`0` broken `$refs`) |
| **Edge & Frontend Security** | **Per-Request Nonce CSP**, `0` Browser Storage, Dual-Stage SSRF | Playwright E2E (`1440x900` & `360x800` RTL/LTR), `0` console/CSP errors |
| **Infrastructure & Modularity** | **`291` Infra Checks Green**, `OVER_450 = 0` (`618` files scanned) | `dependency-cruiser` (`0` violations) + live `app_backup` DR restore drill |

---

## 2. Technology Stack & Specifications

### Core Backend & Web
| Layer | Technologies & Versions | Architectural Responsibility |
| :--- | :--- | :--- |
| **Core REST API (`@platform/api`)** | NestJS `11.0.12`, Fastify `5.2.1`, Zod `3.24.2`, Pino `9.6.0` | 23 bounded modules, RBAC, billing orchestrator, immutable ledger, Governed AI Copilot |
| **Web Portal & Admin (`@platform/web`)** | Next.js `15.5.29` (App Router), React `19.2.9`, Tailwind CSS `3.4`, offline `Vazirmatn` | White-label booking portal, Customer PWA, Staff Workstation, AI Console, isolated `/admin` |
| **Async Worker (`@platform/worker`)** | Node.js TypeScript runtime, `pg@8.13.3`, `nodemailer` | Outbox dispatch, hold sweeper, FIFO waitlist, GCal two-way sync, webhooks, MV refresh |
| **Edge Bot Gateway (`@platform/channel-gateway`)** | Fastify `5.2.1`, `undici@7.3.0`, Zod | Stateless **Zero-DB / Zero-Master-Key** Telegram & Bale gateway (4-step Jalali FSM) |
| **Domain Kernel (`@platform/domain-kernel`)** | Pure TypeScript `5.7.3` (zero runtime dependencies) | Multi-currency `bigint` `MoneyAmount`, `TimeRange`, `PhoneE164`, safe template renderer |

### Data & Multi-Tenant Isolation
| Component | Specification | Enforced Invariants |
| :--- | :--- | :--- |
| **Primary Database** | PostgreSQL `16` (`btree_gist`, `pg_trgm`, `pgcrypto`) + Drizzle ORM `0.39.3` | 45 `FORCE RLS` tables, 6 control-plane tables, 16 Pure-LF migrations, 8 immutability triggers |
| **Connection Pooling** | PgBouncer (`pool_mode=transaction`) | Transaction-scoped `SET LOCAL app.current_tenant_id` with zero session residue |
| **Ephemeral Store** | Redis `7` (`maxmemory-policy=noeviction`) | Atomic nonces (`SET NX`), rate limits, MFA step replay defense, distributed locks |
| **Read Models** | `mv_daily_tenant_metrics` behind `SECURITY DEFINER` function | Direct table reads revoked from `PUBLIC` and `app_runtime`; fail-closed tenant scoping |

### Governed AI & Security
| Domain | Mechanism | Verification |
| :--- | :--- | :--- |
| **Authentication & MFA** | `@node-rs/argon2`, `jose` JWT, `__Host-` `HttpOnly` cookies, Double-Submit CSRF, zero-dep RFC 6238 TOTP | Separate tenant vs. super-admin JWT audiences and cookie planes |
| **Edge & Browser Defense** | Nginx `1.27` TLS 1.3 (`X-Forwarded-Host` stripping), per-request CSPRNG Nonce CSP (`strict-dynamic`) | `localStorage=0`, `sessionStorage=0`, `0` CSP/hydration errors in Chromium E2E |
| **Governed AI Copilot** | PG16 `pg_trgm` RLS-isolated RAG, pre-egress PII redactor, explainable No-Show risk, `pg_advisory_xact_lock` budget lock | Red-team PG16 tests: `0` cross-tenant leaks, `2x 200 / 8x 403` cutoff under 10x burst, Stage-1/2 SSRF (`422`) |
| **Secret Vault & Webhooks** | Write-only `AES-256-GCM` tenant vault, dual-stage SSRF guard + IP-pinned TLS + 10-failure circuit breaker | `redirect: manual`, private/metadata IPv4/IPv6 blocked, `HMAC-SHA256` payload signatures |

### DevOps & Verification
| Pillar | Tooling | Gate Result |
| :--- | :--- | :--- |
| **Monorepo & Contracts** | `pnpm@9.15.4`, `turbo@2.4.4`, OpenAPI `3.1.0`, `dependency-cruiser` | `112` public + `12` internal paths (`0` broken `$refs`), `0` boundary violations, `OVER_450=0` (`618` files) |
| **CI/CD & DR Drills** | GitHub Actions (`ubuntu-24.04`), live `postgres:16-alpine` + `redis:7-alpine`, `app_backup` DR restore | `5m 35s` full green run: `262` Vitest + `12` Chromium E2E + isolated PG16 restore drill |
| **Containers & Load SLOs** | Non-root `read_only` Dockerfiles (`cap_drop: ALL`), Single-Node / Split-Edge / High-Scale Compose, `k6` | `291` static infra checks green; `k6` read/contention/mixed SLO profiles |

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
    └── adr/
        ├── 01-multi-tenant-force-rls-gist-pgbouncer.md
        ├── 02-multi-currency-immutable-ledger.md
        ├── 03-zero-db-channel-gateway.md
        ├── 04-saas-control-plane-whitelabel-webhooks.md
        └── 05-governed-ai-copilot-finops-lock.md
```

---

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

## 🇮🇷 راهنمای فارسی (مستندات معماری مِریدین)

**مِریدین (Meridian)** یک پلتفرم سازمانی چندمستأجری (Multi-Tenant) برای نوبت‌دهی، دفتر کل مالی چندارزی تغییرناپذیر، گیت‌وی پیام‌رسان بدون دیتابیس (Zero-DB) و دستیار هوشمند عملیاتی تحت حاکمیت FinOps است که بر پایه مونو‌ریپوی سخت‌گیرانه TypeScript (`NestJS 11 + Fastify 5`، `Next.js 15 / React 19`، `PostgreSQL 16`، `Redis 7`، `PgBouncer` و `Nginx TLS 1.3`) مهندسی شده است. سورس‌کد تجاری محصول در مخزن خصوصی `meridian-platform` نگهداری می‌شود و این مخزن عمومی صرفاً معماری، تصمیمات معماری پاک‌سازی‌شده (ADR)، معیارهای راستی‌آزمایی‌شده و [گالری تصاویر رابط کاربری زنده](#ui-showcase) را ارائه می‌کند.

---

### ۱. کارنامه مهندسی راستی‌آزمایی‌شده (`v3.0.0`)

| ستون مهندسی | شاخص تاییدشده | سازوکار اجرا و تضمین |
| :--- | :--- | :--- |
| **پوشش آزمون خودکار** | **`274 / 274` سبز** (`262` تست Vitest در `90` فایل + `12` تست واقعی Chromium E2E) | پایپ‌لاین کامل GitHub Actions روی `ubuntu-24.04` (`5m 35s`) |
| **ایزولاسیون چندمستأجری دیتابیس** | **`45` جدول `FORCE RLS`** + `6` جدول کنترل‌پلین، `16` مهاجرت Pure-LF | نقش `app_runtime` (`NOSUPERUSER NOBYPASSRLS`) + اثبات هم‌زمانی ۱۰۰ تنانت روی ۵ سوکت |
| **یکپارچگی مالی و ممیزی** | **`8` تریگر عدم تغییرپذیری** + `MoneyAmount` چندارزی مبتنی بر `bigint` | `REVOKE UPDATE/DELETE` + تریگر `SQLSTATE 55000` + صفر محاسبه اعشاری |
| **حذف ریاضی رزرو مضاعف** | **`0` تداخل زمانی** زیر بار رقابت `>= 100 RPS` | قیدهای `btree_gist` در PostgreSQL (`23P01 -> 409`) |
| **قراردادهای API-First** | **`112` مسیر عمومی (`132` عملیات)** + **`12` مسیر داخلی** (`124` مسیر) | اعتبارسنج OpenAPI `3.1.0` با `0` ارجاع `$ref` شکسته |
| **امنیت لبه و مرورگر** | **Nonce CSP به‌ازای هر درخواست**، `0` ذخیره مرورگر، SSRF دومرحله‌ای | تست Playwright روی `1440×900` و `360×800` با `0` خطای کنسول و CSP |
| **زیرساخت و ماژولاریتی** | **`291` چک زیرساخت سبز**، `OVER_450 = 0` در `618` فایل | `dependency-cruiser` (`0` نقض) + تمرین بازیابی ایزوله DR با `app_backup` |

---

### ۲. پشته فناوری و مشخصات لایه‌ها

#### هسته بک‌اند و وب
| لایه | فناوری‌ها و نسخه‌ها | مسئولیت معماری |
| :--- | :--- | :--- |
| **هسته REST API (`@platform/api`)** | NestJS `11.0.12`، Fastify `5.2.1`، Zod `3.24.2`، Pino `9.6.0` | ۲۳ ماژول دامنه‌ای، RBAC، اورکستراتور چنددرگاهی، دفتر کل تغییرناپذیر و AI Copilot |
| **پورتال وب و ادمین (`@platform/web`)** | Next.js `15.5.29` (App Router)، React `19.2.9`، Tailwind CSS `3.4`، فونت آفلاین `Vazirmatn` | پورتال White-Label، پورتال مراجع PWA، ایستگاه کاری پرسنل، داشبورد AI و پنل ایزوله `/admin` |
| **پردازشگر ناهمزمان (`@platform/worker`)** | Node.js TypeScript، `pg@8.13.3`، `nodemailer` | دیسپچ Outbox، لغو خودکار Hold، صف انتظار FIFO، همگام‌سازی تقویم گوگل، وب‌هوک و رفرش MV |
| **گیت‌وی لبه (`@platform/channel-gateway`)** | Fastify `5.2.1`، `undici@7.3.0`، Zod | گیت‌وی کاملاً بدون دیتابیس (**Zero-DB / Zero-Master-Key**) برای تلگرام و بله با FSM جلالی |
| **هسته دامنه (`@platform/domain-kernel`)** | TypeScript خالص `5.7.3` (صفر وابستگی زمان اجرا) | شئ ارزشی `MoneyAmount` (`bigint`)، `TimeRange`، `PhoneE164` و رندرر امن قالب پیام |

#### داده و ایزولاسیون چندمستأجری
| جزء | مشخصات فنی | قواعد اجباری |
| :--- | :--- | :--- |
| **پایگاه‌داده اصلی** | PostgreSQL `16` (`btree_gist`، `pg_trgm`، `pgcrypto`) + Drizzle ORM `0.39.3` | ۴۵ جدول `FORCE RLS`، ۶ جدول کنترل‌پلین، ۱۶ مهاجرت Pure-LF و ۸ تریگر تغییرناپذیری |
| **استخر اتصال** | PgBouncer (`pool_mode=transaction`) | تنظیم `SET LOCAL app.current_tenant_id` در سطح تراکنش بدون باقیمانده نشست |
| **ذخیره‌ساز اپمرال** | Redis `7` (`maxmemory-policy=noeviction`) | Nonce یک‌بارمصرف (`SET NX`)، محدودیت نرخ، ضدتکرار MFA و قفل‌های توزیع‌شده |
| **مدل خواندن تحلیلی** | `mv_daily_tenant_metrics` پشت تابع `SECURITY DEFINER` | مسدودسازی خواندن مستقیم برای `PUBLIC` و `app_runtime`؛ محدودسازی Fail-Closed به تنانت جاری |

#### هوش مصنوعی حاکمیتی و امنیت
| حوزه | سازوکار فنی | شواهد راستی‌آزمایی |
| :--- | :--- | :--- |
| **احراز هویت و MFA** | `@node-rs/argon2`، `jose` JWT، کوکی `__Host-` `HttpOnly`، CSRF دوگانه، TOTP استاندارد RFC 6238 | تفکیک کامل Audience و کوکی‌های تنانت از کنسول Super-Admin |
| **دفاع لبه و مرورگر** | Nginx `1.27` TLS 1.3 (حذف `X-Forwarded-Host`)، Nonce CSP تصادفی در هر درخواست (`strict-dynamic`) | `localStorage=0`، `sessionStorage=0` و `0` خطای CSP/Hydration در Chromium |
| **دستیار هوشمند حاکمیتی** | RAG بومی PG16 با `pg_trgm` تحت `FORCE RLS`، سانسور PII، ریسک توضیح‌پذیر No-Show، قفل `pg_advisory_xact_lock` | تست Red-Team: `0` نشت میان‌تنانتی، قطع دقیق بودجه (`2x 200 / 8x 403`) زیر موج ۱۰تایی و مسدودسازی SSRF (`422`) |
| **گاوصندوق و وب‌هوک‌ها** | گاوصندوق write-only با `AES-256-GCM`، گارد SSRF دومرحله‌ای + TLS پین‌شده به IP + Circuit Breaker | `redirect: manual`، مسدودسازی رنج‌های خصوصی/متادیتا و امضای `HMAC-SHA256` |

#### دواپس و راستی‌آزمایی
| ستون | ابزارها | نتیجه گیت |
| :--- | :--- | :--- |
| **مونو‌ریپو و قراردادها** | `pnpm@9.15.4`، `turbo@2.4.4`، OpenAPI `3.1.0`، `dependency-cruiser` | `112` مسیر عمومی + `12` داخلی (`0` `$ref` شکسته)، `0` نقض مرزی، `OVER_450=0` (`618` فایل) |
| **CI/CD و تمرین DR** | GitHub Actions (`ubuntu-24.04`)، `postgres:16-alpine` + `redis:7-alpine` زنده، ریستور `app_backup` | اجرای کامل سبز در `5m 35s`: `262` Vitest + `12` Chromium E2E + تمرین بازیابی ایزوله PG16 |
| **کانتینرها و SLO بار** | کانتینرهای غیرریشه‌ای `read_only` (`cap_drop: ALL`)، توپولوژی‌های Compose و `k6` | `291` چک استاتیک زیرساخت سبز + ۳ سناریوی استرس‌تست `k6` |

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
    └── adr/
        ├── 01-multi-tenant-force-rls-gist-pgbouncer.md    # ADR-01: ایزولاسیون RLS، btree_gist و PgBouncer
        ├── 02-multi-currency-immutable-ledger.md          # ADR-02: چندارزی بدون توقف و دفتر کل تغییرناپذیر
        ├── 03-zero-db-channel-gateway.md                  # ADR-03: گیت‌وی پیام‌رسان Zero-DB
        ├── 04-saas-control-plane-whitelabel-webhooks.md   # ADR-04: کنترل‌پلین SaaS، دامنه‌ها و وب‌هوک SSRF
        └── 05-governed-ai-copilot-finops-lock.md          # ADR-05: دستیار AI حاکمیتی و قفل بودجه FinOps
```

<div dir="rtl">

---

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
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
  <a href="#english-version"><strong>🇺🇸 Read Documentation in English</strong></a>
  &nbsp; | &nbsp;
  <a href="#persian-version"><strong>🇮🇷 مطالعه مستندات معماری به زبان فارسی</strong></a>
  <br /><br />
</div>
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

## 7. Product UI Showcase (`noor-clinic` Synthetic Demo)

Captured directly from the production Next.js 15 build (`next start` with per-request Nonce CSP) backed by live PostgreSQL 16 `FORCE RLS` and synthetic `seed:demo` fixtures ([capture specification](assets/screenshots/README.md)):

### White-Label Booking Portal (Desktop `1440×900` & Mobile RTL `360×800`)

| Desktop Portal (`1440×900`) | Mobile RTL (`360×800`) |
| :---: | :---: |
| ![Public Booking Portal Desktop](assets/screenshots/01-public-booking-portal.png) | ![Public Booking Portal Mobile RTL](assets/screenshots/01b-public-booking-mobile-rtl.png) |

### Operational Workstation, Governed AI, Financial Reports & Security Planes

| Operational Timeline (`/dashboard/bookings`) | Governed AI & Explainable No-Show (`/dashboard/ai`) |
| :---: | :---: |
| ![Operational Timeline](assets/screenshots/02-operational-timeline.png) | ![Governed AI Copilot](assets/screenshots/03-governed-ai-copilot.png) |
| **Multi-Currency Reports (`/dashboard/reports`)** | **Encrypted Vault & Enterprise Settings (`/dashboard/settings`)** |
| ![Financial Reports](assets/screenshots/04-financial-reports.png) | ![Enterprise Settings Vault](assets/screenshots/05-enterprise-settings-vault.png) |

**Isolated SaaS Super-Admin Control Plane (`/admin`):**

![Super-Admin Control Plane](assets/screenshots/06-super-admin-plane.png)

---

## 8. License

All Rights Reserved — Copyright (c) 2026 Mahdi Mohebi Nia. See [./LICENSE](./LICENSE) for full terms covering this public architecture showcase and documentation.

---
<a name="persian-version"></a>

<div dir="rtl">

## 🇮🇷 راهنمای فارسی (مستندات معماری مِریدین)

**مِریدین (Meridian)** یک پلتفرم سازمانی چندمستأجری (Multi-Tenant) برای نوبت‌دهی، دفتر کل مالی چندارزی تغییرناپذیر، گیت‌وی پیام‌رسان بدون دیتابیس (Zero-DB) و دستیار هوشمند عملیاتی تحت حاکمیت FinOps است که بر پایه مونو‌ریپوی سخت‌گیرانه TypeScript (`NestJS 11 + Fastify 5`، `Next.js 15 / React 19`، `PostgreSQL 16`، `Redis 7`، `PgBouncer` و `Nginx TLS 1.3`) مهندسی شده است. سورس‌کد تجاری محصول در مخزن خصوصی `meridian-platform` نگهداری می‌شود و این مخزن عمومی صرفاً معماری، تصمیمات معماری پاک‌سازی‌شده (ADR)، معیارهای راستی‌آزمایی‌شده و تصاویر رابط کاربری زنده را ارائه می‌کند.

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

### ۷. نمایش زنده رابط کاربری (دموی مصنوعی `noor-clinic`)

تمام تصاویر زیر مستقیماً از بیلد Production فریم‌ورک Next.js 15 (`next start` با Nonce CSP) متصل به PostgreSQL 16 (`FORCE RLS`) و داده‌های سنتتیک `seed:demo` ثبت شده‌اند ([مشخصات ثبت تصاویر](assets/screenshots/README.md)):

| نمای دسکتاپ پورتال رزرو (`1440×900`) | نمای موبایل RTL (`360×800`) |
| :---: | :---: |
| ![پورتال رزرو عمومی دسکتاپ](assets/screenshots/01-public-booking-portal.png) | ![پورتال رزرو عمومی موبایل](assets/screenshots/01b-public-booking-mobile-rtl.png) |
| **تایم‌لاین عملیاتی پرسنل (`/dashboard/bookings`)** | **دستیار هوشمند و ریسک No-Show (`/dashboard/ai`)** |
| ![تایم‌لاین عملیاتی](assets/screenshots/02-operational-timeline.png) | ![دستیار هوشمند و ریسک No-Show](assets/screenshots/03-governed-ai-copilot.png) |
| **گزارش‌های مالی چندارزی (`/dashboard/reports`)** | **تنظیمات سازمانی و گاوصندوق رمزنگاری‌شده (`/dashboard/settings`)** |
| ![گزارش‌های مالی](assets/screenshots/04-financial-reports.png) | ![تنظیمات و گاوصندوق](assets/screenshots/05-enterprise-settings-vault.png) |

**کنترل‌پلین ایزوله سوپرادمین SaaS (`/admin`):**

![کنترل‌پلین سوپرادمین](assets/screenshots/06-super-admin-plane.png)

---

### ۸. مجوز و مالکیت معنوی

تمامی حقوق محفوظ است (All Rights Reserved — Copyright © 2026 Mahdi Mohebi Nia). برای مشاهده متن کامل شرایط مطالعه و محدودیت‌های استفاده، فایل [./LICENSE](./LICENSE) را بررسی کنید.

</div>
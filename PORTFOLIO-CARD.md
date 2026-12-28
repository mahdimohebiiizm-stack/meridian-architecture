# Portfolio Entry — Meridian (`mahdi-portfolio-cyan.vercel.app`)

- **Title:** Meridian — Multi-Tenant Enterprise Booking OS & Governed AI Copilot
- **Status Badge:** `v3.0.0 · Production-Ready`
- **Role Badge:** `Principal Architect & Full-Stack Engineer`
- **Public Architecture Repo:** `https://github.com/mahdimohebiiizm-stack/meridian-architecture`
- **One-Line Summary:** Multi-tenant SaaS booking engine, immutable multi-currency financial ledger, Zero-DB omnichannel bot gateway, and FinOps-governed AI Operations Copilot built on PostgreSQL 16 `FORCE RLS`, NestJS 11/Fastify 5, and Next.js 15.
- **Key Verified Metrics (Card Chips):**
  - `274/274 Automated Tests (262 Vitest + 12 Chromium E2E)`
  - `45 FORCE RLS Tables · 8 Immutability Triggers`
  - `124 OpenAPI 3.1 Paths · 291 Infra Gates · 0 Boundary Violations`
  - `5m 35s Full CI (Live PG16 DR + Redis 7 + Playwright)`
- **Architectural Highlights (3 Pillars):**
  1. **Zero-Leak Multi-Tenancy & Concurrency:** Least-privilege PG16 roles (`NOSUPERUSER NOBYPASSRLS`), transaction-scoped `SET LOCAL` compatible with PgBouncer transaction pooling, and `btree_gist` exclusion constraints guaranteeing zero double-bookings.
  2. **Immutable Finance & Zero-DB Edge:** Integer `bigint` multi-currency ledger protected by dual `REVOKE` + trigger locks (`SQLSTATE 55000`), multi-gateway payment failover, and a Zero-DB Telegram/Bale gateway bridged via `HMAC-SHA256` with atomic nonce replay defense.
  3. **Governed AI & Enterprise Defense-in-Depth:** Tenant-isolated `pg_trgm` RAG with PII redaction, dual-stage SSRF + IP-pinned TLS, `pg_advisory_xact_lock` monthly FinOps budget cutoff, per-request Nonce CSP, zero browser token storage, and isolated super-admin MFA plane.
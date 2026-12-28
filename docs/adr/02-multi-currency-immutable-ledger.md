# ADR-02: Zero-Downtime Multi-Currency Expand/Contract & Immutable Financial Ledger

## Context
Evolving a single-currency financial ledger into a multi-currency platform (`IRR`, `USD`, `EUR`, `AED`, `TRY`) must never cause table rewrites, service downtime, floating-point rounding drift, or mutations to append-only financial audit trails.

## Decision
1. **Expand/Contract Zero-Downtime Migrations:** Use PostgreSQL 16 metadata-only `ADD COLUMN ... NOT NULL DEFAULT` expansions paired with non-blocking `CHECK ... NOT VALID` followed by `VALIDATE CONSTRAINT` — triggering zero table rewrites and zero immutability trigger faults.
2. **Exact Integer Arithmetic:** Represent all monetary quantities in integer `bigint` minor units via a pure TypeScript `MoneyAmount` value object in `packages/domain-kernel` that rejects cross-currency arithmetic at both compile time and runtime.
3. **Append-Only Ledger & Tenant Currency Lock:** Protect `ledger_entries`, `audit_logs`, `platform_audit_logs`, and `ai_usage_ledger` with dual defenses (`REVOKE UPDATE, DELETE` + `BEFORE UPDATE OR DELETE` triggers raising `SQLSTATE 55000`). Lock `tenants.currency_code` under row-level `FOR UPDATE / FOR SHARE` synchronization once the first financial entry exists.
4. **Multi-Gateway Orchestration & Orphan Recovery:** Support Zarinpal, Zibal (automatic failover on `5xx`/timeout, never on `4xx`), and raw-body verified Stripe webhooks (`timingSafeEqual` + `metadata.tenant_id` binding), plus deterministic `paid_orphaned` atomic wallet credit recovery.

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Zero floating-point monetary arithmetic across the monorepo; deterministic lock ordering (`bookings -> payments -> customer_wallets`) preventing deadlocks; 100% append-only ledger preservation.
- **Trade-Offs:** Dual legacy/minor fields coexist during N-1 API compatibility windows until explicit contract retirement.
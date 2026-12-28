# ADR-01: Multi-Tenant `FORCE RLS`, `btree_gist` Slot Exclusivity & PgBouncer Transaction Pooling

## Context
Multi-tenant SaaS booking systems face three catastrophic failure modes: cross-tenant data leakage caused by missing application `WHERE tenant_id` filters, concurrent double-bookings (`TOCTOU` races under burst traffic), and session-state leakage when multiplexing tenant connections through PgBouncer.

## Decision
1. **Strict Role Separation:** Provision three least-privilege PostgreSQL 16 roles — `app_migrator` (DDL only), `app_runtime` (`NOSUPERUSER NOBYPASSRLS`, verified at API and Worker boot), and `app_backup` (read-only `NOSUPERUSER BYPASSRLS` strictly for DR dumps).
2. **Database-Enforced Isolation:** Enable `ENABLE + FORCE ROW LEVEL SECURITY` across all **45 tenant-scoped tables** with composite `(tenant_id, id)` primary/foreign keys. All runtime queries execute inside a transaction wrapper invoking `SET LOCAL app.current_tenant_id` (transaction-scoped, leaving zero session residue in PgBouncer `pool_mode=transaction`).
3. **Mathematical Overlap Prevention:** Enforce `EXCLUDE USING gist` constraints on provider and shared-resource half-open intervals `[start_at, end_at)` so overlapping allocations fail deterministically at commit (`SQLSTATE 23P01 -> HTTP 409`).
4. **RLS-Safe Analytical Read Models:** Revoke direct access to `mv_daily_tenant_metrics` from `PUBLIC` and `app_runtime`, exposing tenant-scoped metrics exclusively through a fail-closed `SECURITY DEFINER` function bound to `app_current_tenant_id()`.

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Zero cross-tenant leakage proven under 100 concurrent tenants multiplexed over a 5-connection pool; zero double bookings under `>= 100 RPS` contention; DR restore drill verifies all 16 migrations, 45 `FORCE RLS` tables, and 8 triggers.
- **Trade-Offs:** All runtime database access must route through the transaction wrapper, and DDL migrations / backups connect directly to PostgreSQL port `5432` bypassing PgBouncer.
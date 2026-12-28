# ADR-05: Governed AI Operations Copilot & Serialized FinOps Budget Cutoff

## Context
Adding AI assistance and no-show prediction to a multi-tenant operations platform introduces severe risks: cross-tenant RAG leakage, ungrounded hallucinations, raw customer PII exfiltration to external LLMs, SSRF via tenant-configured provider URLs, and concurrent budget overruns.

## Decision
1. **PG16-Native Tenant-Isolated RAG:** Retrieve tenant knowledge chunks using PostgreSQL 16 `pg_trgm` under `FORCE RLS` (zero `pgvector` or superuser dependency). Ungrounded queries deterministically short-circuit to a human receptionist handoff rather than hallucinating.
2. **Pre-Egress Governance & Dual-Stage SSRF:** Redact PII (phone numbers, emails, national IDs, card numbers) before external egress, apply prompt-injection & read-only tool guards, enforce Stage-1 + Stage-2 SSRF validation with IP-pinned TLS and optional `AI_ALLOWED_PROVIDER_HOSTS`, and expose instant feature Kill Switches.
3. **Explainable Deterministic No-Show Risk:** Compute transparent `0..100` risk scores with auditable contributing factors and recommended front-desk interventions (no black-box opacity).
4. **Serialized FinOps Budget Cutoff:** Serialize monthly AI spend checks under `pg_advisory_xact_lock`, reserve worst-case `maxOutputTokens` cost pre-call, and append immutable `:reconcile` delta rows into `ai_usage_ledger` (zero `UPDATE`/`DELETE`) if actual provider usage exceeds estimates.

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Red-team PG16 tests prove zero cross-tenant RAG leakage, deterministic `2x 200 / 8x 403` budget cutoff under 10x parallel bursts with zero overrun, rate-limit `429` enforcement, and Stage-1/Stage-2 SSRF blocking (`422`).
- **Trade-Offs:** Default zero-extension retrieval relies on lexical/trigram matching rather than dense vector embeddings, trading semantic recall for zero-extension operational simplicity and strict RLS enforcement.
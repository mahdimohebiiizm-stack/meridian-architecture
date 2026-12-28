# ADR-03: Zero-DB, Topology-Agnostic Omnichannel Channel Gateway

## Context
Bot webhooks (`Telegram` and `Bale`) operate at the public internet edge and often require deployment across restricted network topologies (single-node, outbound proxy, or split-edge relay) without exposing database credentials or tenant encryption master keys.

## Decision
1. **Zero-DB / Zero-Master-Key Boundary:** Isolate `@platform/channel-gateway` as a stateless Fastify 5 edge service with zero PostgreSQL drivers, zero ORM imports, and zero access to `ENVELOPE_MASTER_KEY_B64`.
2. **Signed Internal Bridge:** Route all channel operations through an internal `/v1/internal/channels/*` contract authenticated via `HMAC-SHA256` over method, path, raw body, timestamp (60s skew guard), and an atomic single-use nonce (`SET NX` in Redis / atomic memory guard).
3. **Topology-Agnostic Egress:** Switch between `direct`, `outbound_proxy` (`undici` `ProxyAgent`), and `external_relay` strictly via environment configuration with pinned messenger origins and `redirect: error`.

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Forbidden DB imports in `apps/channel-gateway` are mechanically enforced in CI via `dependency-cruiser` (`0` violations) and static infra validators (`291` checks green).
- **Trade-Offs:** Introduces one internal authenticated HTTP hop and a bounded 60-second hashed webhook auth cache.
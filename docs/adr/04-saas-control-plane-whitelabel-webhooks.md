# ADR-04: SaaS Control Plane Isolation, White-Label Domains & Dual-Stage SSRF Webhooks

## Context
Enterprise SaaS tenants require custom branded domains, encrypted secret vaults, strong staff MFA, and event-driven outbound webhooks — while platform operators require a strictly isolated super-admin control plane immune to session bleed, domain hijacking, and SSRF/DNS-rebinding attacks.

## Decision
1. **Cross-Plane Auth Isolation & Zero-Dep TOTP MFA:** Enforce separate JWT audiences, separate `__Host-` cookies, rotating refresh token family reuse detection, and zero-dependency RFC 6238 TOTP MFA with monotonic step replay protection and atomic single-use recovery codes.
2. **Verified White-Label Domains & Nonce CSP:** Require DNS TXT ownership verification before activating custom hostnames, resolve verified hosts via a narrow `SECURITY DEFINER` function (`SET search_path = pg_catalog, public`), strip untrusted `X-Forwarded-Host` at Nginx, and issue per-request CSPRNG nonces (`strict-dynamic`, zero `unsafe-inline`) from Next.js middleware.
3. **Dual-Stage SSRF Outbound Webhooks:** Validate webhook URLs at write time (Stage-1) and re-resolve DNS at dispatch time (Stage-2) blocking private/loopback/CGNAT/metadata IPv4 & IPv6 ranges (`169.254.169.254`), disabling redirects (`redirect: manual`), signing payloads with `HMAC-SHA256`, and tripping a circuit breaker after 10 consecutive failures.

## Enforced Invariants & Trade-Offs
- **Verified Invariants:** Zero browser storage (`localStorage=0`, `sessionStorage=0`) verified by Chromium E2E across `1440x900` and `360x800`; platform-admin cookies never authorize tenant routes and vice versa.
- **Trade-Offs:** Tenant webhook receivers must terminate directly at public HTTPS endpoints (3xx redirects are rejected fail-closed).
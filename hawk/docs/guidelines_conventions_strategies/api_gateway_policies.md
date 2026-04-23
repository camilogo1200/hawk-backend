# API Gateway Policies (routing, caching, hot reload, health aggregation)
- main objective:
  - Provide a single, secure entry point for POS and Admin clients with consistent policies:
    - authentication (Keycloak JWT) + device proof (DST + PoP)
    - routing and request forwarding
    - rate limiting, circuit breaking, and basic caching
  - Reduce operational coupling by validating tokens and device proof at the edge without calling Keycloak/Device Registry on the hot path.
  - Offer platform-level health aggregation for service visibility and safe rollouts.

- main responsibilities:
  - Routing and forwarding:
    - path-based routing to internal services
    - header propagation and correlation identifiers
    - request/response normalization
  - Security enforcement:
    - validate user JWT and device DST offline
    - verify PoP signature and prevent replay (nonce/timestamp)
    - enforce strict branch binding based on device claims
  - Resilience:
    - rate limiting, circuit breakers, timeouts, retries (bounded) per upstream
  - Caching:
    - small in-memory cache first
    - Redis-backed cache where multi-instance consistency is required
  - Hot reload:
    - reload upstream URLs/config safely without restarting gateway instances
  - Health aggregation:
    - expose endpoints to query microservice readiness status and dependencies

- specifications:
  1) Routing policy:
     1.1 Only Gateway is internet-exposed for APIs.
     1.2 Services are addressed by stable internal names:
         - /api/v1/orders/* -> Orders service
         - /api/v1/payments/* -> Payments service
         - etc.
     1.3 Strip hop-by-hop headers and enforce a consistent header allowlist.
     1.4 Add/propagate:
         - request_id (generated if missing)
         - correlation_id (propagate if present; generate for new flows where appropriate)
         - tenant context headers (company_id/branch_id) only when derived from verified tokens/claims
  2) Authentication & authorization at the edge:
     2.1 Required on all protected routes:
         - Keycloak user JWT (Authorization: Bearer)
         - Device Session Token (X-Device-Session)
         - Device PoP signature + nonce + timestamp
     2.2 Offline validation:
         - JWT verification keys cached (JWKS refresh)
         - device public keys cached via Device Registry events
     2.3 Immediate revocation:
         - if device disabled/session revoked in cache -> block requests (fail-closed)
     2.4 Branch binding:
         - device.branch_id claim must match request branch scope
         - reject if mismatch (fail-closed)
  3) Rate limiting:
     3.1 Apply limits at minimum per:
         - device_id
         - user_id
     3.2 Optional:
         - branch_id/company_id buckets
         - endpoint class (auth vs payments vs admin)
     3.3 Implementation:
         - Redis-backed token bucket for multi-replica correctness
         - local in-memory fast path with Redis enforcement if needed
  4) Circuit breakers and timeouts:
     4.1 Breakers are per-upstream service and per-route class.
     4.2 Timeouts are route-specific:
         - POS routes short by default; admin routes can be slightly longer
     4.3 When breaker is open:
         - fail fast with consistent error code
         - optionally serve cached read responses for safe endpoints (read-only, low risk)
  5) Caching policy:
     5.1 Memory cache first (explicit requirement):
         - cache small, high-hit data (e.g., JWKS, device key lookups, routing tables)
     5.2 Redis cache where required:
         - nonce replay store (mandatory)
         - auth revocation lists / device disabled flags (if needed for multi-replica coherence)
     5.3 Do NOT cache:
         - mutable financial command responses
         - sensitive data that increases risk
     5.4 Optional caching for safe GET endpoints:
         - short TTL, cache key includes tenant context and auth principal identifiers
  6) Hot reload of routing/service URLs (explicit requirement):
     6.1 Gateway supports hot reload to update upstream service URLs without restart.
     6.2 Safe update model:
         - load new config atomically
         - validate format and health before switching (optional)
     6.3 Config sources:
         - environment + file mount (dev)
         - ConfigMap (K8s) (later)
         - protected admin endpoint (future, optional)
  7) Health aggregation (explicit requirement):
     7.1 Gateway exposes:
         - GET /healthz (gateway liveness)
         - GET /readyz (gateway readiness)
         - GET /health/services (aggregated service status)
     7.2 Aggregation strategy:
         - query each service /readyz on a schedule (not per request)
         - cache results with short TTL (e.g., 5–15 seconds)
         - include latency and last_success timestamp
     7.3 Avoid turning health aggregation into a bottleneck:
         - no fan-out on client demand
         - background refresh only
  8) Request shaping and protections:
     8.1 Enforce max request body sizes per route.
     8.2 Apply basic WAF-like rules if needed (later).
     8.3 Enforce CORS policies for Admin web UI.
  9) Observability:
     9.1 Gateway is the primary observability choke point:
         - log request_id/correlation_id, upstream, latency, status code
     9.2 Emit metrics:
         - rate, errors, duration per route
         - rate-limit hits, breaker opens
         - nonce replay rejects
     9.3 Trace propagation:
         - generate root spans and propagate trace context downstream

- agreements on architecture:
  - Gateway is implemented as a pure reverse proxy with policies (no business logic).
  - Security is enforced at the edge:
    - Keycloak JWT + Device DST + PoP signature + nonce/timestamp replay defense.
  - Memory cache is implemented first; Redis is used where shared-state correctness is required.
  - Immediate device/session revocation is supported via Device Registry events and gateway caches (no Keycloak hot path).
  - Health aggregation endpoint exists and is implemented via background polling + caching (not request fan-out).
  - Hot reload of routing/service URLs is required and implemented safely.
  - Resilience policies (rate limit, circuit breaker, timeouts) are gateway-managed and consistent across routes.

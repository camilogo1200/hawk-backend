# 3. API Gateway
- main objective:
    - Provide a single, secure entry point for POS and Admin Web clients.
    - Enforce cross-cutting edge policies consistently (authentication, device proof, routing, rate limiting, circuit breaking, CORS).
    - Act as a pure reverse proxy and policy enforcement layer (not a business-domain owner).
    - Expose clean, versioned external surfaces that can evolve independently for POS and Admin Web.

- main responsibilities:
    - Request ingress, routing, and policy enforcement for:
        - /api/v1/pos/* (POS surface)
        - /api/v1/admin/* (Admin surface)
    - Authentication / authorization gates:
        - Validate User JWT (Keycloak), including client separation (`pos-android` vs `admin-web`).
        - Validate Device Session Token (DST) issued by Device Registry (JWT verification).
        - Verify Proof-of-Possession (PoP) signatures per request.
        - Enforce strict branch binding: requests are only allowed within the branch registered to the device.
    - Security controls:
        - Replay protection via nonce+timestamp with Redis-backed used nonce store.
        - Token caching (memory first) where safe and beneficial (e.g., parsed JWT claims).
        - Immediate revocation support via Device Registry events (device disabled / key rotated / session revoked).
    - Traffic and resilience policies:
        - Rate limiting (per device_id, per user_id, and/or per route group).
        - Circuit breaker per upstream service and/or route group.
        - Timeouts and retries policy (with care to avoid duplicating side-effects; prefer retry only on safe/idempotent operations).
    - Observability at the edge:
        - Correlation IDs (request_id), trace propagation, structured logs, basic RED metrics.
    - Health and status endpoints:
        - Gateway liveness and readiness endpoints.
        - Aggregated upstream health endpoint (cached, concurrency-limited) for operational visibility.
    - Configuration and operations:
        - Hot reload of upstream service URLs (no restart) via atomic config swap.
        - Stable configuration interfaces (env/config file) to support later staging/prod.

- specifications:
    1) No business-domain ownership:
       1.1 Gateway does not own Company/Branch state, employees, customers, or finance/order semantics.
       1.2 Gateway may enforce only generic policies based on authenticated/verified identity (user/device) and routing rules.
       1.3 Company/branch ACTIVE checks are enforced within each microservice via async Org projections (not via Gateway domain logic).
       1.4 Gateway does not compose the session/bootstrap payload; that later belongs to a dedicated read-model boundary.
    2) Client surfaces and contracts:
       2.1 Separate external APIs:
       - /api/v1/pos/* for POS, and
       - /api/v1/admin/* for Admin Web.
       2.2 Separate OAuth clients in Keycloak:
       - `pos-android` tokens are only valid for `/api/v1/pos/*`
       - `admin-web` tokens are only valid for `/api/v1/admin/*`
       2.3 Gateway enforces this via JWT audience/client_id checks.
    3) Authentication and device proof:
       3.1 Every business request must include:
       - User JWT (Keycloak)
       - DST (Device Registry)
       - X-Device-Nonce, X-Device-Timestamp, X-Device-Signature
       3.2 PoP signature payload for JSON requests binds:
       - device_session_id + nonce + timestamp + method + path(+query) + body_hash
       3.3 Nonce replay prevention:
       - Used nonce keys stored in Redis with atomic set-if-not-exists + TTL.
       - Timestamp window enforced (clock skew tolerance).
       3.4 Device public keys:
       - Warm-cached from Device Registry events through Gateway’s durable queue.
       - Key rotation supported via key_id (kid) selection.
       3.5 Immediate device disable:
       - Enforced at Gateway even if DST is not expired.
    4) Uploads and large bodies:
       4.1 JSON requests are signed end-to-end using body_hash.
       4.2 File uploads are performed using a separate upload token mechanism:
       - upload authorization is a signed JSON call
       - actual file upload uses short-lived scoped token (single-use where possible)
    5) Rate limiting:
       5.1 Implement per-route-group policies:
       - stricter limits for POS write endpoints; separate limits for Admin reads.
       5.2 Keying strategies:
       - device_id, user_id, route, and optionally branch_id.
       5.3 Prefer Redis-backed limiter to share state across gateway replicas (future).
    6) Circuit breaker and timeouts:
       6.1 Per-upstream breaker to avoid cascading failures.
       6.2 Timeouts tuned per endpoint class (reads vs writes).
       6.3 Avoid automatic retries on non-idempotent writes unless upstream guarantees idempotency keys.
    7) Health endpoints:
       7.1 GET /healthz: process liveness (no dependencies).
       7.2 GET /readyz: dependency readiness (e.g., Redis reachable; config loaded).
       7.3 GET /upstreams: aggregated service health with:
       - per-upstream timeout
       - concurrency limits
       - short caching (few seconds) to avoid upstream overload.
    8) Hot reload of service URLs:
       8.1 Gateway maintains routing config in an atomic snapshot (atomic swap).
       8.2 Reload triggers:
       - SIGHUP and/or admin endpoint (protected; future).
       8.3 In-flight requests are not disrupted; new requests see new config immediately.

- events generated on this domain:
    - (Gateway is primarily an edge component; it generally should NOT emit business events.)
    - gateway.security.auth_failed (optional, for analytics/security monitoring)
        - specific functionality for the event:
            - Emits structured security signals (rate-limited) for monitoring/alerting.
            - related services / domains :
                - Observability stack, Security auditing.
    - gateway.security.device_blocked (optional)
        - specific functionality for the event:
            - Signals repeated device failures or blocked attempts; used for incident response.
            - related services / domains :
                - Device Registry (investigation workflows), Observability.

- agreements on architecture:
    - Gateway is custom-built as a reverse proxy with policies; it is NOT a business orchestrator and does not embed domain rules.
    - Routing:
        - Separate surfaces: /api/v1/pos/* and /api/v1/admin/* for future evolution.
        - Different Keycloak clients per surface; enforced by gateway JWT validation.
    - Authentication model:
        - Always require BOTH user JWT and device credential (DST + PoP signature).
        - PoP signatures use nonce+timestamp; nonces are tracked in Redis to prevent replay across multiple gateway instances.
    - Device/session cache:
        - Gateway maintains warm cache of device public keys and status via its own durable RabbitMQ queue bound to Device Registry events.
    - Configuration:
        - DST TTL is configurable (default 1 hour), and devices proactively rotate sessions at 45–55 minutes.
        - Gateway supports hot reload of upstream URLs (atomic snapshot swap).
    - Observability:
        - Edge metrics/logs/traces are provided; Datadog preferred; LGTM optional; ELK added only for justified scenarios.

# Failure / Resilience Conventions (timeouts, retries, circuit breaker, rate limits, bulkheads)
- main objective:
    - Ensure the platform remains available and predictable under partial failures, spikes, and downstream degradation.
    - Standardize resilience behavior across Gateway and microservices so failure modes are consistent and debuggable.
    - Prevent cascading failures in an event-driven architecture (queues, consumers, DBs) while preserving correctness.

- main responsibilities:
    - Define timeouts, retry budgets, and backoff strategies for:
        - HTTP calls (when used)
        - RabbitMQ publishing/consuming
        - database operations
        - external providers (Keycloak, notifications providers)
    - Define circuit breaker and bulkhead patterns primarily at the Gateway edge.
    - Define rate limiting policies and prioritization between POS and Admin workloads.
    - Define degradation behavior: fail-closed vs fail-open per operation category.

- specifications:
    1) Default stance: async-first
       1.1 Prefer messaging over synchronous calls between services.
       1.2 Use sync calls only for:
       - low-frequency admin operations
       - read-only lookups where eventual consistency is not acceptable
       1.3 Keep the synchronous surface small to reduce cascading failure risk.
    2) Timeouts (mandatory):
       2.1 All network calls must have explicit timeouts.
       2.2 Gateway upstream timeouts:
       - short by default for POS (e.g., 1–3s) and configurable
       2.3 Service internal timeouts:
       - DB calls must have context deadlines
       - RabbitMQ publish confirms must have timeouts
       2.4 Never use “infinite” timeouts; fail fast and rely on retries where safe.
    3) Retries (bounded, safe, and differentiated):
       3.1 Never blindly retry non-idempotent operations.
       3.2 Safe retries require:
       - idempotency keys for HTTP commands
       - deterministic upserts for message handlers
       3.3 Retry policy:
       - exponential backoff with jitter
       - max attempts and max total retry time (retry budget)
       3.4 Prefer retry at the edge/client for user-facing operations if idempotency is in place.
    4) Circuit breakers (primarily Gateway, sometimes service-to-provider):
       4.1 Gateway implements circuit breakers per upstream service:
       - opens on high error rate/timeouts
       - half-open to probe recovery
       4.2 Breakers reduce cascading failures by stopping traffic to a failing service temporarily.
       4.3 External dependencies:
       - Keycloak endpoints, notification providers, object storage
       - use separate breakers to protect core operations.
    5) Rate limiting (Gateway-enforced, tenant-aware):
       5.1 Enforce limits per:
       - device_id
       - user_id
       - branch_id/company_id (optional)
       - endpoint category (auth, payments, admin)
       5.2 Differentiate workloads:
       - POS traffic has higher priority than Admin dashboards.
       5.3 Use token-bucket or leaky-bucket algorithm with Redis backing for multi-replica gateways.
    6) Bulkheads and resource isolation:
       6.1 Separate thread/worker pools in services:
       - HTTP handlers vs background consumers
       6.2 Separate RabbitMQ queues per service and per concern:
       - critical events vs low-priority events (optional)
       6.3 Limit concurrency for:
       - DB-heavy operations
       - CPU-heavy operations (e.g., cryptographic verification if moved into services)
       6.4 Use DB connection pool limits to prevent exhaustion.
    7) Backpressure and queue management (event-driven):
       7.1 Consumers must be able to slow down safely:
       - use prefetch limits
       - control concurrency
       7.2 When backlog grows:
       - scale consumers horizontally (K8s HPA based on queue depth/lag)
       - or degrade non-critical workloads.
       7.3 Poison messages:
       - bounded retries then DLQ
       - alert on sustained DLQ growth
    8) Degradation behavior (fail-closed vs fail-open):
       8.1 Fail-closed (deny) for high-risk operations:
       - device auth/proof checks
       - finance governance gates (business day must be OPEN)
       - refunds and payments execution
       8.2 Fail-open (degrade) only for low-risk reads:
       - admin dashboards (can show “data delayed”)
       - non-critical informational endpoints
       8.3 Projection staleness:
       - if critical projection unknown/outdated beyond tolerance -> fail-closed
    9) Database resilience:
       9.1 Use retries for transient DB errors with strict budgets.
       9.2 If primary DB is down:
       - commands fail fast
       - reads can fallback to replicas only if semantically acceptable.
       9.3 Migrations:
       - use safe, backwards-compatible migrations (expand/contract).
    10) Gateway caching and hot-path protections:
        10.1 Cache JWT verification keys and device public keys to avoid hot dependency calls.
        10.2 Cache auth revocation signals via events (device disabled/session revoked).
        10.3 Nonce store in Redis must be sized and TTL-managed to avoid memory blowups.
    11) Standard error taxonomy:
        11.1 Define stable error codes:
        - TIMEOUT_UPSTREAM, CIRCUIT_OPEN, RATE_LIMITED, DEPENDENCY_UNAVAILABLE
        - AUTH_INVALID, DEVICE_DISABLED, NONCE_REPLAY, TIMESTAMP_SKEW
          11.2 Ensure clients can handle these gracefully.

- agreements on architecture:
    - Resilience is centralized at the Gateway edge:
        - rate limiting, circuit breaker, routing policies, and caching.
    - Services are async-first:
        - RabbitMQ is the primary integration path; sync calls are minimized.
    - Idempotency is a prerequisite for retries:
        - idempotency keys for HTTP commands
        - event_id dedupe and deterministic upserts for consumers.
    - Fail-closed is mandatory for security and finance operations:
        - device proof, business day gates, payment/refund execution.
    - Bulkheads and backpressure are mandatory:
        - separate worker pools, queue prefetch controls, bounded retries + DLQ.

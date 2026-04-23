# API Surface & Contracts (REST/OpenAPI, versioning, POS vs Admin)
- main objective:
    - Provide a consistent, stable, and evolvable API surface for:
        - POS (Android) operational workflows
        - Admin Web management workflows
    - Standardize API conventions across services to reduce client complexity and integration drift.
    - Ensure every service exposes OpenAPI specifications (Swagger) and supports forward-compatible evolution.

- main responsibilities:
    - Define API style and protocol choices:
        - RESTful HTTP/JSON as the default for external (client-facing) APIs through the Gateway
        - internal service communication primarily via events (RabbitMQ)
        - optional gRPC for select internal high-throughput use cases later (not default)
        - GraphQL only if a strong BFF strategy emerges (future)
    - Define versioning strategy:
        - URL versioning for public APIs (v1, v2)
        - event schema versioning for asynchronous contracts
    - Define request/response standards:
        - consistent pagination, filtering, error format, idempotency, and correlation headers
    - Separate POS vs Admin concerns:
        - clear endpoint groupings, authorization rules, and rate limiting classes

- specifications:
    1) Protocol and interface boundaries:
       1.1 External client traffic goes through Gateway (single entry point).
       1.2 Public APIs are HTTP/JSON REST by default.
       1.3 Inter-service coordination is async via RabbitMQ events; avoid synchronous chains.
       1.4 Synchronous internal calls are allowed only for:
       - low-frequency admin operations
       - read-only lookups where eventual consistency is unacceptable
    2) API namespaces and versioning:
       2.1 Gateway exposes:
       - /api/v1/pos/...    (POS operations)
       - /api/v1/admin/...  (Admin operations)
       2.2 Versioning:
       - breaking changes require bumping the major version path (v1 -> v2)
       - additive changes are backward compatible and preferred
       2.3 Deprecation policy:
       - keep v1 supported while v2 rolls out (defined window later)
    3) Authentication and required headers (via Gateway conventions):
       3.1 Required for protected endpoints:
       - Authorization: Bearer <Keycloak access token>
       - X-Device-Session, X-Device-Signature, X-Device-Nonce, X-Device-Timestamp
       3.2 Correlation headers:
       - X-Request-Id (required; gateway generates if missing)
       - X-Correlation-Id (propagate)
       3.3 Tenant context:
       - derived from verified claims, not from untrusted client headers
    4) Idempotency and command safety:
       4.1 All side-effecting POST/PUT/PATCH endpoints must accept:
       - Idempotency-Key header (required for payments/refunds and other critical operations)
       4.2 Services store idempotency records and return the same result for retries.
    5) Error response standard:
       5.1 Consistent error envelope:
       - error_code (stable, machine-readable)
       - message (safe, human-readable)
       - request_id
       - details (optional, non-sensitive)
       5.2 Map gateway errors vs service errors distinctly:
       - AUTH_INVALID, DEVICE_DISABLED, NONCE_REPLAY, RATE_LIMITED, CIRCUIT_OPEN, etc.
    6) Pagination and filtering:
       6.1 Prefer cursor-based pagination for large lists; allow offset for small lists if needed.
       6.2 Standard params:
       - limit, cursor (or page/page_size)
       - sort (field, direction)
       - filters as query params (documented in OpenAPI)
    7) Resource modeling conventions (REST):
       7.1 Use nouns and resource identifiers:
       - /orders/{order_id}
       - /orders/{order_id}/deliveries
       - /payments/{payment_id}
       - /finance/branches/{branch_id}/business-days/{business_day_id}
       7.2 Use explicit action endpoints only when necessary:
       - /business-days/{id}:close
       - /refunds/{id}:approve
    8) POS vs Admin API separation:
       8.1 POS endpoints prioritize:
       - low latency and high availability
       - minimal payloads
       - operational workflows (create sale, take payment, create order, create delivery)
       8.2 Admin endpoints prioritize:
       - manage configuration and governance (employees, devices, funding accounts, business day open/close)
       - reporting access (often via Analytics service)
       8.3 Rate limiting classes:
       - POS higher priority
       - Admin lower priority (protect core operations)
    9) OpenAPI/Swagger standards:
       9.1 Each service maintains its own OpenAPI spec:
       - endpoint definitions, schemas, examples, error codes
       9.2 Gateway may publish an aggregated API catalog (optional).
       9.3 Contract changes require:
       - schema version notes
       - backward compatibility checks
    10) gRPC and GraphQL position (objective and bounded):
        10.1 gRPC is appropriate when:
        - high-throughput internal calls are unavoidable
        - strict contracts and streaming provide clear value
        - you need low-latency binary protocols at scale
          10.2 GraphQL is appropriate when:
        - a BFF consolidates multiple sources for complex UIs
        - over-fetching/under-fetching is severe
          10.3 Neither is required in v1:
        - REST + events is aligned with simplicity and your constraints.

- agreements on architecture:
    - REST/HTTP/JSON is the default public API style with OpenAPI specs for every service.
    - Gateway exposes separated namespaces for POS and Admin and applies different policy classes (rate limits, timeouts).
    - Inter-service communication is event-driven by default; synchronous calls are minimized.
    - Versioning is explicit in URL paths for APIs and in schema_version for events.
    - Idempotency keys are mandatory for side-effecting endpoints (especially finance-critical operations).
    - Standard error envelopes and correlation headers are mandatory to support investigations and auditing.

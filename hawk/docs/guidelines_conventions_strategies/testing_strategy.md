# Testing Strategy (unit/integration/contract tests, testcontainers, local compose)
- main objective:
    - Ensure correctness and confidence in a distributed, event-driven microservices platform with strong financial and security requirements.
    - Catch regressions early via layered testing (unit → integration → contract) and enforce compatibility between services and events.
    - Make testing practical for local development (docker-compose) while remaining CI-friendly (Testcontainers).

- main responsibilities:
    - Define a uniform testing pyramid across all services:
        - unit tests for domain logic and invariants
        - integration tests for DB/RabbitMQ interactions and outbox/inbox correctness
        - contract tests for REST and event schemas
        - end-to-end smoke tests through the Gateway
    - Ensure idempotency and resilience behaviors are tested:
        - retries, duplicates, out-of-order events, DLQ scenarios
    - Provide repeatable local and CI execution:
        - local compose for developer workflows
        - Testcontainers for hermetic CI runs

- specifications:
    1) Unit tests (fast, deterministic):
       1.1 Focus:
       - domain invariants (quantities, state transitions)
       - idempotency logic (idempotency keys, dedupe maps)
       - canonical request signing string builder (for PoP verification utilities)
       1.2 Mock boundaries:
       - no real DB, no RabbitMQ
       1.3 Required for:
       - Orders state machine transitions
       - Finance Governance rules (open/close preconditions)
       - Ledger double-entry validation
       - Gateway policy modules (rate limiting decisions, circuit breaker state logic)
    2) Integration tests (service + real dependencies):
       2.1 Use Testcontainers in CI for:
       - PostgreSQL
       - RabbitMQ
       - Redis (where needed: nonce store)
       2.2 Validate transactional outbox:
       - write domain state + outbox in one transaction
       - publisher publishes and marks outbox published on confirm
       2.3 Validate inbox/processed:
       - duplicate event deliveries do not double-apply side effects
       2.4 Validate DB migrations:
       - service boots on a clean DB
       - migrations apply successfully
    3) Contract tests (compatibility across services):
       3.1 REST contracts:
       - validate OpenAPI specs are up-to-date and examples match responses
       - enforce error envelope consistency
       3.2 Event contracts:
       - maintain schemas for each event_type + schema_version
       - ensure consumers can parse N and N-1 versions during rollouts
       3.3 Consumer-driven contracts (recommended):
       - consumers define expectations for events/REST
       - producers verify in CI before releasing
    4) End-to-end smoke tests (system-level):
       4.1 Bring up docker-compose and run smoke tests through the Gateway:
       - device registration flow (where feasible for test)
       - business day open
       - cashier session open
       - create sale + payment succeeded
       - ledger posting observed
       - create order + partial delivery
       4.2 Validate cross-service invariants:
       - branch_financial_day_id propagation
       - audit records created in each service
       - correlation_id links across logs/events
    5) Event-driven edge cases (must test):
       5.1 Duplicate events:
       - send same event_id twice => exactly one state change
       5.2 Out-of-order events:
       - apply production updates with versioning
       - confirm older versions are ignored
       5.3 Poison messages:
       - force handler failure -> retries -> DLQ
       - ensure other messages continue to be processed
       5.4 Backpressure:
       - simulate backlog; verify prefetch limits and worker concurrency controls
    6) Security testing (platform-critical):
       6.1 Gateway auth tests:
       - invalid user JWT
       - invalid/expired DST
       - signature mismatch
       - nonce replay
       - timestamp skew beyond window
       - device disabled/session revoked
       6.2 Redaction tests:
       - ensure logs never include secrets (tokens, pairing codes, upload tokens)
    7) Performance and reliability tests (targeted, not everywhere):
       7.1 Load tests (later stage):
       - gateway throughput and latency under rate limiting
       - queue ingestion and consumer throughput
       7.2 Soak tests for:
       - long-running message processing stability
       - memory growth (nonce store TTL correctness, cache size)
    8) Local developer workflow:
       8.1 docker-compose:
       - primary way to run the system locally end-to-end
       8.2 Make targets (recommended later):
       - up/down, reset, run tests, seed data
       8.3 Test data:
       - deterministic seeds for branches, devices, employees, funding accounts
    9) CI workflow (baseline):
       9.1 Run:
       - lint/static checks
       - unit tests
       - integration tests with Testcontainers
       - contract verification
       9.2 Publish:
       - OpenAPI artifacts
       - event schema artifacts
       - container images (multi-stage builds)

- agreements on architecture:
    - Tests are layered:
        - unit for invariants and core logic
        - integration for DB/RabbitMQ/Redis correctness (outbox/inbox)
        - contract tests for REST and event schemas
        - end-to-end smoke tests via docker-compose + Gateway
    - Testcontainers is the CI default for hermetic dependency testing.
    - Event-driven edge cases (duplicates/out-of-order/DLQ) are mandatory test scenarios due to at-least-once delivery.
    - Security tests at the Gateway are mandatory (DST + PoP + nonce/timestamp).
    - docker-compose remains the primary local E2E environment to mirror production topology.

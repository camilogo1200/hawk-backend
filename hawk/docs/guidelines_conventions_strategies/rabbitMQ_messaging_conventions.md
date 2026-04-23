# RabbitMQ Messaging Conventions (Outbox/Inbox, Event Naming, Idempotency)
- main objective:
    - Define consistent, reliable, and scalable event-driven communication across microservices using a shared RabbitMQ cluster.
    - Guarantee correctness under at-least-once delivery by enforcing idempotent consumers and transactional publishing patterns.
    - Standardize event naming, envelopes, routing, retries, and dead-letter handling to reduce integration drift.

- main responsibilities:
    - Event publication reliability:
        - ensure no “DB commit succeeded but event was lost”
        - ensure events are published exactly once from the producer’s perspective (best-effort) via Outbox
    - Consumer correctness:
        - ensure consumers can process duplicates safely (Inbox/Processed pattern)
        - support retries and dead-letter queues without data corruption
    - Inter-service contract consistency:
        - standard event names, versions, schemas, and metadata
        - predictable routing keys and exchange types
    - Operational resilience:
        - backpressure handling, poison message isolation, monitoring of lag and DLQs

- specifications:
    1) Delivery semantics:
       1.1 The system assumes at-least-once delivery (duplicates can happen).
       1.2 Exactly-once end-to-end is not assumed; correctness is achieved via idempotency + dedupe.
    2) Event envelope (mandatory metadata fields):
       2.1 event_id: globally unique identifier (UUID).
       2.2 event_type: stable name (e.g., payments.payment_succeeded).
       2.3 schema_version: integer or semantic version.
       2.4 produced_at: timestamp of production.
       2.5 producer_service: service name.
       2.6 correlation_id: ties related actions and events.
       2.7 causation_id: the triggering request_id or event_id.
       2.8 tenant context (when applicable):
       - company_id, branch_id
       - branch_financial_day_id (for finance-relevant events)
       2.9 actor/device context (when applicable):
       - keycloak_user_id
       - device_id
       - device_session_id (optional)
    3) Event naming and vocabulary:
       3.1 Use dot-separated nouns and past-tense facts:
       - domain.entity.action (e.g., orders.order_created, finance.bfd_opened)
       3.2 Avoid “command-ish” names for events (events describe facts, not intentions).
       3.3 Maintain a domain event catalog (this document is the seed).
    4) Exchanges, routing keys, and queues:
       4.1 Use topic exchanges per domain (recommended):
       - exchange: payments.events, routing_key: payments.payment_succeeded
       4.2 Consumers bind queues with patterns:
       - e.g., bind `sales.payments.q` to `payments.*`
       4.3 Each service owns its queues:
       - durable queues, not shared between services
       4.4 Gateway has its own durable queues for device/org updates (explicit decision already applied).
    5) Producer reliability: Transactional Outbox pattern (mandatory for state-changing events):
       5.1 Write domain state + outbox row in the same DB transaction.
       5.2 A publisher component reads outbox rows and publishes to RabbitMQ.
       5.3 Only mark outbox row as published after broker confirms (publisher confirms).
       5.4 If publish fails, retry with backoff; never lose the outbox row.
       5.5 Outbox record includes:
       - event_id, event_type, routing_key, payload, created_at, publish_attempts, last_error
    6) Consumer correctness: Inbox/Processed pattern (mandatory for side-effecting handlers):
       6.1 On consume, dedupe using event_id:
       - if event_id already processed => ack and skip
       6.2 Store processed markers in the consumer DB (preferred) or Redis (acceptable for short windows):
       - processed_events(event_id, processed_at, handler_name)
       6.3 Handlers must be idempotent even beyond event_id dedupe:
       - use deterministic upserts by domain identifiers (payment_id, refund_id, journal_entry_id).
       6.4 Processing should be transactional:
       - apply state changes + record processed event in a single DB transaction.
    7) Ordering and consistency expectations:
       7.1 Do not assume global ordering across services.
       7.2 Prefer per-aggregate ordering when needed:
       - use routing keys that allow partitioning by aggregate id (e.g., order_id) if necessary.
       7.3 Consumers must tolerate out-of-order events:
       - use versions (monotonic sequence) for mutable read models (recommended for production updates).
    8) Retry strategy and poison messages:
       8.1 Use bounded retries with exponential backoff (consumer side).
       8.2 After max attempts, dead-letter the message with error metadata.
       8.3 DLQ messages require tooling/runbooks:
       - inspect, fix root cause, optionally replay.
       8.4 Poison-message handling must not block the whole queue:
       - isolate by per-message retry and DLQ.
    9) Idempotency keys and business commands:
       9.1 Public write APIs should accept an idempotency key header:
       - required for payments/refunds and other side-effecting operations
       9.2 Services store idempotency keys with:
       - scope (client/device), endpoint, request hash, created_at, response snapshot (optional)
       9.3 If same idempotency key is retried, return the original result.
    10) Schema evolution:
        10.1 Additive changes are preferred.
        10.2 Producers bump schema_version when making breaking changes.
        10.3 Consumers must support N and N-1 versions during rollouts.
        10.4 Maintain compatibility windows and migration notes.
    11) Security:
        11.1 Do not publish secrets on the bus (tokens, passwords, setup codes).
        11.2 Events should carry identifiers and metadata, not sensitive payloads.
        11.3 Consider message-level signing only if threat model requires it; TLS + broker auth is baseline.
    12) Observability for messaging:
        12.1 Emit metrics:
        - publish success/failure, retries
        - consume rate, handler latency
        - queue depth, DLQ depth, lag
          12.2 Tracing:
        - correlate request_id to event_id (publish) and event_id to downstream processing spans.

- agreements on architecture:
    - Shared RabbitMQ cluster is the chosen messaging backbone (simplest ops).
    - Integration is “async always” between services; synchronous calls are minimized and avoided on hot paths.
    - Outbox is mandatory for any event emitted from a DB state transition.
    - Inbox/Processed is mandatory for any consumer that applies side effects.
    - Idempotency is mandatory at:
        - API command level (idempotency keys),
        - message handling level (event_id dedupe),
        - and domain level (deterministic upserts).
    - Queue ownership is per service; each service has durable queues and DLQs.
    - Event vocabulary and naming are standardized using the domain.* pattern and versioned schemas.

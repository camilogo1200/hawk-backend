# Operations Checklist per Service
(Architecture Explainer with Practical Standards)

## Main objective
- Provide a uniform operational baseline for every microservice and the API Gateway.
- Ensure each service is:
    - observable (logs/metrics/traces)
    - auditable (append-only audit trail)
    - resilient (timeouts/retries/idempotency)
    - operable (health endpoints, graceful shutdown, DLQ handling)
    - deployable (safe rollouts, compatibility, migrations)

Language:
- **MUST** = required
- **SHOULD** = strongly recommended
- **MAY** = optional

---

# 1) Checklist categories (applies to every service)

## 1.1 Identity & access (Gateway + internal)
- **MUST**
    - authenticate requests (user JWT + device proof) at Gateway for protected routes
    - services validate authorization using Staff projections (no hot-path Keycloak calls)
- **SHOULD**
    - enforce branch/company scoping at service boundary (do not trust client-provided tenant headers)
- **MAY**
    - add internal service-to-service auth (mTLS) later

## 1.2 Health & readiness
- **MUST**
    - `GET /healthz` liveness: process alive only
    - `GET /readyz` readiness: safe to receive traffic
        - DB reachable if required
        - RabbitMQ reachable if publishing/consuming is critical
        - required config loaded
- **SHOULD**
    - expose dependency status in readiness details (without leaking secrets)
- **MAY**
    - add `GET /debugz` for controlled diagnostics (admin-only)

## 1.3 Graceful startup/shutdown
- **MUST**
    - retry dependency connections on startup with backoff
    - on shutdown:
        - stop accepting new HTTP traffic
        - stop consuming new messages
        - finish in-flight handlers within a bounded timeout
- **SHOULD**
    - drain consumers before exit to reduce reprocessing
- **MAY**
    - add “maintenance mode” toggles (future)

## 1.4 Logging (structured) and correlation
- **MUST**
    - JSON structured logs to stdout/stderr
    - include: service, env, level
    - include when known:
        - request_id, correlation_id, causation_id
        - event_id (for consumer logs)
        - company_id, branch_id, business_day_id
        - keycloak_user_id, device_id
    - never log secrets (tokens/signatures/pairing/setup/upload tokens)
    - avoid raw PII (IDs only)
- **SHOULD**
    - define stable error_code taxonomy per service

## 1.5 Metrics
- **MUST**
    - HTTP metrics: rate/errors/duration (per route)
    - consumer metrics:
        - messages processed/sec
        - handler error count
        - processing duration
    - DB pool metrics:
        - open connections, waits, saturation (as available)
- **SHOULD**
    - business/flow counters:
        - payments success/failure counts
        - refunds pending approvals count
        - ledger posting failures
- **MAY**
    - SLO dashboards and error budgets later

## 1.6 Tracing
- **SHOULD**
    - propagate trace context from Gateway
    - create spans for:
        - inbound request
        - DB transaction
        - publish event
        - consume event (tag with event_id)
- **MAY**
    - sampling strategies per environment

## 1.7 Audit (append-only per service)
- **MUST**
    - append-only audit table for each service
    - record every state mutation and sensitive action:
        - who (keycloak_user_id), device_id
        - what (entity_type/entity_id, action_type)
        - when (occurred_at)
        - where (company_id/branch_id)
        - finance context (business_day_id when relevant)
        - correlation identifiers
- **SHOULD**
    - include reason codes for approvals/cancellations/refunds

## 1.8 Data integrity & idempotency
- **MUST**
    - command endpoints support idempotency keys for critical mutations
    - consumer handlers implement event_id dedupe (Inbox/Processed)
    - side effects are deterministic upserts, not “blind inserts”
- **SHOULD**
    - version checks for out-of-order events where entity_version exists
- **MAY**
    - periodic reconciliation jobs for finance-critical joins (payments ↔ ledger)

## 1.9 Messaging reliability (Outbox/Inbox + DLQ)
- **MUST**
    - Outbox for all state-changing event emissions
    - Inbox/Processed store for dedupe
    - bounded retries; poison → DLQ
- **SHOULD**
    - DLQ alerts and runbooks per queue
    - replay tooling (batch replay; canary replay first)
- **MAY**
    - centralized replay orchestrator later

## 1.10 Database migrations and rollback safety
- **MUST**
    - migrations are repeatable and run on fresh DB
    - expand/contract discipline for schema changes
- **SHOULD**
    - migration locks and safe concurrency (avoid two instances racing)
- **MAY**
    - automated migration checks in CI

## 1.11 Rate limiting / circuit breaking / timeouts (where applicable)
- **MUST**
    - explicit timeouts for outbound calls
    - bounded retries with backoff
- **SHOULD**
    - gateway breakers/timeouts tuned by route class (POS vs Admin)
- **MAY**
    - per-service internal bulkheads for heavy workloads

---

# 2) Service-specific checklists (what to verify for each)

## 2.1 API Gateway (edge enforcement)
- **MUST**
    - validate user JWT offline (JWKS cache)
    - validate DST offline and PoP signature
    - nonce replay defense (Redis SETNX + TTL)
    - rate limiting (per device_id and user_id minimum)
    - circuit breakers per upstream
    - health aggregation endpoint (background polling + cache)
    - hot reload routing config safely (atomic swap)
- **SHOULD**
    - cache JWKS and device keys with controlled refresh
    - emit policy metrics: auth failures, nonce replays, breaker opens
- **MAY**
    - admin-only debug endpoints for route table inspection

## 2.2 Organization Service
- **MUST**
    - emit org.* events via Outbox on company/branch status changes
    - provide read APIs for admin governance screens
    - audit all lock/unlock actions
- **SHOULD**
    - projection rebuild support: “export branches/companies snapshot” endpoint
- **MAY**
    - branch policy configuration (future)

## 2.3 Device Registry Service
- **MUST**
    - pairing/setup token issuance with TTL + revocation
    - device approval workflow (manager/owner scoped)
    - device key rotation events (device-key updates published)
    - device session lifecycle and revocation (DST)
    - audit: device approvals, revocations, key rotations
- **SHOULD**
    - “device status snapshot export” for rebuilding gateway caches
- **MAY**
    - additional device attestation mechanisms later

## 2.4 Staff Service
- **MUST**
    - maintain staff role/assignment truth for authorization projections
    - emit staff.* events on role/assignment/status changes
    - audit: employee creation, disablement, role changes
- **SHOULD**
    - expose “staff projection snapshot export” for consumers
- **MAY**
    - fine-grained permission model beyond roles (future)

## 2.5 Customer Service (PII owner)
- **MUST**
    - enforce company-scoped access control
    - never emit PII in events (IDs only)
    - anonymization workflow with audit entry
    - audit: customer create/update/anonymize
- **SHOULD**
    - normalized search fields (phone/email) only inside this service (if needed)
- **MAY**
    - customer merge/dedup operations later

## 2.6 Sales Service
- **MUST**
    - record sales with idempotency keys for create operations (critical)
    - emit sales.* via Outbox
    - audit: sale creation/void/corrections (if supported)
- **SHOULD**
    - reconciliation metric: sales count vs payment count per business_day_id
- **MAY**
    - void/adjustment workflows (future)

## 2.7 Payments Service
- **MUST**
    - idempotency keys mandatory for payment capture and refund execution
    - refund workflow supports approval gating (manager approval)
    - emit payments.* (succeeded/failed/refund states) via Outbox
    - strict fail-closed behavior under uncertainty
    - audit: payment attempts, refund request/approval/execution
- **SHOULD**
    - safeguard replay: never re-execute external payment if already executed
- **MAY**
    - provider integration health checks later

## 2.8 Cash Management Service
- **MUST**
    - cashier session open/close invariant enforcement (drawer lifecycle)
    - cash movement recording idempotently
    - emit cash.* via Outbox
    - audit: session open/close, adjustments, drops/payouts
- **SHOULD**
    - variance reporting metrics and alerts
- **MAY**
    - advanced cash reconciliation later

## 2.9 Ledger Service
- **MUST**
    - double-entry invariants enforced on every posting
    - dedupe consumption of sales/payments/cash events
    - emit ledger.* for posted entries (as facts)
    - audit: journal postings and corrections
- **SHOULD**
    - reconciliation: detect missing postings (payments without journal)
- **MAY**
    - period close semantics later

## 2.10 Finance Governance Service
- **MUST**
    - enforce business day gating rules (bfd open/close)
    - ensure operations reference business_day_id
    - audit: approvals for open/close; funding account changes
    - emit finance.* via Outbox
- **SHOULD**
    - snapshot export endpoint for projections
- **MAY**
    - multi-day reconciliation and carry-over later

## 2.11 Orders Service
- **MUST**
    - enforce order lifecycle state machine + invariants (ordered/produced/defective)
    - support partial delivery state transitions
    - idempotency for state-changing commands
    - consume delivery.* and manufacturing.* idempotently
    - emit orders.* via Outbox
    - audit: state transitions, cancellations, payment failures, delivery-related transitions
- **SHOULD**
    - reconciliation: delivered_qty must not exceed deliverable_qty
- **MAY**
    - multi-SKU future boundary review flagged

## 2.12 Delivery Service
- **MUST**
    - delivery record creation idempotent
    - delivery cancellation with audit
    - emit delivery.* via Outbox
    - store tracking fields (carrier/tracking_id) without implementing carrier workflows
- **SHOULD**
    - enforce delivery sums and constraints (partial deliveries aggregate correctly)
- **MAY**
    - carrier workflow later

## 2.13 Manufacturing / Production Service
- **MUST**
    - production updates idempotent
    - emit manufacturing.* via Outbox
    - audit: production start/update/finish and defect reporting
- **SHOULD**
    - monotonic produced/defective counters with validation
- **MAY**
    - work-center scheduling later

## 2.14 Assets / Attachments Service
- **MUST**
    - short-lived upload tokens
    - secure storage + metadata
    - audit: upload token issuance, asset creation, access events (as needed)
    - emit assets.* when assets are created/linked
- **SHOULD**
    - antivirus/malware scanning pipeline later (optional but prudent)
- **MAY**
    - lifecycle policies (archive/expiry) with retention config

## 2.15 Notifications Service
- **MUST**
    - idempotent send requests (dedupe)
    - retries with backoff; poison messages to DLQ
    - audit: notification intent and delivery status
- **SHOULD**
    - provider abstraction for email/WhatsApp
- **MAY**
    - user preferences and quiet hours later

## 2.16 Product Catalog Service
- **MUST**
    - manage product types/templates and attribute schema definitions
    - validate spec schemas referenced by Orders
    - emit catalog.* via Outbox
    - audit: schema changes (high governance importance)
- **SHOULD**
    - version attribute schemas to support historical orders
- **MAY**
    - richer validation rules later

## 2.17 ETL / Analytics Service
- **MUST**
    - consume events idempotently and store aggregates separate from OLTP
    - dashboards: branch open-day movement volumes, payment method distribution, funding account activity, balances
    - track ingestion lag and failures; DLQ handling
- **SHOULD**
    - backfill/rebuild capability from snapshots/events
- **MAY**
    - anomaly detection later

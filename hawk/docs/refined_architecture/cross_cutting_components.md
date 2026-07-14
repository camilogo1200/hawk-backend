# Cross-Cutting Components

> **Version:** 2.1 (Refined — Kafka-only launch, projection-authoritative BFD, Go platform services)
> **Date:** 2026-07-01

---

## 1. Messaging Infrastructure

### 1.1 Apache Kafka (Audit-Critical Domains)

Kafka is the primary event backbone for all domains where event replay, ordering, and retention matter.

**Deployment:** Kafka cluster with Schema Registry (Confluent or Apicurio).

**Topics follow the convention:** `{domain}.{entity}.{action}`

| Topic Pattern | Partition Key | Retention | Purpose |
|---------------|--------------|-----------|---------|
| `commerce.sales.*` | `sale_id` | 90 days | Sale lifecycle events |
| `commerce.payments.*` | `sale_id` | 90 days | Payment events |
| `commerce.catalog.*` | `product_id` | 7 days | Catalog change events |
| `finance.bfd.*` | `branch_id` | 365 days | BFD lifecycle (audit) |
| `finance.money.*` | `branch_id` | 365 days | Money movements (audit) |
| `finance.ledger.*` | `branch_id` | 365 days | Ledger postings (audit) |
| `finance.approval.*` | `branch_id` | 90 days | Approval workflows |
| `finance.snapshot.*` | `branch_id` | 365 days | Daily snapshot events |
| `fulfillment.order.*` | `order_id` | 90 days | Order lifecycle |
| `identity.staff.*` | `staff_id` | 30 days | Staff changes |
| `identity.branch.*` | `branch_id` | 30 days | Branch configuration |
| `identity.device.*` | `device_id` | 30 days | Device lifecycle |
| `sync.operations.*` | `branch_id` | 7 days | Offline operation batches |
| `sync.reconciliation.*` | `device_id` | 7 days | Sync results |

**Partition strategy:**
- All events for the same aggregate go to the same partition (ordering guaranteed)
- Partition key is the aggregate ID (e.g., `sale_id`, `branch_id`)
- Cross-aggregate ordering is not guaranteed by the broker — handled by causation_id and timestamps at application level

**Consumer groups:** One consumer group per service per topic. Consumer group ID convention: `{service-name}.{topic-name}`

### 1.2 RabbitMQ — DEFERRED at launch (v2.1 decision)

**The platform launches Kafka-only.** RabbitMQ's two planned channels are reassigned:

| Former RabbitMQ channel | Replaced by |
|-------------------------|-------------|
| `notifications.fanout` | The extracted **Notifications service (Go)** consumes trigger events **directly from Kafka** (`finance.approval.*`, `fulfillment.order.status_changed`, `sync.flagged.operation`, ...) |
| `cache.invalidation` | Event-driven invalidation via existing Kafka consumption + TTL fallback; where a lightweight signal is still needed, **Redis pub/sub** (Redis is already deployed) |

Rationale: a second broker means a second client stack, DLQ convention, and monitoring surface — to serve two low-value channels. RabbitMQ remains a documented **future extraction** if fire-and-forget fanout volume ever justifies it; the event envelope is broker-agnostic, so the migration path stays open.

### 1.3 Event Envelope Standard

Every event follows this envelope (broker-agnostic — Kafka today, any future broker tomorrow):

```json
{
  "event_id": "019e43d5-2682-7207-8daa-a465c23369c7",
  "event_type": "commerce.sale.completed",
  "aggregate_id": "sale-10042",
  "aggregate_type": "Sale",
  "causation_id": "019e43d5-1111-7207-8daa-a465c23369c7",
  "correlation_id": "019e43d5-0000-7207-8daa-a465c23369c7",
  "schema_version": 1,
  "timestamp": "2026-05-20T10:30:00.000Z",
  "source_service": "hawk-commerce",
  "tenant_id": "org-001",
  "branch_id": "branch-007",
  "performed_by": "staff-123",
  "payload": { ... }
}
```

| Field | Purpose |
|-------|---------|
| `event_id` | Globally unique, used for idempotent consumption (inbox dedup) |
| `causation_id` | The event or command that directly caused this event |
| `correlation_id` | The originating user request that started the chain |
| `schema_version` | Integer version for schema evolution (consumers handle version upgrades) |
| `source_service` | Producing service artifact name |
| `performed_by` | Staff ID of the human who triggered the action |

### 1.4 Transactional Outbox Pattern

Every service publishes events via the Outbox pattern:

1. Business operation and event record are written in the **same database transaction**
2. A background poller (or Debezium CDC) reads the `outbox` table and publishes to Kafka
3. Published events are marked as sent (or deleted by Debezium)

```sql
CREATE TABLE outbox (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type  VARCHAR(100) NOT NULL,
    aggregate_id    VARCHAR(100) NOT NULL,
    event_type      VARCHAR(200) NOT NULL,
    payload         JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ          -- NULL until published
);
```

### 1.5 Inbox / Idempotency Pattern

Every event consumer deduplicates using the Inbox:

```sql
CREATE TABLE inbox (
    event_id        UUID PRIMARY KEY,
    event_type      VARCHAR(200) NOT NULL,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at    TIMESTAMPTZ          -- NULL until processed
);
```

Consumer logic:
1. Check if `event_id` exists in inbox → if yes, skip (already processed)
2. Insert `event_id` into inbox
3. Process the event
4. Update `processed_at`
5. All within the same database transaction as the business logic

---

## 2. Security Architecture

### 2.1 Authentication

#### Keycloak Topology

```
Realm: hawk (single realm, multi-tenant via custom claims)

Clients:
  hawk-pos-android      Public   Auth Code + PKCE   scope: pos, offline_access
  hawk-management-web   Public   Auth Code + PKCE   scope: management
  hawk-backoffice-web   Public   Auth Code + PKCE   scope: backoffice
```

**Grant type:** Authorization Code + PKCE **only**. ROPC (Resource Owner Password Credentials) is not configured. It is deprecated in OAuth 2.1 and breaks MFA, SSO, and Keycloak upgrade paths.

#### Dual-Principal Model (POS)

Every POS request carries two authenticated identities:

| Principal | Mechanism | Issuer | Validated At |
|-----------|-----------|--------|-------------|
| **User (Staff)** | JWT (access + refresh tokens) | Keycloak | Gateway (Spring Security) |
| **Device (POS)** | Device Session Token (DST) + PoP signature | Device Registry (Identity service) | Gateway (DevicePopVerificationFilter) |

The DST is acquired after user authentication, binding a specific staff member to a specific device for the session duration. See [POS Authentication Flows](../clients/pos/02_authentication_flows.md) for the full dual-principal login sequence.

#### Token Configuration

| Parameter | POS Client | Management Web | Back-Office Web |
|-----------|-----------|----------------|-----------------|
| Access token TTL | 15 min | 15 min | 15 min |
| Refresh token TTL | 72 hours | 8 hours | 8 hours |
| Refresh token rotation | Enabled | Enabled | Enabled |
| `offline_access` scope | Yes | No | No |
| `aud` claim | `hawk-pos-android` | `hawk-management-web` | `hawk-backoffice-web` |

**Audience validation:** The Gateway validates the `aud` claim. A POS token cannot be used against management endpoints, and vice versa. This prevents token reuse across client types.

**Offline authentication (POS only):** When offline, POS verifies staff PIN locally against a server-synced bcrypt hash. The server is the authoritative source for PIN hashes (enforces branch-uniqueness). Credential age policy enforced (default 48h). See [Offline Sync Protocol](business_flows/03_offline_sync_protocol.md).

#### Authentication Audit Trail

All authentication events are published to Kafka topic `identity.auth.*`:
- `identity.auth.login_success` — online login (all clients)
- `identity.auth.login_failed` — failed online login
- `identity.auth.token_refreshed` — silent token refresh
- `identity.auth.logout` — staff sign-out
- `identity.auth.offline_login` — POS offline PIN auth (synced on reconnect)
- `identity.auth.lockout_triggered` — brute force lockout (online or offline, synced)
- `identity.auth.dst_issued` — device session token issued

### 2.2 Authorization

- **RBAC**: Role-based access control via Keycloak realm roles
- **Scope-based route isolation**: Gateway enforces `scope` claim to restrict routes (POS routes require `pos` scope, management routes require `management` scope)
- **Local projections**: Each service maintains a local projection of staff permissions (event-fed from Identity service)
- **Fail-closed**: If the permission projection is stale beyond the defined tolerance (30 seconds for POS operations), the operation is rejected with HTTP 503

### 2.3 Device Security

- **Device enrollment**: POS devices are enrolled via the Device Registry with a unique key pair
- **Device-user binding**: DST is issued per login session, binding a staff identity to a device identity
- **PoP (Proof of Possession)**: Each request from a POS device includes a PoP signature proving the device holds its private key
- **Nonce replay defense**: Each PoP includes a nonce checked against Redis (TTL-based expiry)
- **DST rotation**: Device Session Tokens are short-lived and rotated periodically
- **Cross-device brute force detection**: Failed PIN attempts from all devices are aggregated on the server during sync. Exceeding thresholds triggers server-side account suspension.

### 2.4 PIN Management

- **Server as source of truth**: PIN hashes are stored on the server and synced to devices. Devices do not generate PINs independently.
- **Branch-unique PINs**: Server enforces uniqueness within a branch to enable PIN-only offline auth (no username entry).
- **PIN complexity rules**: No sequential (1234), no repeated (1111), 4-6 digits.
- **PIN change event**: `identity.staff.pin_changed` published on change. Other devices update on next online login.

### 2.5 PCI DSS — Out of Scope

Hawk never handles raw card data. All card payment processing is delegated to a PCI-compliant PSP:

- POS Android app integrates PSP's mobile SDK (Stripe Terminal, Adyen POS, etc.)
- Card tap/insert is processed by the PSP SDK directly
- Hawk Payments module receives only tokenized results (`psp_token`, `psp_transaction_id`)
- Refunds are processed via PSP API using the original transaction reference

---

## 3. API Gateway (Spring Cloud Gateway)

See [Gateway Architecture](gateway/gateway_architecture.md) for full specification.

Summary: Spring Cloud Gateway provides routing, rate limiting, JWT validation, CORS, and trace propagation. Three custom filters handle device PoP/DST verification, nonce replay defense, and tenant context injection.

---

## 4. Observability

### 4.1 Distributed Tracing

- **OpenTelemetry** for trace propagation across services
- **Correlation ID** propagated via HTTP headers (`X-Correlation-Id`) and Kafka event envelope
- Every log entry includes: `correlation_id`, `tenant_id`, `branch_id`, `staff_id`

### 4.2 Metrics (Micrometer)

| Metric Category | Examples |
|----------------|----------|
| **Business** | Sales per minute, checkout latency p95/p99, sync operations per branch |
| **Infrastructure** | Kafka consumer lag, outbox table size, Redis hit/miss ratio |
| **Health** | Projection staleness per service, BFD state cache age |

### 4.3 Structured Logging

JSON-formatted logs with MDC context:

```json
{
  "timestamp": "2026-05-20T10:30:00.000Z",
  "level": "INFO",
  "service": "hawk-commerce",
  "correlation_id": "019e43d5-0000-...",
  "tenant_id": "org-001",
  "branch_id": "branch-007",
  "staff_id": "staff-123",
  "message": "Checkout completed",
  "checkout_state": "Completed",
  "sale_id": "sale-10042",
  "duration_ms": 245
}
```

### 4.4 Health Endpoints

Every service exposes Spring Boot Actuator health endpoints:

| Endpoint | Purpose |
|----------|---------|
| `/actuator/health/liveness` | Kubernetes liveness probe |
| `/actuator/health/readiness` | Kubernetes readiness probe (includes DB, Kafka, Redis checks) |
| `/actuator/health/projection-staleness` | Custom: reports max staleness of local projections |

---

## 5. Data Storage Strategy

### 5.1 Database-per-Service

| Service | Database | Schema |
|---------|----------|--------|
| Identity & Platform | `hawk_identity_db` | `identity` |
| Commerce | `hawk_commerce_db` | `commerce` |
| Finance | `hawk_finance_db` | `finance` |
| Fulfillment | `hawk_fulfillment_db` | `fulfillment` |
| Customer (Go) | `hawk_customer_db` | `customer` (PII isolated here; **Postgres RLS** for tenancy — language-agnostic enforcement) |
| Notifications (Go) | `hawk_notifications_db` | `notifications` (PostgreSQL JSONB; templates, delivery log) |
| Event Archiver (Go) | — | Object storage (MinIO local / S3-compatible prod): raw events as date/topic-partitioned JSONL/Parquet |
| Analytics (deferred) | `hawk_analytics_db` | Built later on top of Kafka retention + archive |

No cross-database queries. No shared schemas. Data sharing is via events only.

**Storage policy (v2.1):** PostgreSQL for all service state. Kafka retention = recent history and replay. Object storage (via the Event Archiver) = permanent raw event record for future analytics/reprocessing. No document databases required; a columnar engine (ClickHouse/DuckDB over the Parquet archive) is the designated path when analytics matures.

### 5.2 Redis Usage

| Use Case | Key Pattern | TTL | Service |
|----------|-------------|-----|---------|
| Rate limiting (token bucket) | `ratelimit:{client_ip}` | Sliding window | Gateway |
| Nonce replay defense | `nonce:{device_id}:{nonce}` | 5 minutes | Gateway |
| Product catalog cache | `catalog:{branch_id}:hash` | 1 hour | Commerce |
| Staff permission cache | `staff:perms:{staff_id}` | Session lifetime | Commerce, Finance |

> **Removed in v2.1:** the `bfd:current:{branch_id}` Redis cache. The BFD state is read directly from the event-fed projection row in the consuming service's own database (sub-ms at checkout read rates), with a 5-minute staleness tolerance — enforcement now rides on the money-session invariant chain, not on cache freshness. See [BFD Validation Rule](business_flows/01_branch_business_day.md).

### 5.3 Cache Refresh Strategy

Caches are **event-invalidated with TTL fallback**:

1. When a source event arrives (e.g., `finance.bfd.opened`), the consuming service invalidates its cache
2. TTL is the safety net — if the event is missed, the cache expires naturally
3. For POS devices: a **WebSocket notification channel** signals that data has changed (e.g., BFD state, product price, staff deactivation). The POS then fetches the updated data via standard HTTP through the Gateway — the WebSocket carries no data payloads, only notification signals. See [POS Real-Time Updates](../clients/pos/08_realtime_updates.md) for the full notification-only pattern.

---

## 6. Resilience Patterns

### 6.1 Circuit Breakers (Resilience4j)

Applied at the service level (not in the Gateway):

| Circuit | Target | Threshold |
|---------|--------|-----------|
| Checkout → Payment PSP | External PSP API | 5 failures in 60s → open 30s |
| Commerce → Finance BFD refresh (**fallback path only** — used when the local BFD projection is stale > 5 min or cold; never on the normal checkout path) | Finance service | 3 failures in 30s → open 15s |
| Sync Processor → Commerce | Commerce service | 5 failures in 60s → open 30s |

### 6.2 Retry Policies

| Operation | Max Retries | Backoff | Idempotent? |
|-----------|-------------|---------|-------------|
| Outbox publishing | Unlimited (background) | 1s, 5s, 30s, 60s | Yes (event_id dedup) |
| Kafka consumer processing | 3 | Exponential (1s base) | Yes (inbox dedup) |
| PSP payment call | 2 | 2s fixed | Yes (idempotency key) |
| Sync operation processing | 3 | Exponential (1s base) | Yes (client_operation_id) |

### 6.3 Dead Letter Handling

Failed messages after max retries go to a Dead Letter Topic/Queue:

- **Kafka**: `{original-topic}.dlq` topic
- DLQ messages trigger an alert in the monitoring system
- Manual replay is supported via an admin endpoint

### 6.4 Graceful Degradation

| Scenario | Behavior |
|----------|----------|
| Finance service down | **Checkout continues** on the fresh local BFD projection + open money session (normal path needs no Finance call). Only if the projection is also stale (> 5 min) does the fallback refresh fail → fail-closed (optional branch policy: flagged cash-only sales). BFD open/close and cash operations are unavailable until Finance recovers. |
| PSP unreachable | Payment step fails → sale reverts to OPEN → cashier retries or switches to cash |
| Kafka unavailable | Outbox accumulates → services continue operating → events publish when Kafka recovers |
| Redis unavailable | Rate limiting disabled (fail-open for availability), nonce check fails-closed (security) |

---

## 7. Shared EDA Spring Boot Starter

See [Shared EDA Library](guidelines/shared_eda_library.md) for full specification.

The `hawk-eda-spring-boot-starter` provides:

- Outbox table auto-configuration and polling publisher
- Inbox deduplication filter
- Correlation/causation ID propagation via MDC
- Event envelope serialization/deserialization
- Version-aware projection updater (buffer-and-reorder)
- Standard health indicators for projection staleness

### hawk-eda-go (v2.1 — Go counterpart)

Go services (Customer, Notifications, Event Archiver, later Sync transport) share a small internal module `hawk-eda-go` implementing the **same conventions**: envelope encode/decode, transactional outbox (pgx: business write + outbox row in one transaction, background publisher), inbox dedup, correlation-aware structured logging (OTel). The envelope and table schemas are identical to the Java starter — the contracts matrix is the single source of truth for both stacks.

---

## 8. Deployment Architecture

### 8.1 Local Development

Docker Compose with:
- 5 Spring Boot services (Identity, Commerce, Finance, Fulfillment, Gateway) + 3 Go services (Customer, Notifications, Event Archiver)
- PostgreSQL (7 service databases + Keycloak DB)
- Apache Kafka (KRaft mode — no Zookeeper)
- Schema Registry
- Redis
- Keycloak
- MinIO (S3-compatible object storage for the event archive)
- Mailpit (local SMTP sink for Notifications)

> **Note:** the current `infra/local/docker-compose.yml` still reflects the v1 topology (16 per-service DBs, no Kafka) and must be rebuilt to this list.

### 8.2 Production (Kubernetes)

- Each deployment unit is a Kubernetes Deployment with HPA
- Spring Cloud Gateway as the edge Deployment
- Kafka and PostgreSQL as managed services (or StatefulSets)
- Redis as managed service (or StatefulSet)
- Keycloak as a dedicated Deployment
- Ingress controller for TLS termination

### 8.3 Build and CI/CD

- Multi-module Gradle/Maven project
- Each deployment unit is a module
- Shared libraries (`hawk-eda-starter`, `hawk-common`) are internal modules
- Docker images built per deployment unit
- Schema compatibility checks in CI (Kafka Schema Registry)
- Contract tests between services (Pact or Spring Cloud Contract)

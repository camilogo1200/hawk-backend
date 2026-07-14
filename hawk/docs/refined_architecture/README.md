# Hawk POS Platform — Refined Architecture

> **Version:** 2.1 (Refined)
> **Date:** 2026-07-01
> **Status:** Architecture approved, pre-implementation
>
> **v2.1 changes:** dedicated Customer service (Go, PII-isolated, lean by design); Notifications extracted to its own Go service; Event Archiver added (raw event record for future analytics); Kafka-only launch (RabbitMQ deferred); BFD close gated on money sessions with transactional enforcement + `CLOSING` "last call" state; BFD validation is projection-authoritative; payments can attach to fulfillment orders (deposit/installments/balance); inventory-light movement journal; Analytics deferred at launch; checkout saga packaged as an internal library module.

---

## Platform Overview

Hawk is a backend platform for a Point-of-Sale (POS) system serving manufacturing and retail operations. The platform supports three client applications:

| Client | Type | Purpose |
|--------|------|---------|
| **POS Android App** | Mobile (offline-first) | Day-to-day cashier operations: sales, payments, money management |
| **Management Web App** | Web (SPA) | Branch management, staff admin, reports, configuration |
| **Back-Office Web App** | Web (SPA) | Finance oversight, analytics, cross-branch operations |

---

## Architectural Principles

### 1. Event-Driven Architecture (EDA)

The platform uses an event-driven architecture with clear synchronous and asynchronous boundaries:

- **Synchronous paths**: All POS-facing write operations that require immediate user feedback (checkout, BFD open/close, cash movements, refunds, voids)
- **Asynchronous paths**: Downstream projections, ledger posting, analytics, notifications, and cross-service data propagation

### 2. Domain-Driven Design (DDD)

Services are organized by bounded contexts. Each deployment unit may contain multiple bounded contexts as internal modules, split only when independent deployment velocity or scaling needs justify separation.

### 3. Hexagonal Architecture (Ports and Adapters)

Every service follows hexagonal architecture internally:

- **Domain Layer**: Pure business logic, zero framework imports
- **Application Layer**: Use cases and orchestration (calls domain objects, depends on outbound ports)
- **Adapter Layer**: Inbound adapters (REST controllers, event consumers) and outbound adapters (JPA repositories, Kafka producers, HTTP clients)

### 4. Offline-First POS

The Android POS client operates offline with full capability for core cashier operations. A sync protocol reconciles offline operations when connectivity resumes.

### 5. Sync Command, Async Downstream

Every POS-facing write operation follows the pattern:

```
POS → sync command → server confirms → POS updates UI
                   → server publishes async event → downstream consumers process
```

---

## Deployment Units (v2.1)

| # | Deployment Unit | Stack | Contains | Primary Responsibility |
|---|-----------------|-------|----------|----------------------|
| 1 | **Identity & Platform** | Java/Spring | Organization, Staff, Device Registry | Tenant management, workforce identity, device lifecycle |
| 2 | **Commerce** | Java/Spring | Sales, Payments, Product Catalog, Checkout Orchestrator (library module), Inventory-light, POS BFF | Sales lifecycle, payment processing, product data, stock movement journal |
| 3 | **Finance** | Java/Spring | Money Management, Ledger, Finance Governance | Cash position tracking, double-entry accounting, BFD lifecycle (with session-gated close), approvals |
| 4 | **Fulfillment** | Java/Spring | Orders, Manufacturing, Delivery | Order lifecycle + timeline + per-order payment balance, production tracking, delivery coordination |
| 5 | **Customer** | **Go** | Customer Profile, Consent | Customer registration, identity keys, sale linkage, PII isolation (lean by design — not a CRM) |
| 6 | **Notifications** | **Go** | Dispatch, Templates, Providers | Alert/receipt delivery via Kafka triggers (extracted from Identity) |
| 7 | **Event Archiver** | **Go** | Archive sink | Verbatim raw event record to object storage — the data contract with future Analytics |
| — | **Sync Service** | Go/Java | Sync transport & protocol | Own project, built at the offline phase; replays offline operations as commands against owning services (no domain rules of its own) |
| — | **Analytics** | — | (deferred) | Built post-launch on Kafka retention + the event archive |

### Consolidation Principle (why few units, not 17)

Each deployment unit:

- Contains bounded contexts that share a deployment lifecycle
- Maintains internal module boundaries via packages (not network calls)
- Can be split into separate deployables later when metrics justify it
- Go units are deliberately small, single-purpose infrastructure services (no domain sagas/transactions), sharing the `hawk-eda-go` module for envelope/outbox/inbox conventions

---

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Language (domain services)** | Java 21 | Sealed interfaces, records, pattern matching, virtual threads |
| **Language (platform services)** | Go | Customer, Notifications, Event Archiver (later: sync transport) — high-I/O, low-domain services |
| **Framework** | Spring Boot 4 / Spring Framework 7 | Application framework (Java units) |
| **Security** | Spring Security + Keycloak | OAuth2/OIDC, JWT, workforce identity (Go units validate JWT via standard OIDC middleware) |
| **API Gateway** | Spring Cloud Gateway | Edge routing, rate limiting, JWT validation |
| **Event Backbone** | Apache Kafka (Kafka-only at launch) | All domains — audit replay, partition ordering. RabbitMQ deferred; see cross_cutting_components.md §1.2 |
| **Primary Database** | PostgreSQL (per-service) | OLTP, JSONB for snapshots; RLS for tenancy in Go services |
| **Event Archive** | Object storage (MinIO/S3) | Verbatim raw event record (JSONL/Parquet, date/topic partitioned) |
| **Cache** | Redis | Rate limiting, nonce store, projection cache |
| **Identity Provider** | Keycloak | Tenant realms, OAuth2/OIDC, JWT issuance |
| **Observability** | Micrometer + OpenTelemetry | Metrics, distributed tracing, structured logging |
| **Containerization** | Docker + Docker Compose | Local development |
| **Orchestration** | Kubernetes | Production deployment |

---

## Key Architectural Patterns

| Pattern | Where Applied | Purpose |
|---------|--------------|---------|
| **Transactional Outbox** | All services publishing events | Prevents DB-committed-but-event-lost split-brain |
| **Inbox / Idempotency** | All event consumers | At-least-once delivery with dedup |
| **Saga Orchestration** | Checkout flow (Commerce) | Coordinates sync payment + sale confirmation |
| **CQRS** | Finance (Ledger), Analytics | Separate read/write models for reporting |
| **Event Sourcing** | Ledger (append-only) | Immutable financial audit trail |
| **BFF (Backend-for-Frontend)** | POS-specific endpoints in Commerce | Checkout orchestration, sync protocol, WebSocket push |
| **Local Device Auth** | POS offline mode | PIN-based authentication against cached credentials |
| **Provisional BFD** | POS offline mode | Local business day management when server unreachable |
| **Daily Snapshots** | Finance (BFD close) | Pre-computed daily financial summaries |

---

## Event Infrastructure

### Kafka Topics (Audit-Critical, Ordered)

| Topic | Partition Key | Consumers |
|-------|--------------|-----------|
| `commerce.sales.*` | `sale_id` | Finance, Fulfillment, Analytics |
| `commerce.payments.*` | `sale_id` | Finance, Analytics |
| `finance.bfd.*` | `branch_id` | Commerce, Analytics |
| `finance.money.*` | `branch_id` | Analytics |
| `finance.ledger.*` | `branch_id` | Analytics |
| `sync.operations.{branch_id}` | `branch_id` | Sync Processor |
| `sync.reconciliation.results` | `device_id` | Sync Gateway (push to device) |

### RabbitMQ — deferred at launch (v2.1)

The former `notifications.fanout` and `cache.invalidation` exchanges are replaced by direct Kafka consumption (Notifications service) and event-driven invalidation + Redis pub/sub respectively. See [cross_cutting_components.md §1.2](cross_cutting_components.md).

---

## Security Model

### Dual-Principal Authentication

| Principal | Token | Purpose |
|-----------|-------|---------|
| **User** | Keycloak JWT (access + refresh) | Workforce identity, RBAC |
| **Device** | Device Session Token (DST) | Device identity, PoP signatures |

### Offline Authentication

When the server is unreachable, the POS authenticates staff locally:

- PIN verified against cached `bcrypt` hash
- Credential age policy enforced (configurable, max 48h recommended)
- All offline operations tagged with `authenticated_via: LOCAL_PIN`
- Full re-authentication required when connectivity resumes

### PCI DSS — Out of Scope

Card payment data is **never** handled by Hawk services. All card processing is delegated to a PCI-compliant PSP (e.g., Stripe, Adyen) via tokenization. The Payments module only stores: `psp_provider`, `psp_transaction_id`, `psp_token`.

---

## Cross-References

| Document | Description |
|----------|-------------|
| [Service Catalog](service_catalog_summary.md) | Detailed deployment unit descriptions and boundaries |
| [Cross-Cutting Components](cross_cutting_components.md) | Shared infrastructure: messaging, security, observability, data |
| [Gateway Architecture](gateway/gateway_architecture.md) | Spring Cloud Gateway design, filters, routing |
| [Checkout Saga](business_flows/02_checkout_saga.md) | Orchestrated checkout flow with sealed interface state machine |
| [Offline Sync Protocol](business_flows/03_offline_sync_protocol.md) | Full offline protocol: auth, sync, conflict resolution |
| [POS Bootstrap](business_flows/04_pos_bootstrap.md) | Parallel client-initiated session bootstrap |
| [Daily Snapshots](business_flows/08_daily_snapshots.md) | BranchFinancialDay closing snapshots |
| [Startup Roadmap](startup_dependency_roadmap.md) | Build phases and dependency order |
| [Event Contracts](guidelines/event_contracts_matrix.md) | Authoritative producer-consumer event matrix |
| [Shared EDA Library](guidelines/shared_eda_library.md) | hawk-eda-spring-boot-starter specification |

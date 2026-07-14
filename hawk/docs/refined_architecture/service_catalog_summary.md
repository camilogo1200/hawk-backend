# Service Catalog — Deployment Units

> **Version:** 2.1 (Refined — Customer service added, Notifications extracted, Event Archiver added, Kafka-only launch)
> **Date:** 2026-07-01

---

## Overview

The platform is organized into **7 deployment units at launch** (plus the Sync Service as a separate project when the offline phase begins). Java/Spring units contain multiple bounded contexts as internal modules communicating in-process; Go units are small single-purpose services. Cross-unit communication is via Kafka events, or synchronous HTTP only for the defined sync paths.

| # | Unit | Stack | Notes |
|---|------|-------|-------|
| 1 | Identity & Platform | Java 21 / Spring | Notifications **removed** (extracted to #6) |
| 2 | Commerce | Java 21 / Spring | + Inventory-light module; payments carry optional `order_id`; sales carry optional `customer_id` |
| 3 | Finance | Java 21 / Spring | + BFD begin-close ("last call"), session force-close, BFD exception queue |
| 4 | Fulfillment | Java 21 / Spring | + payment-balance projection, promised_date, append-only status history |
| 5 | Customer | **Go** | **New** — dedicated, PII-isolated, deliberately lean (registration + sale linkage + consent; NOT a full CRM). See [6_customer_service.md](services/6_customer_service.md) |
| 6 | Notifications | **Go** | **Extracted** from Identity — own project, consumes triggers from Kafka. See [7_notifications_service.md](services/7_notifications_service.md) |
| 7 | Event Archiver | **Go** | **New** — writes every event verbatim to object storage ("record now, process later"). See [8_event_archiver.md](services/8_event_archiver.md) |
| — | Sync Service | Go or Java | Own project, built at the offline phase; **command-replayer shape** — owns transport/protocol, replays offline operations against the owning services' normal APIs, owns no domain rules |
| — | Analytics | — | **Deferred at launch.** Kafka retention + the Event Archiver are the data contract with the future analytics build |

---

## 1. Identity & Platform Service

**Artifact:** `hawk-identity-platform`
**Database:** `hawk_identity_db` (PostgreSQL)

### Bounded Contexts (Internal Modules)

| Module | Responsibility |
|--------|---------------|
| **Organization** | Tenant/branch lifecycle, branch configuration, **operating schedule (advisory — reminders/alerts/analytics, never gates operations)**, business settings |
| **Staff** | Workforce identity management, roles, permissions, PIN management |
| **Device Registry** | POS device enrollment, Device Session Token (DST) lifecycle, PoP key management |

> **v2.1:** Notifications was extracted to its own Go service ([7_notifications_service.md](services/7_notifications_service.md)). It lived here only as a consolidation convenience (recipient resolution uses staff contact data); it is delivery infrastructure, not identity.

### Owns

- Tenant and branch master data
- Staff credentials and role assignments
- Device enrollment and trust chain

### Key APIs

| Endpoint | Method | Sync/Async | Purpose |
|----------|--------|-----------|---------|
| `/api/v1/organizations` | CRUD | Sync | Tenant management |
| `/api/v1/organizations/{orgId}/branches` | CRUD | Sync | Branch management |
| `/api/v1/staff` | CRUD | Sync | Staff lifecycle |
| `/api/v1/staff/{id}/permissions` | GET | Sync | Effective permissions for POS bootstrap |
| `/api/v1/devices` | CRUD | Sync | Device enrollment |
| `/api/v1/devices/{id}/session-token` | POST | Sync | DST issuance |

### Events Published (Kafka)

| Event | Partition Key | Consumers |
|-------|--------------|-----------|
| `identity.staff.created` | `staff_id` | Commerce, Finance (local projections) |
| `identity.staff.updated` | `staff_id` | Commerce, Finance |
| `identity.staff.deactivated` | `staff_id` | Commerce, Finance, Sync Gateway |
| `identity.branch.configured` | `branch_id` | Commerce, Finance |
| `identity.device.enrolled` | `device_id` | Gateway |
| `identity.device.revoked` | `device_id` | Gateway |

> **v2.1:** the RabbitMQ `notifications.send` channel is removed — the platform launches **Kafka-only**. The Notifications service consumes trigger events directly from Kafka (see [cross_cutting_components.md §1.2](../cross_cutting_components.md)).

---

## 2. Commerce Service

**Artifact:** `hawk-commerce`
**Database:** `hawk_commerce_db` (PostgreSQL)

### Bounded Contexts (Internal Modules)

| Module | Responsibility |
|--------|---------------|
| **Sales** | Sale aggregate lifecycle (draft → finalized → completed/voided), line items, pricing, **optional customer attachment (`customer_id`, phone-lookup at register)** |
| **Payments** | Payment processing orchestration, PSP integration (tokenized), refund processing, **optional `order_id` linkage for payments against fulfillment orders (deposit / installments / balance)** |
| **Product Catalog** | Product definitions, categories, pricing rules, tax configuration |
| **Checkout** | Checkout saga orchestrator (application-layer use case, packaged as the `hawk-checkout-saga` library module), compensation logic |
| **Inventory (light)** | **v2.1** — append-only `stock_movement` journal only (`PRODUCED`, `DELIVERED`, `ADJUSTED`, `WASTE`), each referencing `order_id`/`sale_id` where applicable. **No enforced stock levels, no reservations at launch** — levels are a derivable view; full inventory is post-release |
| **POS BFF** | POS-specific endpoints: sync protocol, WebSocket push, checkout entry point |

### Owns

- Sale lifecycle and state machine
- Payment intent and token management (never raw card data)
- Product master data and pricing
- Checkout orchestration (saga)
- Offline sync push/pull/status endpoints

### Key APIs

| Endpoint | Method | Sync/Async | Purpose |
|----------|--------|-----------|---------|
| `/api/v1/sales` | POST | Sync | Create draft sale |
| `/api/v1/sales/{id}` | GET/PUT | Sync | Read/update sale |
| `/api/v1/sales/{id}/checkout` | POST | **Sync (Saga)** | Initiate checkout orchestration |
| `/api/v1/sales/{id}/void` | POST | **Sync** | Void a sale (with approval) |
| `/api/v1/products` | GET | Sync | Product catalog (cacheable) |
| `/api/v1/products/catalog-snapshot` | GET | Sync | Full catalog for POS bootstrap |
| `/api/v1/payments/{id}/refund` | POST | **Sync** | Initiate refund |
| `/api/v1/sync/push` | POST | **Async (202)** | Accept offline operation batch |
| `/api/v1/sync/pull` | GET | Sync | Delta updates since last sequence |
| `/api/v1/sync/status` | GET | Sync | Check sync batch results |
| `/ws/pos` | WebSocket | Persistent | Real-time notification channel to POS devices (notification-only, no data payload — POS fetches data via HTTP on notification) |

### Events Published (Kafka)

| Event | Partition Key | Consumers |
|-------|--------------|-----------|
| `commerce.sale.created` | `sale_id` | Analytics |
| `commerce.sale.completed` | `sale_id` | Finance, Fulfillment, Analytics |
| `commerce.sale.voided` | `sale_id` | Finance, Analytics |
| `commerce.payment.succeeded` | `sale_id` | Finance |
| `commerce.payment.failed` | `sale_id` | Analytics |
| `commerce.refund.executed` | `sale_id` | Finance |
| `commerce.catalog.updated` | `product_id` | Sync Gateway (push to devices) |
| `commerce.stock.movement_recorded` | `product_id` | Event Archiver (future: Analytics, reorder insights) |

> **v2.1 payload changes:** `commerce.sale.*` events carry `customer_id: UUID | null` and `customer_attached_via`; `commerce.payment.*` and `commerce.refund.*` events carry `order_id: UUID | null` so Fulfillment can maintain the per-order payment balance.

### Events Consumed (Kafka)

| Event | Source | Purpose |
|-------|--------|---------|
| `identity.staff.updated` | Identity | Local staff projection (permissions) |
| `identity.staff.deactivated` | Identity | Block deactivated staff operations |
| `identity.branch.configured` | Identity | Branch settings projection |
| `finance.bfd.opened` | Finance | BFD state projection (gate operations) |
| `finance.bfd.closed` | Finance | BFD state projection |
| `sync.reconciliation.results` | Sync Processor | Push results to POS via WebSocket |

### Checkout Saga (Orchestrated)

The checkout is an orchestrated saga using Java 21 sealed interfaces:

```
Initiated → Validated → PaymentProcessing → Completed
                                          → Failed (with compensation)
```

See [Checkout Saga Flow](../business_flows/02_checkout_saga.md) for full specification.

---

## 3. Finance Service

**Artifact:** `hawk-finance`
**Database:** `hawk_finance_db` (PostgreSQL)

### Bounded Contexts (Internal Modules)

| Module | Responsibility |
|--------|---------------|
| **Finance Governance** | BranchFinancialDay lifecycle, approval workflows, financial policies |
| **Money Management** | Cash position tracking, funding accounts, money movements (cash-in/out) |
| **Ledger** | Double-entry journal, append-only audit trail, account balances |

### Owns

- BranchFinancialDay (BFD) lifecycle and state
- Cash position per branch/account
- All financial journal entries (append-only)
- Approval workflow state machines
- Daily financial snapshots

### Key APIs

| Endpoint | Method | Sync/Async | Purpose |
|----------|--------|-----------|---------|
| `/api/v1/bfd/open` | POST | **Sync** | Open BranchFinancialDay |
| `/api/v1/bfd/{id}/begin-close` | POST | **Sync** | **v2.1** — "Last call": OPEN → CLOSING, blocks new money sessions, returns open sessions list |
| `/api/v1/bfd/close` | POST | **Sync** | Close BFD (triggers snapshot). **409 with open-sessions list if any cashier session is still open** (transactional gate) |
| `/api/v1/money/sessions/{id}/force-close` | POST | **Sync** | **v2.1** — manager force-close (audited, UNCOUNTED variance flag) |
| `/api/v1/bfd/current` | GET | Sync | Current BFD state for POS bootstrap |
| `/api/v1/money/position` | GET | Sync | Current cash position |
| `/api/v1/money/cash-in` | POST | **Sync** | Record cash deposit |
| `/api/v1/money/cash-out` | POST | **Sync** | Record cash withdrawal |
| `/api/v1/money/sessions` | POST/GET | Sync | Cashier money session management |
| `/api/v1/approvals/{id}` | PUT | **Sync** | Process approval decision |
| `/api/v1/snapshots` | GET | Sync | Historical daily snapshots |
| `/api/v1/snapshots/{date}` | GET | Sync | Specific day snapshot |
| `/api/v1/ledger/entries` | GET | Sync | Query ledger entries |

### Events Published (Kafka)

| Event | Partition Key | Consumers |
|-------|--------------|-----------|
| `finance.bfd.opened` | `branch_id` | Commerce, Analytics |
| `finance.bfd.closing` | `branch_id` | **v2.1** — Commerce (projection → block new sessions/ops, allow checkout in open sessions), Notifications |
| `finance.bfd.closed` | `branch_id` | Commerce, Analytics |
| `finance.money.session_force_closed` | `branch_id` | **v2.1** — Commerce (session projection), Notifications (alert owner/manager) |
| `finance.money.position_updated` | `branch_id` | Analytics |
| `finance.money.cash_in_recorded` | `branch_id` | Analytics |
| `finance.money.cash_out_recorded` | `branch_id` | Analytics |
| `finance.ledger.entry_posted` | `branch_id` | Analytics |
| `finance.approval.requested` | `branch_id` | Notifications service (Kafka) |
| `finance.approval.decided` | `branch_id` | Commerce, Analytics |
| `finance.snapshot.created` | `branch_id` | Analytics, Sync Gateway |

### Events Consumed (Kafka)

| Event | Source | Purpose |
|-------|--------|---------|
| `commerce.sale.completed` | Commerce | Post revenue journal entry, update money position |
| `commerce.sale.voided` | Commerce | Reverse journal entry, update money position |
| `commerce.payment.succeeded` | Commerce | Record payment in money position |
| `commerce.refund.executed` | Commerce | Post refund journal entry, adjust money position |
| `identity.branch.configured` | Identity | Branch settings projection |

### Approval Workflow State Machine

```
PENDING → APPROVED → EXECUTED
       → REJECTED
       → EXPIRED (timeout)
       → ESCALATED (auto-escalate after threshold)
```

### Daily Snapshots

At BFD close, Finance creates an immutable `BranchDailySnapshot` containing:

- Opening state (all account/wallet balances, opened by, opening cash)
- All transactions ordered chronologically (type, amount, performed by, approved by, session)
- Closing state (all account/wallet balances, expected vs actual cash, discrepancy)
- Consolidated money summary (totals by category)
- Personnel sessions (each cashier's session with transaction references)

See [Daily Snapshots](../business_flows/08_daily_snapshots.md) for full specification.

---

## 4. Fulfillment Service

**Artifact:** `hawk-fulfillment`
**Database:** `hawk_fulfillment_db` (PostgreSQL)

### Bounded Contexts (Internal Modules)

| Module | Responsibility |
|--------|---------------|
| **Orders** | Order lifecycle from sale completion to fulfillment; **v2.1:** `promised_date` (customer commitment set at sale), append-only `order_status_history` (status, entered_at, performed_by — never overwritten), **payment-balance projection** (`total_amount`, `amount_paid`, `balance`, fed by `commerce.payment.succeeded {order_id}`) |
| **Manufacturing** | Production tracking for custom/manufactured items |
| **Delivery** | Delivery scheduling, handover tracking, proof of delivery; **v2.1:** configurable branch policy `require_settled_balance_before_handover` (deliver on full payment vs. allow partial) |

### Owns

- Order state machine (created → in_progress → ready → delivered)
- Order timeline facts (status history + promised vs actual — lead-time metrics are **derived later**, not stored)
- Per-order payment balance (projection; Finance remains the money truth — order deposits post as liability, recognized as revenue on `fulfillment.delivery.completed`)
- Manufacturing queue and status
- Delivery scheduling and tracking

### Key APIs

| Endpoint | Method | Sync/Async | Purpose |
|----------|--------|-----------|---------|
| `/api/v1/orders` | GET | Sync | List orders with filters |
| `/api/v1/orders/{id}` | GET/PUT | Sync | Order details and status updates |
| `/api/v1/manufacturing/queue` | GET | Sync | Production queue |
| `/api/v1/manufacturing/{id}/status` | PUT | Sync | Update production status |
| `/api/v1/deliveries` | GET/POST | Sync | Delivery management |
| `/api/v1/deliveries/{id}/handover` | POST | Sync | Record delivery handover |

### Events Published (Kafka)

| Event | Partition Key | Consumers |
|-------|--------------|-----------|
| `fulfillment.order.created` | `order_id` | Analytics |
| `fulfillment.order.status_changed` | `order_id` | Commerce (status projection), Notifications |
| `fulfillment.delivery.completed` | `order_id` | Finance (deposit → revenue), Analytics |

### Events Consumed (Kafka)

| Event | Source | Purpose |
|-------|--------|---------|
| `commerce.sale.completed` | Commerce | Create order from sale (if fulfillment required) |
| `commerce.payment.succeeded` | Commerce | **v2.1** — update per-order payment balance when `order_id` is present |
| `commerce.refund.executed` | Commerce | **v2.1** — adjust per-order payment balance when `order_id` is present |
| `identity.branch.configured` | Identity | Branch settings projection |

---

## 5. Analytics Service — DEFERRED AT LAUNCH (v2.1)

**Artifact:** `hawk-analytics` (future)
**Database:** `hawk_analytics_db` (PostgreSQL first; columnar engine — ClickHouse/DuckDB over the Parquet archive — when query latency proves it)

> **v2.1 decision:** no Analytics service ships at launch. The **data is captured from day one** via (a) Kafka topic retention and (b) the **Event Archiver** ([8_event_archiver.md](services/8_event_archiver.md)) writing every event verbatim to object storage. When Analytics is built (Reporting + Insights split: operational reports vs. RFM/cohorts/churn/product-affinity models feeding advice), it bootstraps by replaying the archive — nothing is lost by deferring.

### Responsibility (future)

Consumes events from all other services to build read-optimized reporting models. This is an ETL/CQRS read-side service — it has no domain logic of its own.

### Key APIs

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/reports/sales` | GET | Sales reports with filters |
| `/api/v1/reports/revenue` | GET | Revenue reports by period |
| `/api/v1/reports/cashier-performance` | GET | Per-cashier transaction summaries |
| `/api/v1/reports/product-mix` | GET | Product sales analysis |
| `/api/v1/reports/branch-comparison` | GET | Multi-branch comparative reports |

### Events Consumed (Kafka)

All `commerce.*`, `finance.*`, `fulfillment.*`, and `identity.*` events for building materialized views.

---

## Inter-Service Communication Summary

```
┌──────────────────┐     Kafka      ┌──────────────────┐
│   Identity &     │───────────────→│    Commerce      │
│   Platform       │   staff/branch │    (Sales,       │
│                  │    events      │     Payments,    │
│   (Org, Staff,   │                │     Catalog,     │
│    Device,       │                │     Checkout,    │
│    Notifications)│                │     POS BFF)     │
└──────────────────┘                └──────────────────┘
                                           │
                                    Kafka  │ sale/payment
                                    events │
                                           ▼
                                    ┌──────────────────┐
                                    │    Finance       │
                                    │    (Money Mgmt,  │
                                    │     Ledger,      │
                                    │     Governance)  │
                                    └──────────────────┘
                                           │
                                    Kafka  │ bfd events
                                    events │ back to Commerce
                                           ▼
┌──────────────────┐     Kafka      ┌──────────────────┐
│   Fulfillment    │←──────────────│    Commerce      │
│   (Orders,       │  sale.completed│                  │
│    Manufacturing, │               │                  │
│    Delivery)     │────────────────→                  │
└──────────────────┘  delivery done └──────────────────┘

         All events ──→  Analytics (read models, reports)
```

### Synchronous Cross-Unit Calls

| Caller | Target | Endpoint | When |
|--------|--------|----------|------|
| Commerce (Checkout Saga) | Finance | `/api/v1/bfd/current` | **Fallback only** — refresh the local BFD projection when stale (> 5 min) or cold. The event-fed projection is authoritative on the normal path; see [BFD Validation Rule](business_flows/01_branch_business_day.md) |
| Commerce (Sales/POS BFF) | Customer | `/api/v1/customers/lookup?phone=` | Customer attach at register (also served from the POS-synced local directory when offline) |
| Commerce (Payments) | PSP (Stripe/Adyen) | External API | Process card payment token |
| Gateway | Identity | `/api/v1/devices/{id}/verify` | PoP/DST verification (or cached) |

All other cross-unit communication is asynchronous via Kafka events.

---

## 6. Customer Service (Go) — see [services/6_customer_service.md](services/6_customer_service.md)

Dedicated, deliberately lean system of record for customers: registration (full or quick-enroll at POS), identity keys (phone/email/document) with dedup, consent/privacy (habeas data / GDPR-style), anonymization. Emits `customer.*` events with **IDs only — never PII**. Not a CRM: no campaigns, no loyalty engine at launch; its job is clean capture and sale linkage so future processing has trustworthy data.

## 7. Notifications Service (Go) — see [services/7_notifications_service.md](services/7_notifications_service.md)

Consumes trigger events from Kafka, resolves recipients via event-fed contact projections, renders templates, dispatches via provider adapters (SMTP, WhatsApp BSP, FCM push), tracks delivery with retries + DLQ.

## 8. Event Archiver (Go) — see [services/8_event_archiver.md](services/8_event_archiver.md)

Subscribes to all domain topics and writes every event verbatim (envelope + payload) to object storage, partitioned by date/topic. The permanent raw record that makes "analytics later" a safe promise.

# Microservices Build Order

> **Version:** 2.1 (derived summary)
> **Date:** 2026-07-06
> **Sources:** [startup_dependency_roadmap.md](startup_dependency_roadmap.md) (authoritative), [project_overview_rules_and_workflow.md](../ai_expertises/project_overview_rules_and_workflow.md) Part IX, [service_catalog_summary.md](service_catalog_summary.md)

This document enumerates the right path to create the Hawk platform services, in dependency order. For the full task tables per phase, consult the [Startup Dependency Roadmap](startup_dependency_roadmap.md).

---

## Guiding Principles

1. **Critical path** — the product's spine, in the roadmap's own words:

   ```
   POS → customer creation → sale → order creation & management
       → payments registered on orders → order time tracking → delivery marking
       → notifications
   ```

2. **Record now, process later** — the Event Archiver runs from Phase 0, so deferring Analytics loses no data: it bootstraps post-launch by replaying the archive.

---

## Phase 0 — Foundation (Week 1–2)

Infrastructure and shared libraries before any domain service:

| # | Task | Notes |
|---|------|-------|
| 1 | Docker Compose v2.1 topology | PostgreSQL (7 service DBs + Keycloak DB), Kafka (KRaft) + Schema Registry, Redis, Keycloak, MinIO, Mailpit |
| 2 | Multi-module project structure | Gradle with 4 Java service modules + shared libs; separate Go modules for Customer, Notifications, Archiver |
| 3 | `hawk-eda-spring-boot-starter` | Outbox, inbox, envelope, correlation propagator |
| 4 | `hawk-eda-go` | Envelope encode/decode, transactional outbox (pgx), inbox dedup, OTel logging |
| 5 | **Event Archiver (Go)** | Deliberately the **first Go service**: zero domain logic, derisks the Go toolchain, records every event from day one |
| 6 | Keycloak realm | Hawk realm, roles (ADMIN, BRANCH_MANAGER, CASHIER), test users, three PKCE clients |
| 7 | Spring Cloud Gateway | Route definitions, JWT validation, CORS + custom filters (PoP, nonce, tenant injection) |
| 8 | Tenancy standard | Postgres RLS pattern (language-agnostic), CI test proving cross-tenant isolation |
| 9 | CI pipelines | Java + Go build/test, schema compatibility check |

---

## Phase 1 — Identity & Platform (Java, Week 3–4)

Everything else depends on this unit (`hawk-identity-platform`):

- **Organization** module: tenants, branches, operating schedule (advisory), branch policies
- **Staff** module: CRUD, role assignment, PIN management
- **Device Registry** module: enrollment, DST issuance, PoP key management
- `identity.staff.*`, `identity.branch.*`, `identity.device.*` events
- Staff authentication flow: Keycloak login → JWT → cached credentials for offline

**Exit criteria:** create org, add branches with schedule, register staff, enroll a device, authenticate.

---

## Phase 2 — Customer (Go, lite) (Week 4–5, overlaps Phase 1 tail)

Built early so customers exist **before the first sale is ever recorded**:

- Profile CRUD, identity keys + dedup, consent flags, RLS tenancy
- The two POS-facing fast paths: phone lookup + 10-second quick-enroll
- `customer.*` events — IDs only, **never PII**; outbox via `hawk-eda-go`
- Directory snapshot API (POS bootstrap / offline attach)

**Exit criteria:** register, lookup by phone, quick-enroll, merge duplicates; events archived.

---

## Phase 3 — Commerce Core (Week 5–8) ⇄ Phase 4 — Finance Core (Week 6–9, parallel)

These two are built **in parallel and integrate around week 7**: Commerce validates operations against the event-fed BFD projection that Finance feeds (projection-authoritative validation per [01_branch_business_day.md](business_flows/01_branch_business_day.md)).

### Phase 3 — Commerce Core (`hawk-commerce`)

- Product Catalog module: CRUD for products, categories, pricing
- Sales module: sale aggregate (draft → finalized → completed/voided), **nullable `customer_id` + `customer_attached_via` from day one**
- Payments module (cash first): cash recording, change calculation, **nullable `order_id` from day one**
- Checkout Orchestrator: `hawk-checkout-saga` library module (pure Java state machine), cash saga
- Inventory-light: append-only `stock_movement` journal (PRODUCED / DELIVERED / ADJUSTED / WASTE)
- BFD + session projections (consume `finance.bfd.*`, `finance.money.session_*`) and staff projection (consume `identity.staff.*`)
- Events: `commerce.sale.completed` (with customer_id), `commerce.payment.succeeded` (with order_id), `commerce.stock.movement_recorded`

**Exit criteria:** create sale → attach customer by phone → cash checkout → events flow with customer linkage.

### Phase 4 — Finance Core minimal (`hawk-finance`)

- Finance Governance: BFD open / **begin-close ("last call")** / close with **transactional session gate + 409 open-sessions response**
- Money Management: cash position, cash-in/out, money sessions, manager force-close (audited, UNCOUNTED variance)
- BFD exception queue: late/replayed sale events against closed BFDs → flagged for managerial resolution
- Ledger — minimal: append-only journal, **deposit-as-liability for order payments**
- Approval workflow: PENDING → APPROVED/REJECTED/EXPIRED state machine
- Daily snapshots at BFD close

**Exit criteria:** full day: open BFD → sessions → sales → begin-close blocks new sessions → close rejected while a session is open → force-close path → close → snapshot.

---

## Phase 5 — Fulfillment (Week 9–12) — PROMOTED

The order-centric heart of the product (`hawk-fulfillment`):

- Orders module: create order from sale, state machine, **`promised_date`**, append-only `order_status_history`
- Payments-on-orders: consume `commerce.payment.succeeded {order_id}` → per-order balance (`total`, `amount_paid`, `balance`); deposit → installments → settle
- Manufacturing module: production queue, status updates, produced/defective counts → stock movements
- Delivery module: scheduling, handover marking, `require_settled_balance_before_handover` policy gate
- Order timeline: status history + promised-vs-actual recorded (lead-time metrics derived later)

**Exit criteria:** sale with deposit → order created → production tracked → additional payment registered on the order → balance settles → delivery marked → deposit recognized as revenue (Finance).

---

## Phase 6 — Notifications (Go) (Week 11–13, overlaps Phase 5 tail)

Built late on purpose — it consumes triggers from everything above:

- Kafka trigger consumers, template store, retry/DLQ, delivery log
- Channels: email (Mailpit locally), push/FCM; WhatsApp BSP integration stub
- Contact projections: staff contacts (identity events) + customer channels (consent-aware)
- Wired triggers: approvals, force-close alerts, order status changes, delivery confirmation, digital receipts, discrepancy alerts

**Exit criteria:** order status change notifies the customer (if consented); approval request pushes to the manager; receipt dispatched on sale with attached customer.

---

## Phase 7 — POS Integration (Week 13–15)

POS Android operates online with all core flows:

- POS Bootstrap: parallel fetch (BFD, catalog, permissions, position, pending sales, customer directory)
- Customer attach UX: phone lookup + quick-enroll at checkout
- Card payments: PSP SDK, tokenized
- WebSocket channel: notification-only push (BFD closing/closed, price changes, force-close, sync results)
- Void/refund sagas, split payment, receipts

---

## Phase 8 — Offline Mode + Sync Service (Week 15–19)

The Sync Service is **its own project** (command-replayer shape: owns transport/protocol, replays offline operations against the owning services' normal APIs, **no domain rules of its own**):

- Local PIN auth, provisional BFD, offline sessions
- Offline customer attach/enroll (local directory + provisional customer IDs)
- Sync Service project: push/pull/status, ordering, `client_operation_id` dedup, replay engine, conflict policy mapping
- Exception-queue integration: replayed ops against closed BFDs/sessions land in the Finance exception queue
- Simulation harness: scripted device fleets replaying operation logs
- Thundering herd mitigation: jittered reconnect, rate limiting, partitioning

**Scope note:** ship the 4-hour-offline story first; 48h/multi-day is the stretch goal.

---

## Phase 9 — Post-launch (deferred, do not build now)

- Analytics service (Reporting module) bootstrapped by **replaying the event archive**
- Insights module: RFM segmentation, cohort retention, churn-risk, product affinity → advice cards
- Inventory: derived stock levels, thresholds, reorder signals (on top of the movement journal)
- Ledger depth, accountant exports, purchasing-lite

---

## Dependency Graph

```
Phase 0 (Foundation + Archiver)
  │
  ├──→ Phase 1 (Identity)
  │        │
  │        ├──→ Phase 2 (Customer, Go)
  │        │        │
  │        │        ├──→ Phase 3 (Commerce Core) ⇄ Phase 4 (Finance Minimal — parallel)
  │        │        │            │
  │        │        │            ├──→ Phase 5 (Fulfillment)
  │        │        │            │        │
  │        │        │            │        ├──→ Phase 6 (Notifications, Go)
  │        │        │            │        │
  │        │        │            │        └──→ Phase 7 (POS Integration)
  │        │        │            │                   │
  │        │        │            │                   └──→ Phase 8 (Offline + Sync project)
  │        │        │            │
  │        │        │            └──(post-launch)──→ Phase 9 (Analytics/Insights/ERP-lite)
```

---

## Service Creation Order at a Glance

| Order | Service / Deliverable | Stack | Phase |
|-------|----------------------|-------|-------|
| 1 | Shared infra: Compose, Gateway, Keycloak, `hawk-eda-*` libs, RLS standard, CI | — | 0 |
| 2 | **Event Archiver** | Go | 0 |
| 3 | **Identity & Platform** (`hawk-identity-platform`) | Java 21 / Spring | 1 |
| 4 | **Customer** (lite) | Go | 2 |
| 5 | **Commerce** (`hawk-commerce`) | Java 21 / Spring | 3 (⇄ 4) |
| 6 | **Finance** (`hawk-finance`) | Java 21 / Spring | 4 (⇄ 3) |
| 7 | **Fulfillment** (`hawk-fulfillment`) | Java 21 / Spring | 5 |
| 8 | **Notifications** | Go | 6 |
| 9 | POS integration (client work, no new service) | — | 7 |
| 10 | **Sync Service** (own project) | Go or Java | 8 |
| 11 | Analytics (deferred) | — | 9 (post-launch) |

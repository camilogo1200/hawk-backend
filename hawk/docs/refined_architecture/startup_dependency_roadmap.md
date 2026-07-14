# Startup Dependency Roadmap

> **Version:** 2.1 (Refined — order-centric critical path, Customer/Go services, Analytics deferred)
> **Date:** 2026-07-01

---

## Overview

This roadmap defines the build order for the Hawk platform. The priority chain to deliver is:

```
POS → customer creation → sale → order creation & management
    → payments registered on orders → order time tracking → delivery marking
    → notifications
```

Analytics ships **no service** at launch — but the data is captured from the first event via Kafka retention + the Event Archiver. ERP-depth features (full inventory, purchasing, accounting exports) are post-release.

---

## Phase 0: Foundation (Week 1-2)

**Goal:** Infrastructure and shared libraries ready — in the v2.1 shape.

| Task | Deliverable |
|------|------------|
| Commit the v1 → v2.1 docs migration | Traceable architecture history |
| Rebuild Docker Compose to v2.1 | PostgreSQL (7 service DBs + Keycloak DB), **Kafka (KRaft) + Schema Registry**, Redis, Keycloak, **MinIO**, Mailpit — remove the 16 v1 databases and RabbitMQ |
| Multi-module project structure | Gradle with 4 Java service modules + shared libs; separate Go repos/modules for Customer, Notifications, Archiver |
| `hawk-eda-spring-boot-starter` | Outbox, inbox, envelope, correlation propagator |
| `hawk-eda-go` | Envelope encode/decode, **transactional outbox (pgx)**, inbox dedup, OTel logging |
| **Event Archiver (Go)** | First Go service — consume-all → object storage. Derisks the Go toolchain on zero domain logic |
| Keycloak realm | Hawk realm, roles (ADMIN, BRANCH_MANAGER, CASHIER), test users, three PKCE clients |
| Spring Cloud Gateway | Route definitions, JWT validation, CORS + custom filters (PoP, nonce, tenant injection) |
| Tenancy standard | One page: **Postgres RLS** pattern (language-agnostic), CI test proving cross-tenant isolation |
| CI pipelines | Java + Go build/test, schema compatibility check |

---

## Phase 1: Identity & Platform (Week 3-4)

**Goal:** Organization, staff, and device management working.

| Task | Deliverable |
|------|------------|
| Organization module | CRUD for tenants and branches, **operating schedule (advisory)**, branch policies (`require_settled_balance_before_handover`, `allow_unverified_cash_sales`) |
| Staff module | CRUD, role assignment, PIN management |
| Device Registry module | Enrollment, DST issuance, PoP key management |
| Identity events | `identity.staff.*`, `identity.branch.*`, `identity.device.*` |
| Staff authentication flow | Keycloak login → JWT → cached credentials for offline |

**Exit criteria:** create org, add branches with schedule, register staff, enroll a device, authenticate.

---

## Phase 2: Customer (Go) — Lite (Week 4-5, overlaps Phase 1 tail)

**Goal:** Customers can be registered and looked up before the first sale is ever recorded.

| Task | Deliverable |
|------|------------|
| Customer service (Go) | Profile CRUD, identity keys + dedup, consent flags, RLS tenancy |
| Quick-enroll + lookup APIs | The two POS-facing fast paths (phone lookup, 10-second enroll) |
| `customer.*` events | IDs-only events per contracts matrix; outbox via `hawk-eda-go` |
| Directory snapshot API | For POS bootstrap / offline attach |

**Exit criteria:** register, lookup by phone, quick-enroll, merge duplicates; events archived.

---

## Phase 3: Commerce Core (Week 5-8)

**Goal:** Sales with optional customer attach, cash checkout, stock movements — end to end.

| Task | Deliverable |
|------|------------|
| Product Catalog module | CRUD for products, categories, pricing |
| Sales module | Sale aggregate (draft → finalized → completed/voided), **nullable `customer_id` + `customer_attached_via` from day one** |
| Payments module (cash first) | Cash recording, change calculation, **nullable `order_id` on payment records from day one** |
| Checkout Orchestrator | `hawk-checkout-saga` library module (pure Java state machine), cash saga |
| Inventory-light | Append-only `stock_movement` journal (PRODUCED / DELIVERED / ADJUSTED / WASTE) |
| BFD + session projections | Consume `finance.bfd.*` (incl. `closing`) and `finance.money.session_*`; **projection-authoritative validation** per `01_branch_business_day.md` |
| Staff projection | Consume `identity.staff.*`, permission validation |
| Commerce events | `commerce.sale.completed` (with customer_id), `commerce.payment.succeeded` (with order_id), `commerce.stock.movement_recorded` |

**Exit criteria:** create sale → attach customer by phone → cash checkout → events flow with customer linkage. (Requires Phase 4 minimal BFD to run end-to-end — build in parallel, integrate at week 7.)

---

## Phase 4: Finance Core — Minimal First (Week 6-9, parallel with Phase 3)

**Goal:** BFD lifecycle with session-gated close; money sessions; ledger minimal.

| Task | Deliverable |
|------|------------|
| Finance Governance | BFD open / **begin-close ("last call") / close with transactional session gate + 409 open-sessions response** |
| Money Management | Cash position, cash-in/out, money sessions, **manager force-close (audited, UNCOUNTED variance)** |
| BFD exception queue | Late/replayed sale events against closed BFDs → flagged for managerial resolution |
| Ledger — minimal | Append-only journal for sales/payments/cash movements; **deposit-as-liability for order payments** (full posting-rule depth and snapshots refinement can trail) |
| Approval workflow | PENDING → APPROVED/REJECTED/EXPIRED state machine |
| Daily snapshots | Snapshot at BFD close |

**Exit criteria:** full day: open BFD → sessions → sales → begin-close blocks new sessions → close rejected while a session is open (with owners list) → force-close path → close → snapshot.

---

## Phase 5: Fulfillment (Week 9-12) — PROMOTED (was Phase 6)

**Goal:** The order-centric heart of the product: order from sale, payments against orders, time tracking, delivery.

| Task | Deliverable |
|------|------------|
| Orders module | Create order from sale, state machine, **`promised_date`**, **append-only `order_status_history`** |
| Payments-on-orders | Consume `commerce.payment.succeeded {order_id}` → per-order balance (`total`, `amount_paid`, `balance`); deposit → installments → settle |
| Manufacturing module | Production queue, status updates, produced/defective counts → stock movements |
| Delivery module | Scheduling, handover marking, `require_settled_balance_before_handover` policy gate |
| Order timeline | Status history + promised-vs-actual recorded (lead-time metrics derived later — data only) |

**Exit criteria:** sale with deposit → order created → production tracked → additional payment registered on the order → balance settles → delivery marked → deposit recognized as revenue (Finance).

---

## Phase 6: Notifications (Go) (Week 11-13, overlaps Phase 5 tail)

**Goal:** The alert/receipt layer for everything built so far.

| Task | Deliverable |
|------|------------|
| Notifications service (Go) | Kafka trigger consumers, template store, retry/DLQ, delivery log |
| Channels | Email (Mailpit locally), push/FCM; WhatsApp BSP integration stub |
| Contact projections | Staff contacts (identity events) + customer channels (`customer.contact_channels_changed`, consent-aware) |
| Wired triggers | Approvals, force-close alerts, order status changes, delivery confirmation, digital receipts, discrepancy alerts |

**Exit criteria:** order status change notifies the customer (if consented); approval request pushes to the manager; receipt dispatched on sale with attached customer.

---

## Phase 7: POS Integration (Week 13-15)

**Goal:** POS Android operates online with all core flows.

| Task | Deliverable |
|------|------------|
| POS Bootstrap | Parallel fetch: BFD, catalog, permissions, position, pending sales, **customer directory** |
| Customer attach UX | Phone lookup + quick-enroll at checkout |
| Card payments | PSP SDK, tokenized |
| WebSocket channel | Notification-only push (BFD closing/closed, price changes, force-close, sync results) |
| Void/Refund sagas, split payment, receipts | Per existing flow docs |

---

## Phase 8: Offline Mode + Sync Service (Week 15-19)

**Goal:** POS operates offline and syncs on reconnect. **Sync is its own project** (command-replayer shape — owns transport/protocol, replays operations against owning services' APIs, no domain rules).

| Task | Deliverable |
|------|------------|
| Local PIN auth, provisional BFD, offline sessions | Per offline policy docs |
| Offline customer attach/enroll | Local directory + provisional customer IDs |
| Sync Service project | Push/pull/status, ordering, `client_operation_id` dedup, replay engine, conflict policy mapping |
| Exception-queue integration | Replayed ops against closed BFDs/sessions land in the Finance exception queue |
| Simulation harness | Scripted device fleets replaying operation logs — the only meaningful test for conflict resolution |
| Thundering herd mitigation | Jittered reconnect, rate limiting, partitioning |

**Honest scope note:** ship the 4-hour-offline story first; 48h/multi-day is the stretch goal.

---

## Phase 9 (Post-launch): Analytics, Insights, ERP-lite depth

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

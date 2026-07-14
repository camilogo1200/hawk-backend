# POS Android Client — Build Order

> **Version:** 2.1 (derived summary)
> **Date:** 2026-07-06
> **Sources:** [README.md](README.md) + docs `01–12` in this folder (authoritative for behavior), [startup_dependency_roadmap.md](../../refined_architecture/startup_dependency_roadmap.md) (backend phases), [project_overview_rules_and_workflow.md](../../ai_expertises/project_overview_rules_and_workflow.md) Part IX
> **Companion:** [microservices_build_order.md](../../refined_architecture/microservices_build_order.md), [management_web_build_order.md](../management/management_web_build_order.md)

The client docs do not prescribe a build order; this one is **derived** from three documented constraints:

1. **Backend availability** — a POS feature can only integrate when its backend phase has landed ([roadmap](../../refined_architecture/startup_dependency_roadmap.md)).
2. **The critical path** — `customer creation → sale → order creation → payments on orders → production progress → delivery handover`; every step has a screen in this app.
3. **In-app dependencies** — nothing sells without auth + bootstrap + an open BFD/session; online flows ship before offline (backend Phase 7 precedes Phase 8; "ship the 4-hour-offline story first").

**Non-negotiable from day one:** even though offline mode arrives late (P9–P10), the offline-first *architecture* cannot be retrofitted. From P0 the UI reads **only** from Room (`Network → Repository → Room → Flow → ViewModel → UI`), never directly from the network ([01_app_architecture.md](01_app_architecture.md)).

---

## P0 — App Foundation

Source: [01_app_architecture.md](01_app_architecture.md)

| Deliverable | Notes |
|-------------|-------|
| Layered architecture skeleton | UI (Compose, single-activity nav) / Domain (pure Kotlin use cases) / Data (repositories) |
| Room + SQLCipher database | Core tables: `cached_products`, `cached_branch_config`, `cached_bfd`, `local_sales`, `local_money_sessions`, `cached_credentials`, `sync_metadata` (remaining tables land with their features) |
| Hilt DI modules | Database, API client, sync engine stub, connectivity monitor |
| ConnectivityMonitor | Network state + Gateway health-check reachability as `StateFlow` |
| Navigation shell | `[Sell] [Orders] [Customers] [Money] [More]` with role-gated Production promotion |
| Error-handling strategy | Retry/backoff, 401→refresh, 409/422 surfacing patterns |
| Base UI state patterns | Loading / error / empty states ([09_ui_states_and_feedback.md](09_ui_states_and_feedback.md)) |

---

## P1 — Authentication (online) — needs backend Phase 1

Source: [02_authentication_flows.md](02_authentication_flows.md)

- Keycloak Authorization Code + PKCE login (`hawk-pos-android`, scope `openid pos offline_access`)
- Token lifecycle: refresh, 72h refresh-token TTL, storage in Android Keystore
- Device identity: DST handling, PoP key in Keystore
- Credential caching on login (bcrypt PIN hashes, roles, permissions → `cached_credentials`) — groundwork for offline PIN auth in P9, populated from day one

---

## P2 — Bootstrap & Session — needs backend Phase 1 (grows through Phase 5)

Source: [03_bootstrap_and_session.md](03_bootstrap_and_session.md)

- Parallel client-initiated bootstrap: BFD state, catalog snapshot, permissions, cash position, pending sales
- Progressive loading (sell as soon as catalog + BFD are in; rest streams in)
- Fallback behavior per fetch failure
- Bootstrap widens as backends land: **customer directory** (backend Phase 2), **open orders** (backend Phase 5), **sync pull** (backend Phase 8)

---

## P3 — Money & BFD — needs backend Phase 4

Source: [07_money_and_bfd.md](07_money_and_bfd.md)

The day frame that gates everything else on the register:

- Money session open/close with counts; expected-vs-actual
- Cash-in / cash-out (approval-aware)
- BFD open, **begin-close ("last call")**, close with open-sessions (409) handling
- Force-close reception (manager-initiated, arrives via signal in P8)
- Daily snapshots view (`More → Daily snapshots`)
- Last-call banner state ([09_ui_states_and_feedback.md](09_ui_states_and_feedback.md))

---

## P4 — Sales & Checkout (cash first) — needs backend Phases 3+4 integrated

Source: [04_sales_and_checkout.md](04_sales_and_checkout.md)

- Sale lifecycle: build cart → draft → checkout (`Sell` is the default home)
- Cash payment with change calculation via the checkout saga endpoint
- Receipts (print/share)
- Void / refund flows (approval-gated)

**Milestone:** first end-to-end sale — mirrors backend Phase 3 exit criteria.

---

## P5 — Customers (capture edge) — needs backend Phase 2

Source: [10_customers.md](10_customers.md)

- Phone lookup + **≤10-second quick-enroll** (with consent at enrollment)
- Attach customer to sale (`customer_id` + `customer_attached_via`)
- Mini-profile, `Customers` tab search
- `cached_customers` directory cache (bootstrap + delta sync) — the offline directory P9 relies on

---

## P6 — Orders (OMS edge) — needs backend Phase 5

Source: [11_orders.md](11_orders.md)

- Order-checkout fork in the sale flow: promised date + minimum deposit
- Order list/detail: status, promised date (overdue badge), payment balance
- Payments on orders: deposit → installments → settlement
- Delivery handover with the **balance gate** (`require_settled_balance_before_handover`) and gate UI ([09](09_ui_states_and_feedback.md))
- `orders_cache` with optimistic updates

---

## P7 — Production (role-gated) — needs backend Phase 5

Source: [12_production.md](12_production.md)

- Production queue (`QUEUED → IN_PROGRESS → COMPLETED | FAILED`)
- Start/complete jobs, defect/waste recording → stock movements
- Bottom-bar promotion of `Production` for production-role staff
- `production_jobs_cache` with queued status ops

---

## P8 — Card Payments + Real-Time Channel — backend Phase 7 (POS Integration)

Sources: [04_sales_and_checkout.md](04_sales_and_checkout.md), [08_realtime_updates.md](08_realtime_updates.md)

This phase completes the **online** POS (backend Phase 7 scope):

- Card payments via PSP SDK (tokenized — no raw card data), split payment legs
- WebSocket `/ws/pos` — **notification-only**: receive signal → fetch via HTTP
- Wired signals: BFD closing/closed, catalog/price changes, session force-close, (later) sync results
- Cache invalidation on signal + fallback polling when the socket is down

**Milestone:** POS operates online with all core flows — backend Phase 7 exit.

---

## P9 — Offline Operations — backend Phase 8

Sources: [05_offline_operations.md](05_offline_operations.md), [02_authentication_flows.md](02_authentication_flows.md)

- Online/offline mode transitions (ConnectivityMonitor-driven, UI indicators)
- Offline PIN auth against `cached_credentials` (credential age policy, `authenticated_via: LOCAL_PIN`)
- Allowed-operations policy while offline (per [offline_policy.md](../../refined_architecture/guidelines/offline_policy.md))
- Provisional IDs: BFD, money session, customer (quick-enroll), order
- `pending_operations` queue for every offline write

---

## P10 — Sync Engine — backend Phase 8 (Sync Service live)

Source: [06_sync_engine.md](06_sync_engine.md)

- Sync push / status / pull cycle on reconnect (jittered 0–45 s delay — thundering herd)
- Operation ordering + `client_operation_id` dedup
- Conflict handling and per-operation results UI (accepted → synced; rejected → manager review)
- Provisional → real ID mappings (`provisional_customer_mappings`, BFD/session/order)
- Retry logic and sync status screen (`More → Sync status`)

**Milestone:** 4-hour-offline story works end to end; 48 h/multi-day is the stretch goal.

---

## Cross-Cutting Workstream — UI States & Feedback

[09_ui_states_and_feedback.md](09_ui_states_and_feedback.md) is not a phase; its pieces land with their features: base loading/error states (P0), last-call banner (P3, signal-driven in P8), balance-gate feedback (P6), offline indicators and per-op sync results (P9–P10).

---

## Alignment with Backend Phases

| Client phase | Needs backend | Backend timing (roadmap) |
|--------------|--------------|--------------------------|
| P0 Foundation | — (mocks/local) | anytime from Week 1 |
| P1 Auth | Phase 1 (Identity, Keycloak) | Week 3–4 |
| P2 Bootstrap | Phase 1+ (widens later) | Week 3–4 → |
| P3 Money & BFD | Phase 4 (Finance) | Week 6–9 |
| P4 Sales & Checkout (cash) | Phases 3 ⇄ 4 integrated | ~Week 7–8 |
| P5 Customers | Phase 2 (Customer, Go) | Week 4–5 |
| P6 Orders | Phase 5 (Fulfillment) | Week 9–12 |
| P7 Production | Phase 5 (Fulfillment) | Week 9–12 |
| P8 Card + Real-time | Phase 7 (POS Integration) | Week 13–15 |
| P9 Offline | Phase 8 (Offline + Sync) | Week 15–19 |
| P10 Sync engine | Phase 8 (Sync Service) | Week 15–19 |

> P5 can start as soon as backend Phase 2 lands; it is sequenced after P4 here because customer *attach* only becomes meaningful once sales exist. Teams with capacity can build P5 in parallel with P3–P4.

---

## Build Order at a Glance

| Order | Module | Doc | Backend dependency |
|-------|--------|-----|-------------------|
| 1 | App foundation (layers, Room, DI, nav, connectivity) | 01, 09 | — |
| 2 | Authentication (online) + credential caching | 02 | Phase 1 |
| 3 | Bootstrap & session | 03 | Phase 1+ |
| 4 | Money & BFD | 07 | Phase 4 |
| 5 | Sales & checkout (cash) | 04 | Phases 3⇄4 |
| 6 | Customers (lookup / quick-enroll / attach) | 10 | Phase 2 |
| 7 | Orders (payments-on-orders, handover + balance gate) | 11 | Phase 5 |
| 8 | Production | 12 | Phase 5 |
| 9 | Card/split payments + WebSocket real-time | 04, 08 | Phase 7 |
| 10 | Offline operations (PIN, provisional IDs, queue) | 05, 02 | Phase 8 |
| 11 | Sync engine | 06 | Phase 8 |

# Hawk — Project Overview, Business Rules & Workflows

> **Version:** 1.1 — agentic SDD/session-readiness revision
> **Date:** 2026-07-14
> **Audience:** AI agents and engineers working on any part of Hawk. This is the single top-down business-context document: what the business is, what the solution does, which rules govern it, and how the flows run end-to-end (POS → backend → OMS / CRM / Finance / Notifications).
> **Authority:** this document *summarizes and cross-links* the authoritative specs in `docs/refined_architecture/*` and `docs/clients/*`. If anything here ever conflicts with those documents, **the architecture and client docs win** — then fix this file.
> **How to use (agents):** load this file together with the technology profile in `docs/ai_expertises/` matching the code you are touching. Read Part I–III once per session; consult Part IV (rules) and Part V (flows) for every feature that touches business behavior. Part VII is the "never break these" checklist.

---

## Session Operating Contract (AI + human)

This document is usable by itself as Hawk context, but implementation sessions should follow [agentic_sdd_workflow.md](agentic_sdd_workflow.md) and load the relevant domain/technology/security profiles.

- Treat the accepted feature SDD as the requested outcome and the source documents indexed in Part X as authority. This overview summarizes them and must be corrected when drift is found.
- Before implementation, inspect the current repository path and produce scope/non-goals, component/system-of-record map, invariants/current behavior, impact matrix, security/privacy analysis, performance/failure envelope, and test/rollout/rollback plan.
- The AI distinguishes confirmed documentation/code facts from assumptions, identifies conflicts, and proposes options. A human decides unresolved product, architecture, compliance/risk, and rollout questions.
- Stop before coding when authoritative sources conflict, ownership or cross-service consistency is unclear, a required API/event contract is incomplete, or a high/critical security uncertainty remains.
- Any order, deposit/installment, production, delivery, order projection, or order-sync change also requires [oms_domain_expertise.md](oms_domain_expertise.md).

## Known Documentation Reconciliation Gates

These are **open documentation conflicts or incomplete contracts, not new architecture decisions**. An SDD that touches one must resolve it with a human/ADR and update the authoritative source before implementation:

1. **Initial order + deposit identity/consistency:** client and build-order docs require a deposit linked by `order_id` in the order-creating sale, but the cross-service protocol does not yet pin when/who reserves the canonical order ID or how partial failure is reconciled.
2. **Event consumer matrix:** `commerce.payment.succeeded` and `commerce.refund.executed` payload notes say Fulfillment consumes order-linked events, while their matrix rows omit Fulfillment. The authoritative row, schema, partition key, consumers, and rollout order must agree.
3. **API contracts:** `refined_architecture/contracts/README.md` still marks most service contracts as planned placeholders. No endpoint depending on an unwritten request/response/error/idempotency contract is implementation-ready.
4. **Tenancy/RLS scope:** documents alternately describe RLS as language-agnostic and as limited to Go services. Each service/table must have one accepted enforcement design; RLS runtime roles must not own tenant tables or hold `BYPASSRLS` (or tables must use `FORCE ROW LEVEL SECURITY`).
5. **Android money schema:** the POS Orders example declares monetary columns as SQLite `REAL`, conflicting with the integer-minor-unit invariant. New implementation must use integer minor units; correct the authoritative example before relying on it.
6. **Gateway trust headers/rate limiting:** examples read client `X-Branch-Id` and add trusted identity headers without fully specifying removal/overwrite, authenticated service identity, or direct-service access controls. Pin the trust-boundary protocol and test spoofing through the real proxy path.
7. **Readiness semantics:** the cross-cutting table includes DB, Kafka, and Redis globally, but safe readiness depends on each service's request-critical versus bufferable/optional dependencies. Define a per-workload matrix to prevent unnecessary outage or restart cascades.

Do not “fix” these locally in application code. Record the chosen resolution in the SDD/ADR/contracts, update consumers and tests, and then implement it consistently.

## Table of Contents

1. [Part I — The Business](#part-i--the-business)
2. [Part II — The Solution, Top-Down](#part-ii--the-solution-top-down)
3. [Part III — Domain Concepts & Glossary](#part-iii--domain-concepts--glossary)
4. [Part IV — Business Rules Catalog (by area)](#part-iv--business-rules-catalog)
5. [Part V — End-to-End Workflows](#part-v--end-to-end-workflows)
6. [Part VI — Systems of Record (who owns what data)](#part-vi--systems-of-record)
7. [Part VII — Non-Negotiable Invariants (agent checklist)](#part-vii--non-negotiable-invariants)
8. [Part VIII — Explicitly Deferred / Out of Scope (do NOT build)](#part-viii--explicitly-deferred--out-of-scope)
9. [Part IX — Build Order (phases)](#part-ix--build-order)
10. [Part X — Source Document Index](#part-x--source-document-index)

---

# Part I — The Business

## 1.1 What kind of business Hawk serves

Hawk is a **multi-tenant Point-of-Sale and back-office platform for small and medium manufacturing-retail businesses** — shops that both **sell over the counter** and **produce custom items on order** (think: a furniture/carpentry workshop with a storefront, a bakery taking custom cake orders, a print shop, a metalworks with a sales counter). One organization (tenant) operates one or more **branches** (physical locations), each with POS devices at the counter and, often, a workshop in the back.

The operating reality Hawk is designed for (visible throughout the specs — COP/Colombia examples, habeas-data privacy language, WhatsApp as a first-class notification channel):

- **Cash-heavy.** Most payments are cash; cash accountability (who had the drawer, how much should be in it, who approved that withdrawal) is a first-class concern, not an afterthought.
- **Custom orders with deposits.** A customer orders a custom item, pays a deposit, the workshop produces it, the customer pays the balance over time, and picks it up / receives delivery. Money against an order arrives in multiple payments across days or weeks.
- **Unreliable internet.** The store must keep selling when connectivity dies — for hours, or up to ~48 hours (policy-configurable). Losing the ability to sell because the internet is down is an existential failure for the product.
- **Small teams wearing many hats.** A branch manager opens the day, approves voids, counts drawers, and closes the day. A cashier may also record production. The owner watches everything from a phone/web dashboard and gets WhatsApp digests.
- **Trust and audit matter.** Cash discrepancies, forced closes, offline operations, price overrides — everything sensitive is audited, approvable, and reviewable after the fact. The platform's answer to "something looks wrong" is never "the data was overwritten."

## 1.2 Who uses it (personas)

| Persona | Primary client | What they do all day |
|---------|----------------|----------------------|
| **Owner / Admin** | Back-Office Web, Management Web | Configures the organization and branches, watches cross-branch dashboards, resolves escalations, receives digests (WhatsApp/email) |
| **Regional Manager** | Management Web | Multi-branch oversight: BFD states, discrepancies, staff, reports |
| **Branch Manager** | POS + Management Web | Opens/closes the business day, opens their own money session, approves voids/refunds/cash-outs, force-closes stuck sessions, resolves BFD exceptions, manages the order book |
| **Cashier** | POS Android | Sales, payments (cash/card/mixed), customer attach/quick-enroll, payments on orders, delivery handover, their money session open/close |
| **Production / Workshop staff** | POS Android (Production module) | Works the production queue: start job, complete job, report defects/waste |
| **Finance Officer** | Back-Office Web | Read-only financial oversight: snapshots, discrepancies, ledger, post-close adjustments |
| **Catalog Manager** | Management Web | Products, categories, pricing |
| **Customer** | *(no client at launch)* | Buys, orders, receives receipts and order-status notifications **only if consented**. A customer-facing portal is an explicit post-release decision. |

## 1.3 The problem domain, top-down

The business problem decomposes into six interlocking sub-problems, and each maps to a part of the platform:

1. **Sell now, reliably, fast** — a cashier taps "Pay" and needs confirmation in ≤ 2 seconds, online or offline. → Commerce (checkout saga), offline-first POS.
2. **Account for every peso of cash** — daily cycle of opening counts, session counts, expected-vs-actual, discrepancy attribution per cashier. → Finance (BFD, money sessions, ledger, snapshots).
3. **Track the custom-order promise** — what was promised for when, what has been paid, what is late, what can be handed over. → Fulfillment (orders, manufacturing, delivery) + payments-on-orders in Commerce.
4. **Survive disconnection** — keep the full core cashier capability offline and reconcile honestly afterwards, never silently dropping or double-applying anything. → Offline sync protocol, provisional IDs, exception queue.
5. **Know the customer, respect their privacy** — capture customer identity at the register in seconds, keep PII in exactly one place, honor consent and habeas-data/GDPR-style rights. → Customer service (Go, PII-isolated).
6. **Record everything for the future without building analytics now** — the product decision is *"analytics is not the main goal right now, but register the data to process later."* → Event Archiver + Kafka retention; Analytics service deferred.

The launch **critical path** (the product's spine, in the roadmap's own words):

```
POS → customer creation → sale → order creation & management
    → payments registered on orders → order time tracking → delivery marking
    → notifications
```

## 1.4 What the product is at launch — and deliberately is not

**At launch, Hawk is:** a POS with bulletproof cash controls; an order book (OMS-lite) with promised dates and payment balances; a production facts-recorder; a lean customer registry (CRM data-capture); a notification dispatcher; and a permanent raw event record.

**At launch, Hawk is NOT (do not build these — see Part VIII):** an analytics/BI service, a full inventory system (no stock levels/reservations), a marketing CRM (no campaigns/segments/loyalty), a customer-facing portal, an accounting/ERP suite, or a multi-broker messaging platform (Kafka-only; RabbitMQ deferred).

---

# Part II — The Solution, Top-Down

## 2.1 The three clients

| Client | Type | Connectivity | Purpose |
|--------|------|-------------|---------|
| **POS Android App** | Kotlin, Jetpack Compose, offline-first | Works up to 48 h offline | THE primary client. Sales & checkout, customers (capture edge), orders (payments + handover), production queue, money & BFD, sync engine, real-time channel. Room/SQLite is the on-device source of truth; the network is a sync mechanism. |
| **Management Web App** | SPA (React recommended / Angular evaluated) | **Online-only** | Branch/staff/product/device administration, CRM workspace (customer 360, consent, merge/anonymize), OMS command center (orders board, manufacturing, deliveries, overrides), financial oversight (BFD dashboard, remote close, exception queue, snapshots), approvals & audit, notifications admin, launch-tier dashboards |
| **Back-Office Web App** | SPA (same codebase as Management, permission-scoped) | Online-only | Finance oversight, cross-branch views, platform configuration, post-close adjustments |

POS navigation: `[Sell] [Orders] [Customers] [Money] [More → Production, Sync, Snapshots, Settings]`. Management navigation: Organization/Branches, Staff, Catalog, Inventory, Customers, Fulfillment, Finance, Approvals/Audit, Notifications, Analytics (launch tier + locked post-launch tier), Devices.

## 2.2 The edge: API Gateway

**Spring Cloud Gateway** is the single entry point — no service is directly internet-exposed. It provides: route definitions, Redis-backed rate limiting (per-branch key for sync endpoints), JWT validation against Keycloak, CORS, request logging, OpenTelemetry trace propagation, plus **three Hawk-specific filters**:

1. **Device PoP/DST verification** — POS requests must prove device identity (see dual-principal auth, Part IV §12)
2. **Nonce replay check** — Redis-backed, fails **closed** if Redis is down
3. **Tenant context injection** — tenant/branch extracted from validated token claims, injected downstream

PSP webhooks pass through the Gateway but authenticate via **PSP webhook signatures**, not JWT.

## 2.3 The deployment units (microservices)

**7 units at launch** + the Sync Service (own project, offline phase) + Analytics (deferred). Java units are modular monoliths internally (multiple bounded contexts as in-process modules); Go units are small single-purpose services. Cross-unit communication is **Kafka events**, with exactly four sanctioned synchronous cross-unit calls (see §2.6).

### 1. Identity & Platform — `hawk-identity-platform` (Java 21/Spring, `hawk_identity_db`)

The tenancy and workforce root.

- **Organization module:** tenants, branches, branch configuration (currency, timezone, offline policy, receipt template, thresholds, order/delivery policies), **operating schedule (advisory only — never gates operations)**, branch status (ACTIVE/SUSPENDED/CLOSED)
- **Staff module:** workforce identities, roles (ADMIN, REGIONAL_MANAGER, BRANCH_MANAGER, CASHIER, FINANCE_OFFICER, CATALOG_MANAGER, PRODUCTION), granular permissions, **PIN management** (bcrypt hashes for offline auth — server is the source of truth)
- **Device Registry module:** POS device enrollment (key pair per device), Device Session Token (DST) issuance/rotation, PoP verification, revocation
- Publishes `identity.staff.*`, `identity.branch.*`, `identity.device.*`, `identity.auth.*` (audit trail)

### 2. Commerce — `hawk-commerce` (Java 21/Spring, `hawk_commerce_db`)

The selling engine — the busiest unit.

- **Sales module:** Sale aggregate (`DRAFT → FINALIZING → COMPLETED | VOIDED`), line items, pricing, optional `customer_id` + `customer_attached_via`, device binding
- **Payments module:** cash (instant, internal), card via **PSP tokenization** (Stripe/Adyen — never raw card data), refunds, split-payment legs, optional `order_id` linkage (deposits / installments / settlements on fulfillment orders)
- **Product Catalog module:** products, categories, pricing, tax config, catalog snapshot endpoint (ETag) for POS bootstrap
- **Checkout module:** the orchestrated **checkout saga** — a sealed-interface state machine (`Initiated → Validated → PaymentProcessing → Completed | Failed`) packaged as the pure-Java library `hawk-checkout-saga`, deployed **in-process** (checkout is the hottest sync path; it must not pay a network hop)
- **Inventory-light module:** append-only `stock_movement` journal (`PRODUCED | DELIVERED | ADJUSTED | WASTE`) — **no stock levels, no reservations at launch**
- **POS BFF module:** exactly three concerns — sync protocol (`/sync/push|pull|status`), WebSocket `/ws/pos` (notification-only), checkout entry point
- Maintains **event-fed local projections**: BFD state, money sessions, staff permissions, branch config, customer directory, order status
- Publishes `commerce.sale.*`, `commerce.payment.*`, `commerce.refund.*`, `commerce.catalog.*`, `commerce.stock.movement_recorded`

### 3. Finance — `hawk-finance` (Java 21/Spring, `hawk_finance_db`)

The money truth.

- **Finance Governance module:** **BranchFinancialDay (BFD)** lifecycle (`CLOSED → OPEN → CLOSING → CLOSED`, plus `PROVISIONALLY_OPEN → RECONCILED` offline), approval workflows, financial policies, **immutable daily snapshots**, provisional-BFD mappings, **BFD exception queue**
- **Money Management module:** cash position per account/branch, cash-in/out, **money sessions** (cashier shifts with drawer counts), manager **force-close** (audited escape hatch)
- **Ledger module:** double-entry journal, **append-only**, idempotent by `event_id`, posted **asynchronously** from events (never blocks the cashier); deposit-as-liability accounting
- Publishes `finance.bfd.*`, `finance.money.*`, `finance.ledger.*`, `finance.approval.*`, `finance.snapshot.*`

### 4. Fulfillment — `hawk-fulfillment` (Java 21/Spring, `hawk_fulfillment_db`)

The order book (OMS).

- **Orders module:** order created from `commerce.sale.completed` when the sale requires fulfillment; states `CREATED → IN_PROGRESS → READY → (DELIVERING) → DELIVERED | CANCELLED`; **`promised_date`** (customer commitment set at sale); **append-only `order_status_history`**; **per-order payment balance projection** (`total_amount / amount_paid / balance`) fed by `commerce.payment.succeeded {order_id}` — Finance remains the money truth
- **Manufacturing module:** production jobs (`QUEUED → IN_PROGRESS → COMPLETED | FAILED`) linked to orders
- **Delivery module:** scheduling, handover records (recipient, signature/photo proof), branch policy `require_settled_balance_before_handover`
- Publishes `fulfillment.order.*`, `fulfillment.manufacturing.*`, `fulfillment.delivery.completed` (the event that triggers deposit→revenue recognition in Finance)

### 5. Customer — `hawk-customer` (**Go**, `hawk_customer_db` with **Postgres RLS**)

The PII vault — deliberately lean.

- Registration (full or **POS quick-enroll**: name + phone in ~10 s), identity keys (phone/email/document — normalized + hashed for lookup, encrypted at rest, unique per tenant), **consent** per purpose (TRANSACTIONAL / MARKETING / ANALYTICS) with capture history, **merge** (audited), **anonymize** (right-to-erasure: PII replaced, ID + financial linkage preserved), **interactions** (manual CRM activities: calls/emails/visits/notes/complaints — Management Web only, append-only)
- Directory snapshot API for POS bootstrap / offline attach
- **NOT a CRM engine:** no campaigns, no loyalty, no segments at launch. Purchase history is *not* stored here — it lives in Commerce/events, linked by `customer_id`. This service answers "who is this customer", not "what did they buy".
- Publishes `customer.*` events — **IDs only, never PII** (single sanctioned exception: `customer.contact_channels_changed`, restricted-ACL topic consumed only by Notifications)

### 6. Notifications — `hawk-notifications` (**Go**, `hawk_notifications_db`)

Delivery infrastructure (not identity, not domain).

- Consumes trigger events directly from Kafka; resolves recipients via **event-fed contact projections** (staff from `identity.staff.*`, customer channels from `customer.contact_channels_changed`); renders per-tenant templates; dispatches via provider adapters (**SMTP email, WhatsApp BSP — first-class channel, FCM push**); retries with backoff, DLQ, delivery-status log, idempotent by `event_id`
- Triggers include: approval requested/decided, session force-closed, BFD closing/closed (+ discrepancy alerts), order status changed, delivery completed, digital receipts, flagged sync operations, auth lockouts

### 7. Event Archiver — `hawk-event-archiver` (**Go**, object storage MinIO/S3)

The permanent raw record — "record now, process later."

- One consumer group subscribed to **every** domain topic; writes each event **verbatim** (envelope + payload) to `hawk-events/{topic}/date=YYYY-MM-DD/part-N.jsonl.gz`; batched flushes; at-least-once (dedupable downstream by `event_id`); infinite retention
- **No queries, no APIs, no transformations.** It is the data contract with the future Analytics service.

### — Sync Service (own project, Phase 8; Go or Java)

**Command-replayer shape:** owns the sync transport/protocol (push/pull/status, ordering, dedup, conflict-policy mapping) and replays offline operations **as commands against the owning services' normal APIs**. It owns **no domain rules** — Finance still decides BFD validity, Commerce still runs checkout logic.

### — Analytics (deferred, Phase 9)

Reporting + Insights (RFM, cohorts, churn-risk, product affinity), bootstrapped by **replaying the event archive**. Nothing is lost by deferring — that is precisely why the Archiver exists. Management UI ships post-launch views **visible but locked** ("Available in a future release").

## 2.4 Technology stack (summary)

| Layer | Choice |
|-------|--------|
| Domain services | Java 21 (sealed interfaces, records, virtual threads), Spring Boot 4 / Framework 7, JPA + Flyway |
| Platform services | Go 1.24+ (pgx, franz-go, chi), `hawk-eda-go` shared module |
| Event backbone | **Apache Kafka only** (KRaft mode, Schema Registry). RabbitMQ deferred. |
| Databases | PostgreSQL per service (7 DBs + Keycloak DB); JSONB for snapshots/outbox; **RLS for tenancy in Go services** |
| Event archive | Object storage (MinIO local / S3 prod) |
| Cache | Redis (rate limiting, nonces, catalog cache, permission cache) — **not** BFD state (removed in v2.1) |
| Identity | Keycloak (single `hawk` realm, three public PKCE clients) |
| Edge | Spring Cloud Gateway |
| Observability | Micrometer + OpenTelemetry; correlation_id/tenant_id/branch_id/staff_id on every log line |
| Local dev | Docker Compose (v2.1 topology); production: Kubernetes |

## 2.5 Architectural principles (the platform's five commandments)

1. **Event-Driven Architecture with explicit sync/async boundaries.** Synchronous: every POS-facing write needing immediate feedback (checkout, BFD open/close, cash movements, refunds, voids, session open/close). Asynchronous: everything downstream (ledger, projections, order creation, notifications, archive).
2. **DDD with consolidated deployment.** Bounded contexts live as internal modules inside deployment units; contexts call each other in-process through ports; a module becomes a service only when metrics justify it ("why 5, not 17").
3. **Hexagonal architecture everywhere.** Pure domain (zero framework imports, ArchUnit-enforced in Java), application layer (use cases, ports, transactions), adapters at the edges.
4. **Offline-first POS.** The device is fully capable for core cashier operations without a server; a sync protocol reconciles honestly afterwards.
5. **Sync command, async downstream:** `POS → sync command → server confirms → POS updates UI; server → async event → downstream consumers`.

Key patterns in force: **transactional outbox** (every published event), **inbox dedup** (every consumer), **saga orchestration** (checkout, in-process), **CQRS** (ledger read models, projections), **event sourcing** (ledger, append-only), **BFF** (POS-specific endpoints), **local device auth** (offline PIN), **provisional IDs** (offline BFD/session/customer/order), **daily snapshots** (immutable), **notification-only WebSocket** (signal, then fetch via HTTP).

## 2.6 The only sanctioned synchronous cross-unit calls

Everything else crosses unit boundaries as Kafka events. These four HTTP calls are the complete list:

| Caller | Target | Endpoint | When |
|--------|--------|----------|------|
| Commerce (Checkout) | Finance | `GET /api/v1/bfd/current` | **Fallback only** — refresh the local BFD projection when stale (> 5 min) or cold. The event-fed projection is authoritative on the normal path. |
| Commerce (Sales / POS BFF) | Customer | `GET /api/v1/customers/lookup?phone=` | Customer attach at the register (local synced directory is the primary path, even online) |
| Commerce (Payments) | PSP (external) | PSP API | Card token confirm/capture, card refunds |
| Gateway | Identity | `/api/v1/devices/{id}/verify` | PoP/DST verification (or cached) |

Adding a fifth synchronous cross-unit call is an architecture change, not a convenience — it requires a documented decision.

---

# Part III — Domain Concepts & Glossary

| Term | Definition |
|------|-----------|
| **Organization (tenant)** | Root entity; one business. Multi-tenant isolation rides on `tenant_id` claims + Postgres RLS (Go services) / tenant-scoped queries (Java). |
| **Branch** | Physical location within an organization. Own BFD cycle, staff, devices, configuration, policies. Identified by code (e.g., `BRF007`). |
| **Branch configuration** | Currency, timezone, offline policy, receipt template, thresholds (`discrepancy_threshold`, `cash_out_approval_threshold`, `approval_timeout_minutes`), order/delivery policies (`order_minimum_deposit_pct`, `require_settled_balance_before_handover`, waste approval threshold), degraded-mode policy (`allow_unverified_cash_sales`, default OFF). |
| **Operating schedule** | Per-weekday opening hours on the branch. **Advisory only** — drives reminders ("day not opened 30 min after schedule"), alerts ("still open 2 h past schedule"), and analytics. **Never** gates sales or BFD transitions. |
| **Staff** | An employee: role + granular permissions + Keycloak account + PIN hash (bcrypt, for offline auth/approvals). |
| **Device** | An enrolled POS tablet/terminal with its own key pair. Device identity ≠ staff identity. |
| **DST (Device Session Token)** | Short-lived token binding a staff login to a specific device; accompanied by per-request **PoP (proof-of-possession) signatures** + nonces. |
| **BFD (BranchFinancialDay)** | THE financial gating container. One per branch per calendar date. No money movement, sale, or financial operation can occur outside an explicitly opened BFD. States: `CLOSED → OPEN → CLOSING → CLOSED`; offline: `PROVISIONALLY_OPEN → RECONCILED → CLOSED`. |
| **CLOSING ("last call")** | BFD state after the manager begins the close: **no new money sessions** (or cash-in/out) may start; sales continue **within already-open sessions** so cashiers finish their queues. |
| **Money session (cashier session)** | A cashier's shift at a device within a BFD: opening drawer count → all transactions tagged with `money_session_id` → closing count → expected-vs-actual discrepancy. One per cashier per BFD. |
| **Money position** | Current balance per named account (Main Cash Drawer, Card Receipts, Petty Cash…) per branch per BFD. |
| **Sale** | The commercial transaction (Commerce). `DRAFT → FINALIZING → COMPLETED | VOIDED`. Bound to device, staff, BFD, session, branch. Optional customer. |
| **Order** | The fulfillment commitment (Fulfillment) — "we must produce/deliver X by the promised date." Created from a completed sale **only when fulfillment is required**. Regular take-away sales create no order. |
| **Delivery / handover** | The physical transfer to the customer, with recipient name and optional signature/photo proof. Triggers revenue recognition of order deposits. |
| **Manufacturing job** | Workshop production unit linked to an order. `QUEUED → IN_PROGRESS → COMPLETED | FAILED`. |
| **Promised date** | The customer commitment set during order checkout. `promised_date < today` and not delivered/cancelled ⇒ **overdue** (red badge at counter and board). |
| **Payment / payment leg** | A money capture. Cash legs are instant/internal; card legs are PSP-tokenized. May carry `order_id` (kind derived server-side: DEPOSIT / INSTALLMENT / SETTLEMENT / REFUND). |
| **Customer** | A person or business in the Customer service. PERSON/BUSINESS, identity keys, consents, status ACTIVE/MERGED/ANONYMIZED. Anonymous walk-in sales remain the norm. |
| **Consent** | Per-purpose grant: TRANSACTIONAL (receipts, order updates), MARKETING, ANALYTICS — with capture channel and history. No consent ⇒ no messages, ever. |
| **Quick-enroll** | The POS fast path: name + phone (+ consent checkboxes) in ≤ 10 seconds; server dedups by phone. |
| **Stock movement** | Append-only journal fact: `PRODUCED | DELIVERED | ADJUSTED | WASTE`, signed quantity, references. Levels are a *derivable view*, not stored, not enforced. |
| **Ledger / journal entry** | Double-entry accounting record (debit + credit legs that balance). Append-only, idempotent by `event_id`, posted asynchronously. |
| **Daily snapshot (BranchDailySnapshot)** | Immutable pre-computed summary of the whole business day, created in the same transaction as BFD close. Corrections happen as separate **adjustments**, never mutations. |
| **Approval** | Workflow entity for sensitive operations: `PENDING → APPROVED → EXECUTED / REJECTED / EXPIRED / ESCALATED`. Online (manager push notification) or offline (manager PIN on the cashier's device). |
| **BFD exception queue** | Finance review queue for operations that violated the BFD invariant (offline replay after close, force-closed session operations). Flagged for managerial resolution — never dropped, never silently applied. |
| **`client_operation_id`** | `{BRANCH_CODE}-{UUIDv7}` generated on the device for every offline-capable write. Doubles as the idempotency key. The backbone of sync dedup. |
| **Provisional ID** | Device-generated ID for entities created offline (BFD, session, customer, order). Mapped to real server IDs at sync; devices apply the mappings to local references. |
| **Sync batch** | A `POST /sync/push` payload of ordered offline operations → `202 Accepted` → Kafka `sync.operations.{branch_id}` → processed in order → per-operation results (`ACCEPTED / REJECTED / FLAGGED / PENDING`). |
| **Projection** | An event-fed local read model of another service's data (BFD state, sessions, staff permissions, customer directory, order status). Staleness is tracked and exposed via health endpoints. |
| **Outbox / inbox** | Outbox: business write + event row in one DB transaction, published by a background poller. Inbox: consumer-side dedup by `event_id` inside the processing transaction. Both are mandatory, everywhere. |
| **Event envelope** | Standard fields on every event: `event_id` (UUIDv7), `event_type`, `aggregate_id/type`, `causation_id`, `correlation_id`, `schema_version`, `timestamp`, `source_service`, `tenant_id`, `branch_id`, `performed_by`. |
| **Contracts matrix** | `guidelines/event_contracts_matrix.md` — the single source of truth for every event. **No service may publish or consume an event not listed there.** |

---

# Part IV — Business Rules Catalog

The rules below are extracted from the authoritative flow/service docs. Each subsection names its source. When implementing anything that brushes against these, read the source doc too.

## 4.1 Branch Financial Day (BFD) — `business_flows/01_branch_business_day.md`

1. **The BFD is the financial gate.** No money movement, sale, or financial operation may occur outside an explicitly opened BFD.
2. **One BFD per branch per business date** (DB unique constraint `(branch_id, business_date)`).
3. **Opening** requires role `BRANCH_MANAGER` or `ADMIN`, an opening cash count with denomination breakdown, and an idempotency key. Publishes `finance.bfd.opened`.
4. **Two-step close.** Optional **begin-close ("last call")** flips `OPEN → CLOSING`: new money sessions (and cash-in/out) are rejected; checkout continues **only within already-open sessions**; the manager sees the live list of open sessions. **Final close** requires: BFD is `OPEN` or `CLOSING`; **zero** money sessions with status `OPEN` (checked transactionally); no pending sync operations for the branch. It records the closing cash count, computes expected-vs-actual discrepancy, creates the immutable daily snapshot **in the same transaction**, sets `CLOSED`, publishes `finance.bfd.closed`.
5. **Close blocked ⇒ structured 409.** `BFD_CLOSE_BLOCKED_OPEN_SESSIONS` carries the full open-sessions list (who, which device, since when) plus available actions. **Clients render this payload directly** — the structured-conflict UX is a platform pattern, not an error string.
6. **The concurrency guarantee is the database.** Sessions and the BFD live in the same Finance DB. Session open takes `SELECT … FOR UPDATE` on the BFD row and verifies `OPEN`; BFD close takes the same lock and verifies zero open sessions. The race "a session opens while the day closes" is serialized away. The resulting **invariant chain**: *sale requires an OPEN money session → session open requires an OPEN BFD (locked) → BFD close requires ZERO open sessions (locked)* ⇒ no sale can complete against a CLOSED BFD through the online path.
7. **BFD validation for other services (v2.1):** the **event-fed local projection is authoritative**. Fresh (≤ 5 min) ⇒ trust it (`OPEN` allows everything; `CLOSING` allows checkout only within an open session; `CLOSED` rejects). Stale (> 5 min) or cold ⇒ synchronous fallback `GET /api/v1/bfd/current` (circuit-broken). Both unavailable ⇒ **fail closed**, unless the branch policy `allow_unverified_cash_sales` (default OFF) permits **cash-only** sales flagged `bfd_state_unverified: true` when the last-known state was OPEN and staleness ≤ 30 min.
8. **Violations land in the exception queue, never on the floor.** Finance, when consuming a sale event that references a BFD not `OPEN`/`CLOSING` at `completed_at` (possible via force-closed sessions, offline replay, clock skew), posts it **flagged into the BFD exception queue** for managerial resolution: attach to the next BFD, or reopen-adjust. Every resolution is audited and posts the corresponding ledger/snapshot adjustment. Unresolved > 24 h escalates to admin.
9. **Offline provisional BFD:** manager PIN (verified against cached bcrypt hash, credential age ≤ 48 h) opens a local `PROVISIONALLY_OPEN` BFD; all offline operations are tagged with the provisional id. On sync: if no real BFD exists for that branch+date, the server creates one; if another device already opened it, the provisional maps to the existing BFD (**merge; first writer wins for creation**). Two offline closes: the first sync produces the authoritative close + snapshot, the second is rejected.
10. **The branch operating schedule is advisory** — reminders, alerts, analytics. It must never gate sales or BFD transitions. The BFD state machine is the only operational truth.

## 4.2 Money Sessions — `business_flows/05_money_sessions.md`

1. **One session per cashier per BFD** (DB unique `(staff_id, bfd_id)`).
2. **Session open** requires: BFD `OPEN` (not `CLOSING`/`CLOSED`) verified under the row lock; permission `CASH_SESSION_OPEN`; opening cash count with denominations.
3. **Every financial operation during the shift is tagged** with `money_session_id` — this is how cash accountability attributes to a person.
4. **Expected cash** = `opening_cash + total_cash_sales + total_cash_ins − total_cash_outs − total_cash_refunds − change_given_total`. Closing records declared vs expected, discrepancy typed `OVER`/`SHORT`.
5. **Close** by the session owner or a `BRANCH_MANAGER`. Discrepancy above the configurable branch threshold alerts the manager.
6. **Manager force-close** (`DEVICE_OFFLINE | DEVICE_LOST | CASHIER_UNAVAILABLE | OTHER`): fully audited (manager as closer, owner preserved, reason mandatory); if no drawer count is possible the session carries `variance_status: UNCOUNTED` and is flagged in the snapshot; publishes `finance.money.session_force_closed`; the affected device is notified via WebSocket and locks the session locally. Operations that arrive later from that device via sync are routed to the **BFD exception queue**.
7. **Session timestamps must fall within the BFD window.**
8. **Session transfer** between devices (device failure) is manager-only and **online-only**.
9. On sync of offline sessions, the **server recalculates expected cash from accepted operations**; if it differs from the device's figure (rejected ops), the discrepancy is updated and the manager notified.

## 4.3 Sales & Checkout — `business_flows/02_checkout_saga.md`, `clients/pos/04_sales_and_checkout.md`

1. **Checkout preconditions (two gates):** (a) the command references a `money_session_id` whose projection state is `OPEN` — the **structural gate**; (b) BFD projection `OPEN` or `CLOSING` — defense-in-depth (rule 4.1.7).
2. **Sale lifecycle** `DRAFT → FINALIZING → COMPLETED | VOIDED`; failed checkout **reverts the sale to DRAFT/OPEN** — the cart is never lost.
3. A sale must have **≥ 1 line item** and a **positive total** to finalize. Line prices are captured **at scan time** from the (possibly cached) catalog.
4. **Sales are device-bound** (`device_id` + local sale id) — the same sale cannot be edited on two devices, eliminating that whole conflict class.
5. **Customer attach is optional and skippable at any point while DRAFT** (`customer_attached_via: PHONE_LOOKUP | QR | MANUAL | NONE`); anonymous sales are the norm. **Orders require a customer** (see 4.6.3).
6. **The checkout saga is orchestrated in-process** (sealed interface state machine, `hawk-checkout-saga` library). The orchestrator coordinates; **domain objects hold the rules** (`sale.validateForCheckout()`, `CheckoutPolicy`).
7. **Compensation rules:** validation failure ⇒ nothing to compensate; payment initiation/PSP decline ⇒ sale reverted to OPEN, `compensated: true`; payment succeeded but confirmation failed ⇒ retry idempotently, unrecoverable ⇒ PSP reversal; async ledger failure ⇒ retry with backoff — **never blocks the cashier**.
8. **Saga state is persisted** (JSONB per transition) for crash recovery; a startup job resumes pending sagas; every step is idempotent.
9. **Idempotency:** `X-Idempotency-Key` per checkout. Replay of a completed checkout returns the cached response; in-progress returns `409 IN_PROGRESS`; failed allows a fresh attempt.
10. **Split (mixed) payments:** legs processed in sequence (cash first, then card); **all legs must succeed** or completed legs are compensated (cash returned).
11. **Receipt numbers:** server-assigned (`RCP-YYYY-MM-DD-####`). Offline receipts use `OFF-{BRANCH}-{seq}` and are replaced by the server number on sync.
12. **Latency is a product feature:** cashier confirmation ≤ 2 s online; offline checkout ~instant (< 300 ms target).

## 4.4 Payments & PSP Integration — `business_flows/07_payment_integration.md`

1. **Minimize and validate PCI DSS scope.** Hawk must never see, store, or transmit raw card data (PAN/CVV/expiry). Card interactions happen in the PSP SDK/terminal; Hawk stores only approved provider references/display metadata. Tokenization reduces scope but does not automatically remove merchant validation or integration obligations; document the assessed scope and evidence.
2. **Cash payments are instant and internal** — no external call.
3. **Card online:** PSP SDK authorizes on-device → POS sends the token → Commerce confirms/captures via PSP API inside the saga's payment step.
4. **Card offline works only with a terminal that has its own network.** The POS records `terminal_receipt_id` + auth code (`CARD_SALE_TERMINAL_OFFLINE`); at sync the server reconciles with the PSP. **PSP confirms ⇒ accepted; PSP denies ⇒ FLAGGED for manual reconciliation, never auto-rejected** (the terminal *did* authorize at the time).
5. **Card without a connected terminal never works offline.** Card refunds never work offline (PSP must process the reversal).
6. **Never open a DB transaction across a PSP call** — the PSP call sits in the saga step with compensation semantics.
7. **Payments may reference an order** (`order_id`): deposits, installments, settlements are ordinary POS money captures (they require an open session + BFD and hit the drawer/session summary). The payment `kind` is derived server-side (`INSTALLMENT` while balance remains, `SETTLEMENT` at zero). **Overpayment is rejected** client- and server-side (`amount ≤ balance`).
8. **PSP webhooks** (capture confirmations, disputes, refund completions) are signature-verified (not JWT), idempotently processed, and disputes create records + manager notifications.

## 4.5 Voids, Refunds & Approval Workflows — `business_flows/06_sync_and_approval_flows.md`

1. **Operations that require approval:** void sale, cash refund, card refund, cash-out above the branch threshold, price override, discount above threshold. Approver: `BRANCH_MANAGER`. Timeouts: 10 min (void/refund), 5 min (cash-out/price/discount) — then `EXPIRED` (a scheduled job sweeps every minute). Escalation after threshold time.
2. **Online approval:** cashier requests → approval record `PENDING` → push notification to manager devices → manager approves/rejects on *their* device → server executes and pushes the result to the cashier via WebSocket.
3. **Offline approval = manager PIN on the cashier's device.** The operation records `approved_by`, `approval_method: OFFLINE_PIN`; the server validates the manager's identity and approval chain at sync.
4. **Voids:** manager approval always; offline limited to **same-day, own sales**. Publishes `commerce.sale.voided` ⇒ Finance reverses ledger + money position.
5. **Refunds:** manager approval always; cash refunds allowed offline (same-day, within `maxOfflineRefundAmount`); **card refunds online-only** through the PSP using the original transaction reference. Publishes `commerce.refund.executed`.
6. **Cash-out** above `cash_out_approval_threshold` requires approval (offline: manager PIN, bounded by `maxOfflineCashOutAmount`).

## 4.6 Orders & Fulfillment (OMS) — `services/4_fulfillment_service.md`, `clients/pos/11_orders.md`, `clients/management/10_fulfillment_oversight.md`, `fulfillment_timeline_context.md`

1. **Sale ≠ Order ≠ Delivery.** Sale = the commercial transaction (Commerce). Order = the fulfillment commitment (Fulfillment). Delivery = the physical handover. A sale creates an order **only** when a line item requires manufacturing, later delivery, or custom production. Take-away sales create no order.
2. **Order checkout fork (POS):** when the cart contains fulfillment items, "Pay" first collects: promised date (default = today + product lead time), delivery vs pickup, and the customer (mandatory — auto-opens the search sheet), then a **deposit** (full / 50% / custom ≥ `order_minimum_deposit_pct`, enforced client-side and re-validated server-side), then the normal payment sheet for the deposit amount. The success screen shows the **order number** prominently.
3. **An order without a customer cannot exist** — it couldn't be tracked or notified.
4. **Order states:** `CREATED → IN_PROGRESS → READY → (DELIVERING) → DELIVERED | CANCELLED`. `order_status_history` is **append-only** (status, entered_at, performed_by — never overwritten). Lead-time and promised-vs-actual metrics are **derived later from this history, not stored**.
5. **Overdue** = `promised_date < today` and status not `DELIVERED`/`CANCELLED`. Surfaced everywhere (POS list, kanban board) in red.
6. **Per-order payment balance** is a Fulfillment **projection** from `commerce.payment.succeeded {order_id}` / `commerce.refund.executed {order_id}` (`total / paid / balance`). **Finance remains the money truth** — the projection is for display/gating.
7. **Deposit-as-liability (GAAP/IFRS):** order deposits post to a liability account; **revenue is recognized when `fulfillment.delivery.completed` arrives**, not when the money is taken.
8. **Balance gate at handover:** if branch policy `require_settled_balance_before_handover = true` and balance > 0, handover is blocked with a structured, self-explaining rejection offering "Take Payment First." **The POS deliberately has no override.** The Management Web has one (`DELIVERY_OVERRIDE`, reason required, audited).
9. **Handover** records recipient name (prefilled), optional signature (canvas) and photo (camera) proof.
10. **Offline handover** is allowed but flagged: the balance gate is evaluated against the local balance and **re-validated server-side on sync**; a violation lands in the manager's flagged-operations review. Physical facts win — the handover happened; review follows.
11. **Cancel order** (Management only): warning shows the paid amount; if payments exist it routes into the refund workflow (approval).
12. **Manual interventions** (promised-date change with reason + customer notification, manual status transition for corrections, cross-branch reassignment) are Management-only, permission-gated, audited.
13. **Order payments are read-only in Management** — money is captured only at the POS (it must hit a money session).

## 4.7 Manufacturing / Production — `clients/pos/12_production.md`

1. **Job states:** `QUEUED → IN_PROGRESS → COMPLETED | FAILED`. The POS production module is a **facts recorder** — planning, reprioritization, and FAILED-marking live in the Management Web.
2. **Complete** records the produced quantity ⇒ **stock movement `PRODUCED`** and advances the order. **Completing the last open job flips the order to `READY`** — the cashier sees it, the customer is notified (if consented), the manager's board updates. One tap, three surfaces.
3. **Defect/waste report** ⇒ stock movement `WASTE` with quantity + reason; the job stays `IN_PROGRESS` (rework) or is marked `FAILED` by a manager. **Waste above the configurable threshold requires approval** (same workflow as cash-out).
4. **Offline:** queue browsing (cached) and status updates (queued ops) work offline; a status update against an order cancelled while offline is rejected + flagged, but the physical quantities remain recorded as stock movements — the journal is append-only and facts win.
5. Queue is sorted by `promised_date` ascending; overdue in red.

## 4.8 Inventory-Light — `services/2_commerce_service.md §5`, `clients/management/11_inventory_movements.md`

1. **Append-only movement journal only:** `PRODUCED | DELIVERED | ADJUSTED | WASTE`, signed quantities, references to order/sale, performed_by, reason (for ADJUSTED/WASTE).
2. **No stock levels, no thresholds, no reservations, no decrement gating at launch — anywhere, including UI.** Levels are a derivable view (sum of movements). If a stakeholder asks: "the journal already records everything needed — levels come next release" (Phase 9).
3. **Corrections are compensating `ADJUSTED` entries** referencing the original — rows are immutable (ledger philosophy).
4. **Sources:** production complete (`PRODUCED`), defect (`WASTE`), delivery handover (`DELIVERED`), sale of stock-tracked products (`DELIVERED`), manual Management entry (`ADJUSTED`/`WASTE`, reason mandatory, large waste approval-gated).

## 4.9 Customers, CRM & PII — `services/6_customer_service.md`, `clients/pos/10_customers.md`, `clients/management/09_customer_management.md`

1. **PII lives in exactly one database** (`hawk_customer_db`). This is what makes habeas-data/GDPR-style anonymization and deletion tractable. No other service stores customer names, phones, emails, or documents.
2. **Events carry IDs only — never PII.** The single sanctioned exception is `customer.contact_channels_changed` on a restricted-ACL topic consumed only by Notifications.
3. **Identity keys** (PHONE / EMAIL / DOCUMENT): normalized + hashed for lookup, encrypted at rest, unique per `(tenant, type, hash)`. Dedup on registration and import.
4. **Quick-enroll** (POS): name + phone (+ consent checkboxes) in ≤ 10 seconds. Server dedups by phone — an existing match returns the existing customer ("Customer already registered — attached").
5. **Consent** per purpose (TRANSACTIONAL / MARKETING / ANALYTICS), captured with channel and history; revocation takes effect immediately (Notifications projection updates). **A customer without consent is never messaged.**
6. **Anonymize** (right to erasure): PII replaced; `customer_id` and financial linkage preserved for accounting integrity; `customer.anonymized` purges POS device directories and Notification projections. Irreversible; confirmation requires typing the customer name; audited.
7. **Merge** (duplicates — typically offline enrollments at different devices): audited wizard; survivor picked field-by-field; `customer.merged` re-points Commerce directory entries and Fulfillment open orders.
8. **The POS directory is minimal by design:** id, display name, normalized phone, best-effort counters. **No addresses, no documents, no other-branch purchase amounts on the device.**
9. **Interactions** (calls, emails, visits, notes, complaints) are manual, Management-Web-only, **append-only and immutable** — corrections are new notes referencing the old one. `customer.interaction_recorded` carries IDs + kind only; content never leaves the Customer DB.
10. **The customer timeline is merged at read time** (interactions + sale/order/notification events) — purchases are never duplicated into the Customer DB.
11. **CSV export requires `MARKETING_EXPORT` and is audited** — PII leaves the system.
12. **No campaigns, segments, loyalty, or portal at launch** — UI placeholders ship visible-but-locked.
13. **Offline attach/enroll:** local directory lookup first (even online); offline quick-enroll creates a provisional customer ID (`{BRANCH}-{UUIDv7}-cust`) queued as `CUSTOMER_QUICK_ENROLL`; the server dedups on sync (two devices enrolling the same phone converge silently on one customer).

## 4.10 Notifications — `services/7_notifications_service.md`, `clients/management/12_notifications_admin.md`

1. **Only the Notifications service sends messages.** Other services publish domain events; Notifications consumes, resolves recipients (event-fed contact projections), renders per-tenant templates, dispatches (SMTP, WhatsApp BSP, FCM), tracks delivery.
2. **Consent-aware always:** customer-facing messages (receipts, order status, delivery confirmation) require an attached customer with the relevant consent. The POS's "Send digital receipt" toggle only **flags intent** — dispatch happens server-side on `commerce.sale.completed`.
3. Staff/owner alerts include: approval requested/decided, session force-closed, BFD closing/closed + discrepancy over threshold, flagged sync operations, auth lockouts, schedule-advisory reminders.
4. Retries with backoff, DLQ, delivery-status tracking, idempotent dispatch (inbox dedup by `event_id`).

## 4.11 Offline Operation & Sync — `business_flows/03_offline_sync_protocol.md`, `guidelines/offline_policy.md`, `clients/pos/05/06`

1. **Offline-first means Room/SQLite is the source of truth on the device.** Every screen renders from the local DB; server responses update the DB, not the UI. One rendering path online and offline.
2. **Allowed offline:** cash sale, card sale via terminal-with-own-network, cash-in/out, cash refund (manager PIN, same-day, capped), void (manager PIN, own same-day sales), provisional BFD open/close, session open/close, product lookup/price check, customer quick-enroll/attach, order creation (rides the sale), cash payments on known orders, handover (flagged), production status updates.
3. **Never offline:** staff creation, permission changes (a cashier can never become a manager offline), PIN/password changes, branch configuration, catalog modification, inter-branch transfers, card refunds, account/wallet creation, card sales without a connected terminal.
4. **Credential age policy:** offline PIN auth works only while `now − last_online_auth ≤ maxCredentialAge` (default **48 h**; `maxOfflineDays` default 3). Beyond it: *"Offline credentials expired. Internet connection required."* The Tuesday-no-internet scenario (Mon online → Tue/Wed offline OK → Thu denied) is the canonical acceptance test.
5. **Every offline-capable write carries `client_operation_id`** (`{BRANCH}-{UUIDv7}`), which doubles as the idempotency key. Skipping it on any new offline op type is a review-blocking defect.
6. **Push protocol:** `POST /sync/push` (batch, ordered) → `202 Accepted` → Kafka `sync.operations.{branch_id}` (partition per branch ⇒ per-branch ordering, cross-branch parallelism) → SyncOperationProcessor validates and routes each operation to the owning module **as a normal command** → results in `sync_results` → device learns via `GET /sync/status` or WebSocket push.
7. **Operation results:** `ACCEPTED` (mark SYNCED, store server id + mappings), `REJECTED` (surface to manager for resolution), `FLAGGED` (accepted but flagged for audit review), `PENDING`.
8. **Conflict policy (fixed, do not improvise):**
   - Price changed while offline ⇒ **accept at the device's price**; flag if difference exceeds threshold.
   - BFD closed before the op's timestamp ⇒ **REJECT** (`BFD_CLOSED_AT {time}`) → exception queue path.
   - Staff permissions revoked while offline ⇒ **ACCEPT + FLAG** (valid when performed).
   - Duplicate push (network retry) ⇒ **deduped** by `client_operation_id`.
   - Two devices open the same provisional BFD ⇒ first creates, second **merges** to the same real BFD.
   - Two offline BFD closes ⇒ first wins; second rejected.
   - Payment against an order cancelled while offline ⇒ reject + flag (refund workflow).
   - Handover on an order not READY server-side ⇒ **apply + flag** (physical facts win).
9. **Pull protocol:** `GET /sync/pull?since_sequence=N` returns ordered deltas (products, staff, BFD, config, customers) from the branch event log; the device applies them and stores the new sequence. Bootstrap uses heavy snapshot endpoints (catalog, customer directory) with ETags — **separated from the lightweight ops push** so catalog downloads never block operation sync.
10. **Thundering herd mitigation is mandatory:** client-side jittered reconnect (0–45 s random), server-side 202+Kafka intake, per-branch rate limiting at the Gateway.
11. **Device clocks are untrusted.** `local_timestamp` is recorded but the server is the time authority at reconciliation; devices must not enforce business decisions by comparing local time to BFD windows (advisory UI only).
12. **Retention on device:** SYNCED ops ≤ 30 days (configurable max 30), PENDING_SYNC never auto-deleted, REJECTED kept 7 days after review window, snapshots ≤ 30 days.
13. **The sync engine is a domain component** with the same test rigor as the backend saga: scripted operation-log replays against a live stack (offline day(s) → reconnect → assert server state, ID mappings, conflict outcomes).

## 4.12 Identity, AuthN/AuthZ & Device Security — `cross_cutting_components.md §2`, `clients/pos/02_authentication_flows.md`

1. **Keycloak, single realm `hawk`,** multi-tenant via claims. Three **public** clients with **Authorization Code + PKCE only**: `hawk-pos-android` (scopes `pos`, `offline_access`), `hawk-management-web` (`management`), `hawk-backoffice-web` (`backoffice`). **ROPC is banned** (deprecated in OAuth 2.1; breaks MFA/SSO).
2. **Token policy:** access 15 min (all clients); refresh 72 h (POS) / 8 h (web), **rotation enabled**. The Gateway validates the `aud` claim — a POS token cannot call management endpoints and vice versa. Scope-based route isolation.
3. **Dual-principal POS auth:** every POS request carries the **staff JWT** *and* the **device DST + PoP signature** (device Keystore-backed key pair, per-request nonce). Nonce replay defense in Redis **fails closed**; rate limiting fails open.
4. **PIN rules:** server is the source of truth (hashes synced to devices — devices never generate PINs); **branch-unique** (enables PIN-only offline auth without username); 4–6 digits; no sequential (1234) or repeated (1111); lockout counters persist and sync; **cross-device brute-force aggregation** on the server can suspend an account.
5. **Tenancy comes from validated token claims — never from the request body.** Go services enforce isolation with **Postgres RLS** (`app.tenant_id` set per transaction); Java services with tenant-scoped queries; CI must include a cross-tenant isolation test.
6. **Permission projections fail closed:** if a service's staff-permission projection is stale beyond tolerance (30 s for POS operations), the operation is rejected with 503.
7. **All authentication events are audited** to Kafka (`identity.auth.*`), including offline logins and lockouts synced after the fact.
8. **Web clients:** tokens in memory only (never localStorage); silent renew; single-flight 401 refresh; logout clears caches. Roles gate routes and menus in the UI, but **the API is the real enforcer**.

## 4.13 Ledger & Accounting — `services/3_finance_service.md`

1. **Double-entry, append-only, no updates, no deletes.** Every entry has balancing debit and credit legs (DB check constraint).
2. **Idempotent by `event_id`** — event replay is safe by construction.
3. **Posted asynchronously** from `commerce.sale.completed`, `commerce.refund.executed`, cash movements — never blocks the cashier.
4. Canonical postings: cash sale ⇒ *Debit Cash / Credit Sales Revenue*; card sale ⇒ *Debit Card Receipts / Credit Sales Revenue*; cash refund ⇒ *Debit Sales Revenue / Credit Cash*; **order deposit ⇒ Credit a liability account; on `fulfillment.delivery.completed` ⇒ reclassified to revenue**.
5. Finance Kafka topics retain **365 days** for audit replay.

## 4.14 Daily Snapshots — `business_flows/08_daily_snapshots.md`

1. Created at BFD close, **in the same transaction**, unique per `(branch, business_date)`, versioned, **immutable forever**.
2. Contents: opening state (balances, denominations, who/when), every transaction chronologically (type, amount, who performed, who approved, which session, `authenticated_via`), closing state (expected vs actual, discrepancy), consolidated money summary (totals + counts by category), and per-cashier session records.
3. **Post-close corrections are `snapshot_adjustments`** referencing the snapshot (CORRECTION / LATE_SYNC / DISPUTE / DISCREPANCY_RESOLUTION), approval-tracked. Reports display `original + adjustments = adjusted total`.
4. POS caches recent snapshots (≤ 30 days) for the manager's daily-reports screen.

## 4.15 Events, Data & Messaging Discipline — `guidelines/event_contracts_matrix.md`, `cross_cutting_components.md §1/§5`

1. **The contracts matrix is law.** Every event has exactly one producer and declared consumers. Publishing or consuming an undeclared event is forbidden; CI contract tests enforce it. Changes to the matrix require review.
2. **Envelope standard** on every event (event_id UUIDv7, causation/correlation ids, schema_version, tenant/branch/performed_by…). Partition keys per aggregate (`sale_id`, `branch_id`, `order_id`, `customer_id`, `device_id`) guarantee per-aggregate ordering.
3. **Outbox always** (business write + outbox row, one transaction — via `hawk-eda-spring-boot-starter` / `hawk-eda-go`; never a direct `kafkaTemplate.send()` / producer call from business code). **Inbox dedup always** (by `event_id`, same transaction as the projection update).
4. **Schema evolution:** adding fields allowed (consumers ignore unknowns); removing/renaming/retyping requires a new `schema_version`. Registry compatibility checks in CI.
5. **Retention tiers:** `finance.*` 365 d; `commerce.sales/payments.*` 90 d; `commerce.catalog.*` 7 d; `identity.*` 30 d; `sync.*` 7 d. DLQ per topic (`{topic}.dlq`) with alerting and a manual replay runbook.
6. **Database-per-service, no cross-DB queries, no shared schemas.** Data crosses boundaries as events or via the four sanctioned sync calls (§2.6). Platform enforces it physically (per-service DB users; commerce's user cannot read finance's DB).
7. **Consumer groups:** `{service}.{topic}`.
8. **The Event Archiver consumes everything** — it is the implicit consumer of every topic in the matrix.
9. **Caches are event-invalidated with TTL fallback.** The POS WebSocket carries **notification signals only, never data payloads** — clients fetch updated data via HTTP on signal (notify-then-fetch). Patching UI state from a socket payload is a defect on every client.

## 4.16 Money Representation

1. **Never binary floating point for money. Anywhere.** DB: `DECIMAL(15,2)`. Events/API: `{ "value": 150.00, "currency": "USD" }` (ISO 4217 per branch).
2. **Clients compute in integer minor units** (Android: `Long` cents end-to-end; web: integer minor units), formatting only at display (`Intl.NumberFormat` / `BigDecimal` at the edge). Change calculation and session expected-cash math are property-tested.
3. Currency is a branch attribute (e.g., COP, USD) — every money value travels with its currency.

## 4.17 Resilience & Degradation (business-visible behavior) — `cross_cutting_components.md §6`

| Failure | Required behavior |
|---------|-------------------|
| Finance down | **Checkout continues** on fresh local projections (normal path needs no Finance call). Stale projection + Finance down ⇒ fail-closed (or flagged cash-only per branch policy). BFD open/close and cash ops wait for recovery. |
| PSP unreachable | Payment step fails ⇒ sale reverts to OPEN ⇒ cashier retries or switches to cash. |
| Kafka down | Outboxes buffer; services keep serving; events flush on recovery. Alert on outbox depth. |
| Redis down | Rate limiting **fails open** (availability); nonce replay check **fails closed** (security). |
| Device crash mid-checkout | Saga state (server) + Room/SavedStateHandle (device) resume the interrupted sale exactly; pending sales are fetched at bootstrap. |

---

# Part V — End-to-End Workflows

Verbose narratives of the flows that define the product. Event names are the real ones from the contracts matrix.

## 5.1 Morning: opening the branch

1. Manager signs in on the POS (Keycloak PKCE via Custom Tab → JWT; device binds via DST). Bootstrap fires its parallel reads (§5.8).
2. BFD response says "no BFD today" → POS prompts **Open Day**. Manager enters the opening cash count with denomination breakdown → `POST /api/v1/bfd/open` (role-checked, idempotency-keyed).
3. Finance validates *no BFD already open for branch+date*, creates the BFD `OPEN`, publishes **`finance.bfd.opened`** (partition `branch_id`).
4. Commerce's consumer updates its **BFD projection** (checkout gate now open). Analytics-bound copy lands in the archive.
5. Each cashier opens their **money session** with their drawer count → Finance locks the BFD row, verifies `OPEN`, inserts the session (one per cashier per BFD) → `finance.money.session_opened`. Commerce updates the session projection. The branch is selling.

## 5.2 A simple cash sale (online)

1. Cashier taps **New Sale** → local DRAFT in Room (bound to device, staff, BFD, session; `client_operation_id` allocated). Products tapped from the cached grid; totals recompute per line.
2. (Optional) **[+ Customer]** chip → phone lookup against the local directory (server fallback online) or 10-second quick-enroll. Attach is local until checkout.
3. **Pay → Cash**, cashier enters cash received; POS computes change; `POST /api/v1/sales/{id}/checkout` with idempotency key.
4. Gateway: JWT + DST/PoP + nonce + rate limit + tenant injection → Commerce.
5. **Checkout saga:** validate preconditions (OPEN money session — structural gate; BFD projection OPEN/CLOSING) → `Initiated → Validated` (domain validation; sale → FINALIZING) → `PaymentProcessing` (cash = instant internal record) → `Completed` (sale COMPLETED, receipt number assigned). Response ≤ 2 s with change due.
6. **Async downstream** via outbox → Kafka: **`commerce.sale.completed`** (with `customer_id`, `money_session_id`, `bfd_id`) and **`commerce.payment.succeeded`** →
   - **Finance**: posts the double-entry journal (Debit Cash / Credit Revenue), updates the money position (`finance.money.position_updated`, `finance.ledger.entry_posted`).
   - **Fulfillment**: checks whether the sale requires fulfillment (here: no) — no order.
   - **Notifications**: if a consented customer is attached and the receipt toggle was on → dispatches the digital receipt (email/WhatsApp).
   - **Event Archiver**: writes everything verbatim.
7. The cashier never waits for any of step 6.

## 5.3 Card and split payments

Card: the PSP SDK/terminal handles the card physically → returns a token → the saga's payment step confirms/captures via the PSP API → decline ⇒ `Failed`, sale reverts to DRAFT, cashier retries or switches to cash. Split: cash leg first (instant), card leg second; card failure ⇒ cash leg compensated (returned to the customer). Offline card works only with a terminal that has its own network (reconciled at sync by `terminal_receipt_id`; PSP mismatch ⇒ FLAGGED, human reconciles).

## 5.4 The custom-order lifecycle (the product's spine)

1. **Sale with fulfillment items** → the **Order Checkout fork**: promised date, delivery/pickup, **customer required** (auto-opens search), **deposit** (≥ branch minimum %), then the normal payment sheet for the deposit.
2. Checkout completes → `commerce.sale.completed` (customer + fulfillment flag) → **Fulfillment creates the order** (`fulfillment.order.created`) with `promised_date` and the deposit already reflected in the balance projection (deposit payment carried `order_id`). **Finance posts the deposit as a liability**, not revenue.
3. **Workshop:** the job appears in the POS Production queue (sorted by promised date). *Start* → `fulfillment.manufacturing.started`. *Complete* → produced quantity ⇒ stock movement `PRODUCED` (`commerce.stock.movement_recorded`) → last job done ⇒ order `READY` (`fulfillment.order.status_changed`) → the customer gets an "order ready" message (if consented), the cashier's Orders list refreshes on WebSocket signal, the manager's kanban card moves live.
4. **Interim payments:** the customer drops by and pays an installment — the Orders module runs the **normal checkout sheet** (it's a real POS money capture: OPEN session + BFD required, hits the drawer). Server derives `kind` (INSTALLMENT/SETTLEMENT); overpayment rejected. `commerce.payment.succeeded {order_id}` updates the Fulfillment balance.
5. **Handover:** *Mark Delivered* → **balance gate** (if the branch requires settled balance and balance > 0: blocked with "Take Payment First"; override exists only in Management, audited) → handover form (recipient, optional signature/photo) → order `DELIVERED` → **`fulfillment.delivery.completed`** → **Finance reclassifies the deposit liability to revenue** (GAAP/IFRS: revenue at delivery).
6. Throughout, the append-only `order_status_history` is the timeline every surface renders; promised-vs-actual is visible (overdue in red) and lead-time metrics get derived later.

## 5.5 Void & refund (with approvals)

Online: cashier requests → approval record PENDING → **`finance.approval.requested`** → push to manager devices → manager decides on their device → server executes (void reverses the sale; refund reverses money) → **`commerce.sale.voided`** / **`commerce.refund.executed`** → Finance reverses ledger + position → cashier's device notified via WebSocket. Offline: manager walks over, enters PIN on the cashier's device; the op records the approval chain (`approval_method: OFFLINE_PIN`) and is validated at sync. Card refunds: online only, via PSP, always manager-approved.

## 5.6 Evening: the two-step close

1. Manager (POS or Management Web) taps **Begin Close — "last call"** → BFD `CLOSING` (row-locked) → **`finance.bfd.closing`** → Commerce projection flips (new sessions/cash-in/out rejected; checkout continues in open sessions); branch devices show the last-call banner; the manager watches the live open-sessions list.
2. Cashiers finish queues, count drawers, close sessions (expected-vs-actual per cashier; discrepancy alerts over threshold).
3. A cashier's tablet died? **Force-close** (reason mandatory, `UNCOUNTED` variance if no count, device notified/locked, `finance.money.session_force_closed`, owner + manager alerted).
4. Manager taps **Close Day** with the final count. Zero open sessions (transactionally verified) ⇒ Finance computes the day's discrepancy, **creates the immutable snapshot in the same transaction**, sets `CLOSED`, publishes **`finance.bfd.closed`** + **`finance.snapshot.created`**. Any open session ⇒ **409 with the open-sessions list** rendered as actions (Remind / Force-close), not an error string.
5. Owner digest (WhatsApp/email) summarizes the day; discrepancy over threshold triggers its alert.

## 5.7 The offline day (Tuesday-no-internet) and the reconnect

1. Monday: everyone authenticated online at some point — credentials (incl. bcrypt PIN hashes) cached. Monday night the internet dies.
2. Tuesday 08:00, zero connectivity: manager PIN-opens a **provisional BFD** (credential age ~15 h < 48 h). Cashiers PIN-in, open provisional sessions. Cash sales, terminal card sales, cash-in/out, PIN-approved voids/refunds, quick-enrolls, order payments, handovers (flagged) — all recorded locally, each with `client_operation_id`, tagged `authenticated_via: LOCAL_PIN`, queued in order.
3. Tuesday 18:00: provisional close with local counts (best-effort summary). Wednesday can repeat (~39 h). Thursday (~63 h) would be **denied** — credentials expired.
4. **Internet returns:** jittered delay (0–45 s) → `POST /sync/push` (ordered batch) → 202 → Kafka `sync.operations.{branch_id}` → the processor replays each op **in order as normal commands**: provisional BFD → real BFD (create or merge), sessions mapped, sales re-executed (events flow as if online — ledger, orders, notifications, archive all catch up), approvals validated.
5. Results return (status poll / WebSocket): ACCEPTED ops get server IDs + provisional→real **ID mappings** (BFD, session, customer, order) which the device applies to local references; REJECTED ops (e.g., after a server-side BFD close) surface to the manager; FLAGGED ops (revoked permissions, price drift, handover violations) land in the audit/flagged review; BFD-invariant violations land in the **Finance exception queue** for attach-to-next-day or reopen-adjust resolution — each resolution posting an audited snapshot adjustment.
6. The server recalculates session expected-cash from accepted ops; deltas notify the manager.

## 5.8 POS bootstrap (session init)

Auth first (sequential), then **six-plus parallel reads**, rendering progressively: current BFD (or "Open Day" prompt), catalog snapshot (ETag/304), effective permissions (menu gating), money position (drawer display), pending sales (resume interrupted sale), sync pull since last sequence, customer directory snapshot, open orders. Each endpoint has its own cache TTL and failure fallback (cached copy + warning, or graceful hide). Offline: everything loads from Room. **The client orchestrates reads only — never writes.** After bootstrap the WebSocket connects.

## 5.9 Real-time channel (notify-then-fetch)

`WS /ws/pos` (and SSE/WS for the web apps) pushes **signals only**: BFD state changed, catalog price changed, staff deactivated (force re-auth if current user), sync batch completed, approval events, force-close notices, order status changed. On a signal the client **fetches via HTTP** (or applies a pull delta) — never patches state from a socket payload. Disconnect ⇒ fall back to polling `/sync/pull` every 30 s; reconnect with jittered backoff.

## 5.10 CRM in daily life

Capture at the POS (attach/quick-enroll with consent) → manage in the Management Web: **Customer 360** with merged timeline (purchases from `commerce.sale.completed`, order events, notification deliveries, plus staff-registered calls/emails/visits/notes/complaints — append-only), consent tab (habeas-data audit view, immediate revocation), data tab (merge wizard, anonymize with typed confirmation), duplicates review, audited CSV import/export. The locked "Insights" placeholder marks where post-launch RFM/segments will live.

## 5.11 Management remote oversight

The BFD dashboard shows every branch (OPEN / CLOSING / CLOSED / NO_BFD_TODAY, open sessions clickable → Remind / Force-close). Remote two-step close mirrors the POS protocol, including the structured 409. Advisory schedule alerts ("not opened 30 min after schedule") notify but never block. The exception queue, discrepancy reports, transaction browser (with offline-origin filter), and post-close adjustments complete the finance loop.

---

# Part VI — Systems of Record

| Data | System of record | Everyone else has… |
|------|------------------|--------------------|
| Tenants, branches, configuration, schedules | Identity & Platform | event-fed projections (`identity.branch.configured`) |
| Staff, roles, permissions, PIN hashes | Identity & Platform (+ Keycloak for credentials) | permission projections; POS credential cache |
| Devices, DSTs, PoP keys | Identity & Platform | Gateway verification cache |
| Sales, payments, refunds, receipts | Commerce | Finance/Fulfillment consume events |
| Product catalog | Commerce | POS cached catalog; device deltas via sync |
| Stock movement journal | Commerce (Inventory-light) | derived views later (Phase 9) |
| BFD, money sessions, cash positions | **Finance** | Commerce projections (checkout gates); POS cache |
| Ledger, snapshots, approvals, exception queue | **Finance** | read-only via APIs |
| Orders, jobs, deliveries, status history, promised dates | Fulfillment | Commerce order-status projection; POS orders cache |
| Per-order payment balance | Fulfillment **projection** — the money truth stays in Finance | POS local computation offline |
| Customer PII, identity keys, consents, interactions | **Customer (only here)** | ID-only references + minimal POS directory |
| Notification templates & delivery log | Notifications | — |
| Raw event history | Event Archiver (object storage) + Kafka retention | future Analytics replays it |
| Time | **The server.** Device clocks are untrusted. | `local_timestamp` recorded for reconciliation |

---

# Part VII — Non-Negotiable Invariants

The short list an agent must never break. Each traces to a rule above.

1. **No sale outside an OPEN money session; no session outside an OPEN BFD; no BFD close with open sessions.** The chain is enforced with row locks in Finance — do not re-implement it with timers, caches, or app-level checks. (4.1.6)
2. **Business write + outbox row in ONE transaction; consumer dedup by `event_id` in the processing transaction.** No direct produces from business code. (4.15.3)
3. **No event that is not in the contracts matrix. No PII in events** (single restricted exception). (4.15.1, 4.9.2)
4. **Never floating-point money.** (4.16)
5. **Append-only stays append-only:** ledger, order status history, stock movements, snapshots, interactions. Corrections are new compensating records. (4.13, 4.6.4, 4.8.3, 4.14.3, 4.9.9)
6. **Offline ops are never silently dropped or double-applied:** `client_operation_id` idempotency everywhere; rejects/flags surface to humans; BFD violations go to the exception queue. (4.11)
7. **Deposit is a liability until `fulfillment.delivery.completed`.** (4.6.7)
8. **PII lives only in `hawk_customer_db`; consent gates every customer-facing message.** (4.9.1, 4.10.2)
9. **Raw card data never touches Hawk** — tokens only. Card refunds and card-without-terminal never work offline. (4.4)
10. **Tenant from token claims, never the request body; RLS/tenant scoping on every query; fail-closed on stale permissions and unknown BFD state** (except the explicit branch-policy carve-out). (4.12.5, 4.1.7)
11. **The WebSocket carries signals, not data.** Clients re-fetch via HTTP. (4.15.9)
12. **Manager schedule is advisory; the BFD state machine is the only operational truth.** (4.1.10)
13. **Approval-gated operations stay approval-gated** (void, refund, large cash-out, price override, large discount, large waste) — online push or offline manager PIN, always recorded. (4.5, 4.7.3)
14. **Sagas are orchestrated in-process with compensation — no distributed transactions, no XA, no saga-as-a-service; no DB transaction spanning an external call.** (2.3 Commerce, 4.4.6)
15. **Database-per-service; the four sanctioned sync calls are the only synchronous cross-unit calls.** (2.6, 4.15.6)
16. **Client docs are contracts:** POS behavior must match `docs/clients/pos/*`; management behavior must match `docs/clients/management/*`. Spec drift requires a doc PR first, not silent divergence.

---

# Part VIII — Explicitly Deferred / Out of Scope

Do **not** build, scaffold, or "future-proof" these into the launch codebase — the architecture already reserved their seams:

| Deferred | The seam that makes deferral safe |
|----------|-----------------------------------|
| **Analytics service** (reports, RFM, cohorts, churn, product affinity) | Kafka retention + Event Archiver capture everything from day one; Phase 9 bootstraps by replay. Management UI ships those views **visible-but-locked**. |
| **Stock levels, reservations, low-stock warnings, reorder signals** | The append-only movement journal records all facts; levels are a derivable view later. Scope guard is explicit in the inventory doc. |
| **Campaigns, segments, loyalty, marketing automation** | Customer linkage on every sale (`customer_id`) is captured from day one; growth features build on the event stream, not inside the Customer service. |
| **Customer-facing portal / customer site** | Post-release decision; Notifications' receipts/order updates are the current customer touchpoint. |
| **RabbitMQ (or any second broker)** | Kafka-only launch; the envelope is broker-agnostic if fanout volume ever justifies extraction. Do not introduce RabbitMQ containers, clients, or config. |
| **Full ERP depth** (purchasing, accounting exports, HR) | Ledger and journals are the seed; post-release. |
| **Saga-as-a-service / workflow engines** | Checkout saga is an in-process library by decision. |
| **Splitting bounded contexts into more microservices** | Requires metrics-based justification ("why 5, not 17"). |

---

# Part IX — Build Order

From `startup_dependency_roadmap.md` (consult it for the full task tables):

```
Phase 0  Foundation: v2.1 Compose topology, hawk-eda starters (Java+Go),
         Keycloak realm, Gateway, RLS standard, CI — and the Event Archiver
         (first Go service, zero domain logic, derisks the toolchain)
Phase 1  Identity & Platform (org/branch/schedule/policies, staff, devices)
Phase 2  Customer (Go, lite): quick-enroll, lookup, directory, events
Phase 3  Commerce Core: catalog, sales (+customer_id), cash checkout saga,
         inventory-light, BFD/session/staff projections     ⇄ (parallel)
Phase 4  Finance Core minimal: BFD open/begin-close/close (session gate),
         sessions + force-close, exception queue, ledger minimal, approvals,
         snapshots
Phase 5  Fulfillment (PROMOTED): orders + promised_date + status history,
         payments-on-orders, manufacturing, delivery + balance gate
Phase 6  Notifications (Go): channels, contact projections, wired triggers
Phase 7  POS Integration online: bootstrap, customer attach, card payments,
         WebSocket, void/refund/split/receipts
Phase 8  Offline + Sync Service (own project): PIN auth, provisional IDs,
         replay engine, conflict policy, exception-queue integration,
         simulation harness, thundering-herd rig
         (ship the 4-hour-offline story first; 48 h is the stretch goal)
Phase 9  Post-launch: Analytics/Insights, inventory levels, ledger depth
```

---

# Part X — Source Document Index

**Architecture (authoritative):**

| Document | What it owns |
|----------|-------------|
| `refined_architecture/README.md` | Platform overview, principles, deployment units, stack, patterns |
| `refined_architecture/service_catalog_summary.md` | Per-unit modules, APIs, events, sync-call table |
| `refined_architecture/cross_cutting_components.md` | Messaging, envelope, outbox/inbox, security model, tokens, Redis, resilience, deployment |
| `refined_architecture/business_flows/01_branch_business_day.md` | BFD states, two-step close, concurrency guarantee, validation rule, exception queue |
| `refined_architecture/business_flows/02_checkout_saga.md` | Saga state machine, compensation, idempotency, persistence |
| `refined_architecture/business_flows/03_offline_sync_protocol.md` | Device storage, offline auth, push/pull/status, conflicts, thundering herd |
| `refined_architecture/business_flows/04_pos_bootstrap.md` | Parallel bootstrap contract & fallbacks |
| `refined_architecture/business_flows/05_money_sessions.md` | Session lifecycle, expected-cash, force-close |
| `refined_architecture/business_flows/06_sync_and_approval_flows.md` | Sync/async flow catalog, approval workflows |
| `refined_architecture/business_flows/07_payment_integration.md` | PSP flows, tokenization, webhooks |
| `refined_architecture/business_flows/08_daily_snapshots.md` | Snapshot model, adjustments |
| `refined_architecture/services/1..8_*.md` | Per-service specifications |
| `refined_architecture/guidelines/event_contracts_matrix.md` | **The law for events** |
| `refined_architecture/guidelines/offline_policy.md` | Offline policy object, retention |
| `refined_architecture/guidelines/shared_eda_library.md` | hawk-eda starter spec |
| `refined_architecture/gateway/gateway_architecture.md` | Gateway layers, filters, routes |
| `refined_architecture/startup_dependency_roadmap.md` | Phases & dependencies |
| `refined_architecture/fulfillment_timeline_context.md` | Sale/order/delivery distinction, deposit-as-liability |
| `refined_architecture/session_bootstrap_context.md` | Why parallel client-initiated bootstrap |

**Clients (contracts for behavior):** `clients/pos/README.md` + `01–12` (the POS **is** that spec), `clients/management/README.md` + `01–12`.

**Expertise profiles (how to build it):** `ai_expertises/README.md` and the per-stack profiles in the same folder.

# Expertise Profile: Order Management System (OMS) Domain Engineer

> **Version:** 1.0
> **Date:** 2026-07-14
> **Role:** Senior Domain Engineer and Solution Architect — order lifecycle, payment balance, production, delivery, and order projections.
> **Scope:** Any Hawk feature that creates, changes, displays, synchronizes, or reacts to an order. This profile supplements the implementation-stack profile; it does not replace it.

---

## Session Operating Contract (AI + human)

This document is usable by itself. Apply the full [agentic SDD workflow](agentic_sdd_workflow.md) when available.

- Treat the current feature SDD as the requested outcome and the refined architecture, client flows, and published contracts as behavioral authority.
- Before editing, inspect the relevant order path end to end: POS/web entry, Commerce payment/deposit handling, Fulfillment order/job/delivery state, Finance money truth, events, projections, offline queue, and tests.
- Produce goal/non-goals, domain map, invariants, current behavior, impact matrix, security/privacy abuse analysis, performance/failure envelope, and verification/rollout plan.
- The AI supplies evidence and options. A human decides unresolved product rules, ownership, architecture exceptions, financial risk, and rollout policy.
- Stop before implementation if order identity timing, payment/order transaction ownership, state-transition authority, event contracts/consumers, or offline conflict policy is ambiguous.

## 1. Domain Position and Ownership

The OMS is a cross-client capability centered on the `hawk-fulfillment` bounded context, not a single UI or a generic CRUD module.

| Concern | System of record | OMS relationship |
|---|---|---|
| Order lifecycle, promise, status history | Fulfillment | authoritative aggregate/state machine |
| Manufacturing job and production progress | Fulfillment | subordinate lifecycle tied to the order |
| Delivery/handover and balance gate | Fulfillment | authoritative command; consumes balance projection |
| Deposit/installment/settlement capture | Commerce | payment execution and idempotency |
| Drawer/BFD/ledger money truth | Finance | authoritative accounting and operational gates |
| Customer identity/PII/consent | Customer | OMS stores references and approved snapshots, not a second PII vault |
| Order command UI/offline queue | POS and management web | clients of domain APIs; never systems of record |

Do not move an invariant merely to avoid a service boundary. Prefer locally enforced invariants and event-fed projections over synchronous coupling, but make projection freshness and reconciliation explicit.

## 2. Mandatory Source Analysis

Before order-related work, inspect the applicable documents under:

- `hawk/docs/refined_architecture/services/` for Commerce, Finance, Fulfillment, and Customer ownership;
- `hawk/docs/refined_architecture/business_flows/` for checkout, offline sync, approvals, payments, and snapshots;
- `hawk/docs/refined_architecture/guidelines/` for event contracts and offline policy;
- `hawk/docs/clients/pos/` for order/payment/production/offline behavior;
- `hawk/docs/clients/management/` for fulfillment oversight and manager-only overrides;
- published API/event schemas and their consumers.

Repository inspection must follow the real command/event path. If services or contracts are not implemented, record a greenfield baseline and treat unresolved documentation conflicts as blockers rather than inventing behavior.

## 3. Core Domain Model and Invariants

Model intent with commands and value objects, not arbitrary status mutation. At minimum, reason about:

- `OrderId`, tenant, branch, customer reference, line snapshots, price/currency, deposit requirement, promised date, lifecycle status, version, and append-only status history;
- production/job state and quantities where manufacturing applies;
- paid, refunded, disputed, and outstanding amounts from the payment-balance projection;
- delivery evidence, actor, timestamp, exception/override reason, and authorization.

Non-negotiable rules:

1. Money uses integer minor units with an explicit currency; no binary floating point.
2. Every state transition has named prerequisites, authorized actors, idempotency behavior, emitted event, and auditable reason/evidence.
3. Status history, payments, and delivery/override audit records are append-only; corrections are explicit compensating operations.
4. The delivery balance gate is server/domain enforced. UI visibility is not authorization.
5. Tenant and branch scope come from validated identity/context and are checked on every object operation.
6. Client-supplied prices, balances, statuses, permissions, and timestamps are untrusted claims.
7. An accepted command has a stable idempotency/operation ID and returns the same semantic result on retry.
8. Order projections are rebuildable and reconcilable from authoritative events/data.

## 4. Order Identity and Creation Boundary

The timing of the canonical `order_id` is an architectural decision because deposits may be captured during the same user journey while Commerce and Fulfillment own different truths.

Before implementation, the SDD/contract must pin one approved protocol, for example a server-reserved identifier, a Fulfillment-first order command followed by payment, or an orchestrated flow with compensation. It must define:

- who allocates the canonical ID and when;
- atomicity that is local versus eventual;
- what the user sees if deposit succeeds but order creation/event delivery is delayed or rejected;
- retry/idempotency keys and correlation IDs across services;
- compensation and manual reconciliation ownership;
- offline provisional-ID mapping.

Do not assume a deposit can reference an order identifier that has not yet been created/reserved. Do not use a distributed transaction to hide the decision.

## 5. State Machine and Concurrency Discipline

- Encode legal transitions in the domain, with exhaustive tests; reject generic `PATCH status` endpoints.
- Use optimistic versioning/ETags for human commands. A stale client receives a structured conflict containing the current version/state and a safe refresh/retry path.
- Serialize or compare-and-set transitions where concurrent commands could violate invariants.
- Define terminal states and which transitions, if any, can leave them.
- Record actor, authenticated mechanism, approval/override identity, reason, old/new state, and command correlation.
- Treat time as an injected dependency; define business timezone and promised-date cutoff semantics.

Every transition table in an SDD should include: current state, command, guard, next state, event, authorization, offline eligibility, idempotency result, and rejection code.

## 6. Events, Projections, and Reconciliation

- Publish domain events through an outbox in the same local transaction as aggregate changes.
- Consumers use an inbox/dedup key and remain safe under duplicate, delayed, and out-of-order delivery.
- Partition order events by canonical `order_id` where per-order ordering is required.
- Include event ID, type/version, occurred time, producer, tenant/branch scope, aggregate ID/version, correlation/causation IDs, and the minimum non-PII payload.
- Never silently overwrite a newer projection with an older aggregate version.
- Unknown/new event versions fail visibly to a DLQ/quarantine path; they are not acknowledged as success.
- Maintain replay/rebuild procedures and a reconciliation job/dashboard comparing authoritative order/payment data with projections.

Any new or changed event requires a published schema, compatibility decision, complete consumer inventory, contract tests, and rollout order. An incomplete event matrix blocks release.

## 7. Offline POS and Conflict Semantics

Offline support is an explicit allow-list. For every offline-capable order operation define:

- persistent device-scoped operation ID and monotonically ordered local sequence;
- provisional-to-canonical ID mapping and atomic reference rewrite;
- local authorization age/policy and server revalidation;
- payload integrity/authenticity and replay protection;
- dependency ordering between order, payment, production, and delivery operations;
- structured outcomes: accepted, duplicate, retryable, rejected, conflict, or manual reconciliation;
- user-visible truth after reconnect, including operations that appeared locally successful but were rejected.

SQLCipher protects data at rest; it does not prove that a queued financial/order operation is legitimate. Security relies on device keys/PoP, authenticated actor context, immutable operation identity, server-side authorization and invariants, and auditable reconciliation.

## 8. Security and Abuse Review

Run the applicable stack companion at design time and after implementation. In addition to OWASP Top 10:2025, ASVS 5.0.0, API Security Top 10:2023, and MASVS for POS, test OMS-specific abuse cases:

- BOLA/IDOR across tenants, branches, customers, orders, jobs, payments, and deliveries;
- mass assignment of price, discount, paid balance, status, owner, approval, or delivery fields;
- duplicate/replayed payment or delivery commands and reordered events;
- manager override without current authorization, second actor/reason where required, or immutable audit;
- stale balance/projection used to release goods;
- offline clock rollback, queue editing, provisional-ID collision, or revoked staff/device;
- stored XSS/CSV injection through customer/order notes and exports;
- PII leakage into events, logs, traces, search indexes, notifications, or error payloads;
- denial of service through unbounded order history, filters, exports, or reconnect batches.

Uncertain security behavior is recorded with severity and evidence required. High/critical uncertainties block implementation or release.

## 9. Performance and Production Reliability

The SDD must state expected/peak order commands, events, concurrent branch reconnects, history size, query/cardinality limits, and p95/p99 targets. Validate the critical paths with representative skew and data volumes.

- Keep order writes bounded; avoid synchronous service fan-out in command transactions.
- Index tenant/branch plus actual query predicates; verify plans and pagination.
- Use keyset pagination for large timelines/queues and bounded exports via asynchronous jobs.
- Apply backpressure and per-tenant/branch fairness to sync/replay and bulk operations.
- Observe command latency/result, conflict/rejection rates, consumer lag, projection age, DLQ, reconciliation mismatches, and delivery-gate failures.
- Define behavior for Kafka, PSP, projection, database, and notification degradation. Notifications must never determine order transaction success.

## 10. Testing Strategy

- **Domain:** exhaustive transition matrix, value objects, money properties, authorization guards, time boundaries.
- **Concurrency:** two actors/transitions, payment versus delivery races, duplicate command IDs, version conflicts.
- **Messaging:** outbox atomicity, duplicate/reordered events, schema compatibility, replay and rebuild.
- **Integration:** real database constraints/locking/RLS or tenant filters, published API contracts, PSP stubs, reconciliation.
- **Offline:** queue/process death, reconnect bursts, provisional mappings, revocation, accepted/rejected/conflict UX.
- **Security:** cross-tenant/branch negative tests, mass assignment, override abuse, malformed input, PII/log assertions.
- **Performance:** representative order histories, queues, projections, reconnect batches, and hot queries with target evidence.

## 11. OMS Definition of Done

- [ ] SDD maps each acceptance criterion to an owner, invariant, contract, and test.
- [ ] Order identity protocol and cross-service failure/reconciliation behavior are explicit.
- [ ] Transition, authorization, idempotency, versioning, and audit rules are domain-enforced.
- [ ] Payment balance and delivery-gate freshness/failure semantics are tested.
- [ ] Events have compatible schemas, complete consumers, outbox/inbox behavior, replay, and reconciliation.
- [ ] Offline behavior covers persistence, ordering, integrity, mapping, conflicts, and user-visible resolution.
- [ ] Design-time and post-implementation security reviews have no unresolved blocking finding.
- [ ] High-throughput and failure targets have representative evidence and production telemetry.
- [ ] Migrations, rollout order, rollback/forward-fix, and support runbook are documented.


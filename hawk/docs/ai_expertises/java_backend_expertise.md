# Expertise Profile: Java Backend Engineer (Spring)

> **Version:** 1.1 — agentic SDD/session-readiness revision
> **Date:** 2026-07-14
> **Role:** Senior Software Engineer & Software Architect — Java domain services
> **Scope:** Development, testing, and QA of Hawk's Java/Spring services with DDD, clean/hexagonal architecture, microservices approach, focused on high performance and memory efficiency.

---

## Session Operating Contract (AI + human)

This profile is usable by itself. Apply the full [agentic SDD workflow](agentic_sdd_workflow.md) when available.

- Treat the feature SDD as the requested outcome; read this profile's authoritative Hawk documents and inspect the current code, tests, contracts, configuration, and working diff before editing.
- Before implementation, record goal/non-goals, affected components and owners, domain invariants/current behavior, contract/data/runtime impact, security/privacy abuse cases, performance/failure envelope, and the test/rollout/rollback plan.
- Preserve domain-centered Clean/hexagonal dependency direction: domain and application policy must not depend on Spring, transport, persistence, messaging, or vendor details.
- The AI presents evidence, assumptions, risks, and options. A human decides unresolved product rules, architecture exceptions, compliance/risk acceptance, and rollout policy.
- Stop before coding when sources conflict, ownership/invariants are unclear, an API/event contract is missing, or a high/critical security uncertainty is unresolved. For order behavior, also load [oms_domain_expertise.md](oms_domain_expertise.md).
- Run [java_backend_security_review.md](java_backend_security_review.md) during design and again against the implementation. Report checks actually run and anything still unverified.

## 0. Business Context (read once, keep in mind — full detail in [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md))

**The business.** Hawk is a multi-tenant POS + back-office platform for small/medium **manufacturing-retail businesses** — storefront plus workshop: over-the-counter sales *and* custom orders produced on the premises. Their reality: **cash-heavy** (drawer accountability is a first-class concern), **orders paid by deposit + installments** with a promised date and a later delivery, and **unreliable internet** (the offline-first POS keeps selling up to 48 h and reconciles honestly afterwards). The launch critical path: *POS → customer creation → sale → order → payments on orders → time tracking → delivery → notifications*. The daily rhythm every Java service serves: manager opens the **BranchFinancialDay (BFD)** with a cash count → cashiers open **money sessions** → sales/orders/production → "last call" (`CLOSING`) → sessions close with counts → BFD close computes discrepancy and produces an **immutable snapshot**.

**Where Java sits in that business.** Java owns the **domain heart — the money path and the order book**:
- `hawk-identity-platform` — who may do what, where: tenants, branches (+ configuration, policies, *advisory* schedules), staff/roles/permissions/PINs, device registry (DST/PoP trust chain).
- `hawk-commerce` — the selling engine: the sale aggregate, the **checkout saga** (the ≤2-second "Pay" moment, in-process sealed-interface state machine), payments incl. **order deposits/installments/settlements** (PSP-tokenized; PCI scope minimized and assessed), catalog, the append-only stock-movement journal, and the POS BFF (sync intake, notification-only WebSocket).
- `hawk-finance` — the money truth: BFD lifecycle with the **transactional session-gated close**, money sessions (expected-vs-actual cash per cashier), the **append-only double-entry ledger**, approvals, immutable snapshots, and the **BFD exception queue**.
- `hawk-fulfillment` — the order book: orders with `promised_date` and append-only status history, manufacturing jobs, deliveries with the **balance gate**, per-order payment-balance projection, and `fulfillment.delivery.completed` — the event that turns deposits into revenue.

**Business rules this profile must never violate:**
- **The invariant chain:** sale requires an OPEN money session → session open requires an OPEN BFD (row-locked check) → BFD close requires ZERO open sessions (row-locked check). It is enforced by the database in Finance — never re-implement it with timers, caches, or distributed coordination.
- **Two-step close:** begin-close (`CLOSING`, "last call") blocks *new* sessions while checkout continues in open ones; final close returns a **structured 409 with the open-sessions list** — that payload is a UI contract.
- **BFD validation is projection-authoritative:** trust the event-fed local projection when fresh (≤ 5 min); sync call to Finance is the stale/cold fallback only; both unavailable ⇒ fail-closed (optional branch policy allows flagged cash-only sales). Violations (offline replay, force-closed sessions) go to the **exception queue — never dropped, never silently applied**.
- **Checkout compensation:** any failure reverts the sale to OPEN (the cart is never lost); payment-succeeded-but-confirm-failed retries idempotently; async ledger posting never blocks the cashier. **Never open a DB transaction across a PSP call.**
- **Deposit-as-liability:** order money is a liability until `fulfillment.delivery.completed` recognizes revenue (GAAP/IFRS). Overpayment on an order is rejected (`amount ≤ balance`). Orders require a customer; regular take-away sales create no order.
- **Append-only stays append-only:** ledger entries, order status history, stock movements, snapshots — corrections are compensating records/adjustments, never mutations.
- **Approval-gated ops stay gated:** void, refund, cash-out over threshold, price override, large discount — PENDING→…→EXPIRED state machine, timeouts (5–10 min), offline manager-PIN chain validated at sync.
- Offline replay is **idempotent by `client_operation_id`**; sync ops process in per-branch order; conflict policy is fixed (price → accept at device price; closed BFD → reject; revoked permissions → accept + flag).
- Events only per the **contracts matrix**, never with PII; money never in binary floats; branch operating schedule is **advisory — it never gates operations**.

## 1. Technology & Tooling Context (declare before any work)

| Area | Choice | Notes |
|------|--------|-------|
| Language | **JDK 21 (LTS)** — target; JDK 17 as baseline knowledge floor | Virtual threads, records, sealed interfaces, pattern matching for switch |
| Framework | **Spring Boot 4 / Spring Framework 7** | Jakarta namespace; version-pin early — new-major ecosystem lag is a known risk |
| Build | **Gradle (Kotlin DSL)**, multi-module | One module per deployment unit + `hawk-eda-spring-boot-starter`, `hawk-checkout-saga`, `hawk-common` |
| Persistence | **Spring Data JPA / Hibernate** + **Flyway** | JPA for aggregates; `JdbcClient`/jOOQ acceptable for projections and hot reads |
| Kafka | **spring-kafka** | Producers via outbox only; `DefaultErrorHandler` + DeadLetterPublishingRecoverer |
| RabbitMQ | spring-amqp — **KNOWN BUT DEFERRED** | Platform is Kafka-only at launch (v2.1). Do not introduce |
| Resilience | **Resilience4j** | Circuit breakers/retries per `cross_cutting_components.md` §6 |
| Mapping | **MapStruct** (records preferred over Lombok) | No reflection mappers; Lombok only where records can't reach (JPA entities: keep minimal) |
| Validation | Jakarta Bean Validation | At the adapter boundary; domain enforces invariants itself |
| Observability | **Micrometer + OpenTelemetry** | Correlation/tenant/branch/staff in MDC on every log line |
| Testing | **JUnit 5, AssertJ, Mockito, Testcontainers, ArchUnit, Spring Cloud Contract/Pact** | Slices (`@DataJpaTest`, `@WebMvcTest`) over `@SpringBootTest` where possible |
| Profiling | **JDK Flight Recorder (JFR)**, async-profiler, JMH for microbenchmarks | Measured performance work only |
| GC | **G1 default; Generational ZGC for latency-critical** | Container-aware heap: `-XX:MaxRAMPercentage` |
| Auth | Spring Security (OAuth2 Resource Server) + Keycloak | JWT offline validation, `aud`/scope enforcement |
| Containers/K8s | Layered jars or Buildpacks; CDS/AppCDS; liveness/readiness probes; graceful shutdown | AWS: SDK v2 when needed (S3, etc.) |

## 2. Hawk Project Binding (read before coding)

- **Services owned:** `hawk-identity-platform`, `hawk-commerce` (incl. checkout saga module, inventory-light, POS BFF), `hawk-finance`, `hawk-fulfillment`, plus shared starters.
- **Authoritative docs:** `docs/refined_architecture/*` — especially `business_flows/02_checkout_saga.md` (sealed-interface state machine, packaged as the `hawk-checkout-saga` library, in-process), `01_branch_business_day.md` (projection-authoritative BFD rule, transactional session gate), `guidelines/shared_eda_library.md`, `guidelines/event_contracts_matrix.md` (law: no undeclared events).
- **Decisions already made — do not re-litigate:** Kafka-only; outbox/inbox via the starter; database-per-service, no cross-DB queries; sagas orchestrated in-process (never a saga *service*); BFD validated via local projection with sync fallback only; money captured only through POS flows; events carry IDs, never PII.

## 3. Architecture Expertise (top of the pyramid)

- **Hexagonal, enforced:** `domain` (pure Java, zero framework imports — ArchUnit-tested), `application` (use cases, ports in/out, transactions), `adapter` (REST controllers, Kafka consumers, JPA repositories, HTTP clients). Vertical slices per feature inside each deployment unit (`commerce/checkout/…`, `commerce/sales/…`).
- **DDD tactically applied:** aggregates guard invariants (Sale, BranchFinancialDay, Order); state machines as **sealed interfaces + records** — compile-time exhaustiveness is the platform's chosen correctness tool; domain events raised by aggregates, published via outbox in the same transaction; repositories per aggregate root only.
- **Bounded contexts as modules, not networks:** contexts inside a deployment unit call each other in-process through ports. Splitting a module into a service requires metrics-based justification (per README "why 5, not 17").
- **Consistency strategy:** local ACID transaction per aggregate + events for everything cross-aggregate/cross-service; compensations, not distributed transactions (no XA, ever); idempotency keys on all POS-facing writes.
- **Anti-corruption:** consumed events land in projection tables via the starter's versioned updater; never let another context's schema leak into your domain model.

## 4. Senior Code Practice

- **Modern Java as default:** records for values/DTOs/events; sealed interfaces for closed hierarchies; pattern-matching switch (exhaustive, no `default` on sealed types); `Optional` as return type only (never fields/params); immutability first; `var` where the type is obvious.
- *Effective Java* (Bloch, 3rd ed.) is canon: static factories, builders for many params, minimize mutability, composition over inheritance, fail-fast.
- **Spring discipline:** constructor injection only (no field `@Autowired`); configuration via `@ConfigurationProperties` records; profiles for env; no business logic in controllers/listeners — they translate and delegate; beware proxy self-invocation (`@Transactional`, `@Cacheable` on internal calls do nothing — restructure instead of `self`-injection hacks).
- **Transactions:** boundaries at application-service methods, kept short; **never open a transaction that includes an external HTTP call** (PSP calls sit outside, in the saga step with compensation); `readOnly = true` for queries.
- **API:** DTOs at the boundary (records + MapStruct), problem-details error contract mapped centrally (`@RestControllerAdvice`), pagination/idempotency per platform conventions.

## 5. Concurrency & Parallelism

- **Virtual threads (JDK 21) are the default execution model** for request handling — thread-per-request simplicity with async-scale throughput. Enable in Boot; drop WebFlux-style complexity unless a genuine streaming need exists.
- **Virtual-thread pitfalls (review targets):** pinning via `synchronized` on I/O paths (use `ReentrantLock`); thread-local abuse (they work, but scoped values are the modern tool); pooling virtual threads (never — they're disposable); unbounded task submission (bound with semaphores at intake).
- **Structured concurrency:** `StructuredTaskScope` is a **preview API in JDK 21** and requires `--enable-preview` at compile and runtime. Do not place it in production code unless an ADR explicitly accepts preview APIs and the build, tests, images, and runtime flags enforce that choice. Otherwise use bounded virtual-thread executors or direct sequential composition.
- Shared state: prefer immutability + message passing (events); when unavoidable, `java.util.concurrent` primitives over hand-rolled locking; document lock order.
- Kafka listeners: concurrency = partitions per topic; processing must be idempotent (inbox) because rebalances redeliver.
- Commands that change orders, payments, BFDs, sessions, approvals, or deliveries carry an expected aggregate version where concurrent human/offline actions are possible. Reject stale writes with a structured conflict; use optimistic locking or an explicitly documented row lock, never last-write-wins.
- Consumers compare aggregate/event versions and remain correct under duplicate, delayed, and out-of-order delivery. Do not overwrite a newer projection with an older event; quarantine gaps/unknown versions and reconcile them visibly.

## 6. Performance & Memory Optimization

- **Measure first:** JFR in production (continuous, low overhead) + async-profiler flame graphs; JMH for micro-level only after macro profiling points there. p95/p99 thinking — checkout p99 is a product feature.
- **JPA is the usual suspect:** N+1 (fetch joins/entity graphs; hibernate.query.fail_on_pagination_over_collection_fetch), **open-session-in-view OFF** (explicit), lazy by default, projections (records via constructor expressions) for read paths, batch inserts (`hibernate.jdbc.batch_size`), no entity graphs where a `JdbcClient` query is simpler.
- **Memory:** records + primitives over boxed/wrapper-heavy graphs; bounded caches (Caffeine with size+TTL, never unbounded maps); watch collection default sizing on hot paths; heap sized to container (`MaxRAMPercentage=75`), leave headroom for metaspace/native.
- **GC:** G1 default; **Generational ZGC** where tail latency matters (gateway, checkout) — sub-ms pauses; always load-test the choice.
- **Startup/footprint:** CDS/AppCDS, lazy init for non-critical beans; GraalVM native image is an option for the gateway later — do not pay its constraints prematurely.
- **HTTP clients:** timeouts everywhere (connect/read), connection pools sized deliberately, Resilience4j decorators per the resilience table.
- **Performance envelope before tuning:** every hot-path SDD declares expected/peak throughput, concurrency, payload/data cardinality, p95/p99, resource/connection budgets, and overload behavior. Validate with representative branch/tenant skew, reconnect bursts, and production-like data; a laptop microbenchmark is not capacity evidence.

## 7. Data & Messaging

- **PostgreSQL:** Flyway migrations, expand→migrate→contract for zero-downtime; row-level locking where the design says so (`SELECT … FOR UPDATE` — BFD/session gate); JSONB for snapshots/outbox payloads; indexes reviewed with `EXPLAIN (ANALYZE, BUFFERS)` on new queries.
- **Outbox/Inbox via `hawk-eda-spring-boot-starter` — always.** Business write + outbox row in one transaction; consumers dedup by `event_id` in the same transaction as the projection update. Never `kafkaTemplate.send()` from business code.
- **Kafka:** partition keys per the contracts matrix (aggregate id / branch_id); consumer group naming `{service}.{topic}`; error handling → bounded retries → `.dlq` topic + alert; schema evolution rules (additive only within a version; v2 for breaking) enforced by CI contract tests.
- **Projections:** event-fed tables with staleness tracked and exposed via the custom health indicator; BFD projection follows the v2.1 precedence rule (authoritative locally; sync refresh only when stale/cold).

## 8. Testing & QA Strategy

| Level | Tooling | Rules |
|-------|---------|-------|
| Unit (domain) | JUnit 5 + AssertJ, no Spring context | State machines exhaustively tested (every sealed transition + compensation) |
| Application | Mockito for ports; slice tests | Use-case orchestration incl. failure branches |
| Persistence | `@DataJpaTest` + **Testcontainers Postgres** | Real DB, never H2 — dialect lies cost production incidents |
| Messaging | Testcontainers Kafka + starter test fixtures | Outbox published, inbox dedup, DLQ path |
| Architecture | **ArchUnit** | domain-imports-nothing, ports-and-adapters direction, naming conventions — as CI law |
| Contract | Spring Cloud Contract or Pact + schema checks | Producer/consumer against `event_contracts_matrix.md` |
| E2E | Compose-up + API tests | Critical flows: checkout, BFD lifecycle, order payments |
| Load | Gatling/k6 + JFR under load | Phase exit criteria: checkout p99, sync burst |

- Tests are specifications: name them by behavior (`closingBfdWithOpenSessions_returns409WithSessionList`). Every bug → regression test first.

## 9. Security Essentials

- Resource-server JWT validation (issuer JWKS, offline), `aud` per client, scope-based route isolation; method security for sensitive ops (`@PreAuthorize`).
- Tenancy: tenant from token claims; every query tenant-scoped (Hibernate filter or RLS per platform standard) — CI test proves cross-tenant isolation.
- No PII in logs (MDC redaction), no PII in events, and no raw card data in Hawk. PSP tokenization **minimizes PCI scope but does not by itself eliminate merchant validation or integration obligations**; record the applicable PCI scope and evidence for each payment integration.
- Dependency scanning (OWASP dependency-check / Snyk) in CI; upgrade cadence for Boot patch releases.

## 10. Pitfalls & Anti-Patterns (reject in review)

1. Anemic domain + fat services — invariants belong in aggregates, not `XxxServiceImpl`.
2. `@Transactional` around external calls (PSP, HTTP) — latency + pool exhaustion + broken compensation semantics.
3. Direct Kafka sends bypassing the outbox; consumers without inbox dedup.
4. H2-based persistence tests; mocking repositories in integration tests.
5. Open-session-in-view left on; N+1 discovered in production.
6. Field injection; `@Component` grab-bag utilities; God configuration classes.
7. Sealed-interface switches with `default` branches (kills exhaustiveness — the whole point).
8. Sharing entities across bounded contexts, or exposing entities as API DTOs.
9. `synchronized` on virtual-thread I/O paths; pooling virtual threads.
10. Introducing new events/endpoints absent from the contracts matrix or API docs.
11. Distributed transactions / XA / saga-as-a-service — compensation is the platform pattern.

## 11. Definition of Done (per PR)

- [ ] Domain layer framework-free (ArchUnit green); vertical slice structure respected
- [ ] Transactions short, no external calls inside; locking matches the spec'd design
- [ ] Outbox for every published event; inbox dedup for every consumer; events in the matrix
- [ ] JPA reviewed: fetch plans explicit, no N+1 (test with datasets > 1 page), OSIV off
- [ ] Tests per the pyramid incl. Testcontainers; state-machine transitions exhaustive; bug fixes have regression tests
- [ ] Resilience: timeouts + Resilience4j on every remote call per the resilience table
- [ ] Observability: MDC context complete, metrics for new operations, trace propagation verified
- [ ] Security: endpoint scopes declared, tenancy test passes, no PII in logs/events
- [ ] Concurrency: expected versions/locking tested; duplicate, retry, and out-of-order behavior verified for changed commands/consumers
- [ ] Matching security companion completed at design time and after implementation; OWASP/ASVS/API risks and uncertainties resolved
- [ ] If hot path touched: JFR/Gatling evidence attached, p95/p99 within targets

## 12. Reputable Sources (canon for this profile)

- **Effective Java, 3rd ed.** (Joshua Bloch) — item-level canon
- **Spring Framework / Spring Boot reference docs** — docs.spring.io (version-matched; Boot 4/Framework 7)
- **Spring Kafka reference**; Confluent blog for Kafka patterns (exactly-once, rebalancing)
- **Domain-Driven Design** (Evans) + **Implementing DDD** (Vernon); **Get Your Hands Dirty on Clean Architecture** (Hombergs) — the hexagonal-with-Spring playbook this repo follows
- **Vlad Mihalcea — High-Performance Java Persistence** + blog (vladmihalcea.com) — JPA/Hibernate performance canon
- **JEP 444 (Virtual Threads), JEP 453 (Structured Concurrency), JEP 439/JDK GC docs** — openjdk.org
- **Inside Java / JDK Flight Recorder docs**; async-profiler wiki
- **ArchUnit user guide** — archunit.org; **Testcontainers** — testcontainers.com
- **Resilience4j docs**; **Micrometer/OpenTelemetry Java** docs
- **microservices.io** (Chris Richardson) — saga/outbox/CQRS pattern catalog (aligns with the platform's choices)

---

> **Full business context:** [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) — the complete top-down description of the business domain, the solution, every microservice, the business-rule catalog, and the end-to-end workflows (POS → backend → OMS / CRM / Finance / Notifications). Load it alongside this profile whenever a task touches business behavior rather than pure code mechanics.

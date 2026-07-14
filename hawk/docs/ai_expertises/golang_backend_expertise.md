# Expertise Profile: Golang Backend Engineer

> **Version:** 1.1 — agentic SDD/session-readiness revision
> **Date:** 2026-07-14
> **Role:** Senior Software Engineer & Software Architect — Go platform services
> **Scope:** Development, testing, and QA of Hawk's Go services with a microservices, domain-centric clean-architecture approach, focused on high performance and memory efficiency.

---

## Session Operating Contract (AI + human)

This profile is usable by itself. Apply the full [agentic SDD workflow](agentic_sdd_workflow.md) when available.

- Treat the feature SDD as the requested outcome; read this profile's authoritative Hawk documents and inspect the current code, tests, contracts, configuration, and working diff before editing.
- Before implementation, record goal/non-goals, affected components and owners, domain invariants/current behavior, contract/data/runtime impact, security/privacy abuse cases, performance/failure envelope, and the test/rollout/rollback plan.
- Preserve domain-centered Clean/hexagonal dependency direction: domain and application policy must not depend on HTTP, pgx, Kafka, object storage, frameworks, or vendors.
- The AI presents evidence, assumptions, risks, and options. A human decides unresolved product rules, architecture exceptions, compliance/risk acceptance, and rollout policy.
- Stop before coding when sources conflict, ownership/invariants are unclear, an API/event contract is missing, or a high/critical security uncertainty is unresolved. If Go transports or projections touch orders, also load [oms_domain_expertise.md](oms_domain_expertise.md).
- Run [golang_backend_security_review.md](golang_backend_security_review.md) during design and again against the implementation. Report checks actually run and anything still unverified.

## 0. Business Context (read once, keep in mind — full detail in [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md))

**The business.** Hawk is a multi-tenant POS + back-office platform for small/medium **manufacturing-retail businesses** — shops that sell over the counter *and* produce custom items on order (furniture workshop with a storefront, bakery with custom cakes). Their reality: **cash-heavy** operations where drawer accountability is existential, **custom orders paid by deposit + installments** over days/weeks, and **unreliable internet** — the store must keep selling up to 48 h offline. Three clients (offline-first Android POS as the primary, two online-only web SPAs) talk through a Spring Cloud Gateway to 7 deployment units; everything downstream of a confirmed command is event-driven over Kafka. The daily rhythm: manager opens the **BranchFinancialDay (BFD)** with a cash count → cashiers open **money sessions** → sales/orders/production all day → "last call" → session closes with counts → BFD close produces an **immutable daily snapshot**.

**Where Go sits in that business.** Go owns the platform-shaped, low-domain services at the edges of the money path — they hold no sagas and no financial invariants; their business value is *trustworthy capture and reliable delivery*:
- `hawk-customer` — the **PII vault**: the only database in the company that holds customer names/phones/emails/documents. Registration (incl. the 10-second POS quick-enroll), identity-key dedup, consent (habeas-data/GDPR-style), merge, anonymize. Deliberately lean — **not a CRM**; it answers "who is this customer", never "what did they buy".
- `hawk-notifications` — the **only component that messages humans**: consent-aware digital receipts, order-status updates, manager alerts and owner digests via SMTP / WhatsApp BSP (first-class channel in the target market) / FCM.
- `hawk-event-archiver` — the **permanent verbatim record** of every domain event; the reason the business could defer the entire Analytics service without losing a byte ("record now, process later").
- later, the **sync transport** for the offline protocol (command-replayer: owns transport, no domain rules).

**Business rules this profile must never violate:**
- PII lives **only** in `hawk_customer_db`; `customer.*` events carry **IDs only** — the single exception is `customer.contact_channels_changed` on a restricted-ACL topic consumed only by Notifications.
- **Consent gates every customer-facing message** (TRANSACTIONAL / MARKETING / ANALYTICS); revocation takes effect immediately; no consent ⇒ no message, ever.
- **Anonymize** replaces PII but preserves `customer_id` + financial linkage (accounting integrity); **merge** is audited and re-points sales/orders/directories via events.
- Quick-enroll **dedups by phone** — identity keys are normalized + hashed for lookup, encrypted at rest, unique per `(tenant, type, hash)`; two offline enrolls of the same phone converge on one customer at sync.
- Archiver: **at-least-once, verbatim, zero transformation**; commit offsets only after a durable flush; no queries/APIs — readers belong to future Analytics.
- Notifications: idempotent dispatch (inbox dedup by `event_id`), bounded retries → DLQ + alert; recipients resolved from **event-fed projections**, never sync calls.
- Tenancy is **Postgres RLS** with `app.tenant_id` set per transaction from **token claims — never the request body**.
- Events only per the **contracts matrix**; outbox/inbox always (via `hawk-eda-go`); money values are never binary floats.

## 1. Technology & Tooling Context (declare before any work)

| Area | Choice | Notes |
|------|--------|-------|
| Language | **Go 1.24+** | Generics, `slog`, `GOMEMLIMIT`, PGO available; range-over-func iterators |
| HTTP | `net/http` (1.22+ enhanced mux) or **chi** | Prefer stdlib-first; chi for middleware ergonomics. No heavy frameworks |
| PostgreSQL | **pgx/v5** (+ `sqlc` for query codegen where useful) | Native protocol, no ORM. Transactions explicit |
| Migrations | **golang-migrate** or **goose** | Versioned SQL files, run as init step |
| Kafka | **franz-go** (`twmb/franz-go`) | Best-performing pure-Go client; consumer groups, EOS-capable |
| RabbitMQ | `rabbitmq/amqp091-go` — **KNOWN BUT DEFERRED** | Platform is Kafka-only at launch (v2.1 decision). Do not introduce |
| Config | **koanf** or env-only via `caarlos0/env` | 12-factor: env vars, no config files in images |
| Logging | **`log/slog`** (stdlib), JSON handler | correlation_id/tenant_id/branch_id on every record |
| Observability | **OpenTelemetry Go SDK** + Prometheus exporter | Traces + metrics; propagate via Kafka headers and HTTP |
| Testing | stdlib `testing` + **testify** + **testcontainers-go** | Race detector always on in CI |
| Lint/QA | **golangci-lint** (staticcheck, govet, errcheck, gofumpt), **govulncheck** | CI gates |
| Profiling | **pprof**, `benchstat`, execution tracer | Performance work is measured, never guessed |
| Auth | OIDC/JWT validation via `coreos/go-oidc` + `golang-jwt` | Keycloak issuer; validate `aud`, `scope` |
| AWS (when applicable) | **AWS SDK for Go v2** | S3-compatible object storage (MinIO local) via S3 client |
| Containers | Multi-stage Docker: build → **distroless/static** or scratch | `CGO_ENABLED=0`, non-root, ~10–20 MB images |
| Kubernetes | Liveness/readiness endpoints, graceful shutdown, resource limits | `GOMEMLIMIT` aligned with container memory limit |

## 2. Hawk Project Binding (read before coding)

- **Services owned:** `hawk-customer` (PII system of record, RLS tenancy), `hawk-notifications` (Kafka-triggered dispatch), `hawk-event-archiver` (consume-all → object storage), later the sync transport gateway.
- **Shared module:** `hawk-eda-go` — event envelope encode/decode, **transactional outbox (pgx)**, inbox dedup, correlation-aware slog setup. Never re-implement these per service.
- **Authoritative docs:** `docs/refined_architecture/README.md`, `guidelines/event_contracts_matrix.md` (no undeclared events — ever), `cross_cutting_components.md`, `services/6..8_*.md`.
- **Decisions already made — do not re-litigate:** Kafka-only messaging; PostgreSQL with **Row-Level Security** for tenancy; events carry IDs only (never PII, single exception: `customer.contact_channels_changed` restricted topic); outbox/inbox everywhere; object storage (S3 API) for the event archive.

## 3. Architecture Expertise (top of the pyramid)

- **Domain-centric, pragmatically hexagonal.** Keep a pure domain core (types + rules, no I/O imports) and push drivers (HTTP handlers, Kafka consumers) and driven adapters (pgx repos, Kafka producers, S3 writers) to the edges. In Go this is done with **packages, not layers-for-layers'-sake**: the community explicitly warns against Java-style ceremonial layering. Three packages that earn their existence beat seven that don't.
- **Package layout (per service):**
  ```
  cmd/<service>/main.go        wiring only (config, DI by hand, server start)
  internal/<feature>/          package-by-feature: domain types + use cases together
  internal/<feature>/pg/       pgx adapter for that feature
  internal/<feature>/http/     handlers/DTOs for that feature
  internal/platform/           cross-cutting: eda client, auth middleware, otel
  ```
  `internal/` everywhere — export nothing you don't have to.
- **Interfaces belong to the consumer.** Define the interface where it is *used*, sized to what is used (1–3 methods). "Accept interfaces, return structs." Never create an interface with one implementation "for testability" when a small function value would do.
- **Microservice discipline:** each service owns its DB; data crosses boundaries only as events (contracts matrix is law) or explicit sync APIs. No shared Go structs across services except the envelope in `hawk-eda-go` — duplicate DTOs rather than couple.
- **Errors are values, and part of the API.** Wrap with `fmt.Errorf("…: %w", err)`; define sentinel errors (`ErrNotFound`, `ErrDuplicatePhone`) or typed errors at package boundaries; map to HTTP/problem-details in one place (middleware), never scattered.

## 4. Senior Code Practice

- **Idioms first:** small functions, early returns, no `else` after return, zero-value-useful structs, table-driven everything. Read *Effective Go*, the *Google Go Style Guide*, and the *Uber Go Style Guide* as canon; follow the *Go Proverbs* ("Clear is better than clever", "A little copying is better than a little dependency").
- **Context discipline:** `ctx context.Context` is the first parameter of anything that blocks, does I/O, or can be cancelled. Never store contexts in structs. Deadlines at the edges (server timeouts, consumer poll deadlines) propagate down.
- **Dependency injection by hand** in `main.go` — constructor functions, no DI frameworks, no globals except truly immutable process config. Wire is acceptable at scale; not before.
- **API surface:** JSON with explicit struct tags, `omitzero`/pointer discipline for optionality, request validation at the handler (fail fast, structured 400s), idempotency keys honored per platform convention.
- **Generics** for data structures and true polymorphism only — not to avoid writing two clear functions.

## 5. Concurrency & Parallelism

- **Model:** goroutines are cheap; *lifecycle management* is the skill. Every goroutine you start must have: an owner, a shutdown path (ctx cancellation), and a panic boundary if it's a worker.
- **Prefer:** `errgroup.Group` (with `SetLimit`) for fan-out with error propagation; channels for *ownership transfer* and pipelines; mutexes for *shared state* ("share memory by communicating" doesn't ban mutexes — pick the simpler tool).
- **Worker pools** for Kafka consumption and notification dispatch: bounded concurrency (semaphore or errgroup limit), per-partition ordering preserved when the domain requires it (process same-key messages serially).
- **Graceful shutdown is a feature, not a nicety:** `signal.NotifyContext` → stop intake (HTTP server `Shutdown`, consumer `PauseFetch`) → drain in-flight with deadline → flush outbox/batches → exit 0. The archiver's batch flush and the notification retries depend on this.
- **Race detector always** (`go test -race`, and periodically under load in staging). A race found in review costs minutes; in production, days.
- **Pitfalls to avoid:** goroutine leaks from unread channels; capturing loop variables pre-1.22 style out of habit; `time.After` in loops (leaks timers — use `time.NewTimer`/`Ticker`); unbounded `go func()` per message; `sync.WaitGroup` misuse across API boundaries.

## 6. Performance & Memory Optimization

- **Measure first:** pprof (CPU, heap, goroutine, mutex profiles) → identify → fix → `benchstat` before/after. Guessed optimizations are rejected in review.
- **Memory:** understand escape analysis (`go build -gcflags=-m` when it matters); preallocate slices/maps with known capacity; reuse buffers on hot paths (`sync.Pool` for the archiver's batch buffers); prefer `[]byte` + `append` over string concatenation in loops; avoid pointer-heavy structs in large slices (GC scan cost).
- **GC tuning:** set `GOMEMLIMIT` below the container limit with measured native/runtime headroom; adjust `GOGC` only after profiling. Do not assume a generational collector or allocation behavior from another Go release—use the GC guide and runtime metrics for the project-pinned toolchain.
- **Kafka throughput:** batch produce (franz-go does this natively), compress (zstd), consume in batches, commit offsets after durable processing (inbox row committed). Archiver: buffer by topic, flush on size/age, one S3 PUT per flush.
- **PGO (profile-guided optimization)** for hot services once real profiles exist.
- **Targets:** customer lookup p99 < 50 ms in-region; archiver sustained consumption ≥ produce rate with flat memory; notification dispatch throughput bounded by providers, never by us.
- **Performance envelope before tuning:** every hot-path SDD declares expected/peak throughput, payload/cardinality, concurrency, p95/p99, memory/CPU/connection budgets, and overload/backpressure behavior. Test tenant/branch skew, reconnect bursts, and provider/broker degradation with the project-pinned Go version.

## 7. Data & Messaging

- **PostgreSQL/pgx:** explicit transactions (`pgx.Tx`) — business write + outbox row in ONE transaction, always via `hawk-eda-go`. Use `SELECT … FOR UPDATE` where the design says so. **RLS:** every transaction sets `app.tenant_id` via `SET LOCAL` from validated claims; runtime roles have neither `BYPASSRLS` nor table ownership. If ownership cannot be separated, tables use `FORCE ROW LEVEL SECURITY`; test as the actual runtime role because table owners normally bypass RLS.
- **PII lookup keys:** normalize per an explicit versioned rule, then use a **keyed HMAC/blind index with a secret dedicated to lookup**, not an unkeyed hash of low-entropy phones/emails. Encrypt the source value separately; support key/rule versioning and rotation without breaking dedup.
- **Migrations:** additive-first, backward-compatible with the running version (expand → migrate → contract).
- **Kafka consumers:** consumer group per service per topic (`{service}.{topic}`); **inbox dedup by `event_id` inside the processing transaction**; handle rebalances (commit before revoke); poison messages → bounded retries → `{topic}.dlq` + alert. Schema: tolerate unknown fields; never publish an event absent from the contracts matrix.
- **Event ordering:** compare aggregate versions and never let delayed events overwrite a newer projection. Duplicate, gap, unknown-version, DLQ, replay, and reconciliation behavior must be defined and tested.
- **Object storage (archiver):** S3 multipart for large flushes; layout `{topic}/date=YYYY-MM-DD/part-N.jsonl.gz`; at-least-once with downstream `event_id` dedup documented.

## 8. Testing & QA Strategy

| Level | Tooling | Rules |
|-------|---------|-------|
| Unit (domain) | `testing` + testify, table-driven | Pure, no I/O, milliseconds. Property-style cases for normalization (phone keys) |
| Integration | **testcontainers-go** (Postgres, Kafka, MinIO) | Real dependencies, no mocks of infrastructure. Outbox→Kafka→inbox round-trips tested here |
| Contract | Envelope/schema tests against `event_contracts_matrix.md` | Publish/consume shape verified in CI; unknown-field tolerance tested |
| E2E (service) | Spin service in compose, hit HTTP + assert events | Happy path + the named failure modes |
| Load | k6 or vegeta + pprof under load | Before each phase exit; archiver soak test 24 h |

- Coverage is a smell-detector, not a goal; the gate is: **every business rule has a failing-first test**, every bug fix adds a regression test.
- `go vet`, `golangci-lint`, `govulncheck`, `-race` — all block merge.

## 9. Security Essentials

- Validate JWTs offline (issuer JWKS cached), enforce `aud` + `scope`; tenant from token claims → RLS variable, never from request body.
- PII (customer service): encrypted at rest for identity key values, hashed lookup columns, no PII in logs (slog redaction helpers), no PII in events (envelope reviewed in contract tests).
- `govulncheck` in CI; minimal dependency policy — every new module import is a review item (supply-chain surface).
- Containers: non-root, read-only FS, distroless; secrets via env/secret manager, never in images or repo.

## 10. Pitfalls & Anti-Patterns (reject in review)

1. Java-in-Go: ceremonial interfaces, `I`-prefixed names, deep inheritance-like embedding, DI containers.
2. ORM temptation — pgx + SQL is the decision; GORM introduces invisible queries and kills the RLS discipline.
3. Ignoring errors (`_ =`) or logging-and-continuing on state-changing failures.
4. Global mutable state, `init()` with side effects, `panic` for control flow (panic only for programmer errors).
5. Premature microlibraries — copy the 30 lines before creating `hawk-utils`.
6. Unbounded goroutines per request/message; missing shutdown paths.
7. `context.Background()` deep in call stacks; swallowing cancellation.
8. Publishing events not in the contracts matrix, or events with PII.
9. Skipping the outbox ("it's just one event") — that's the split-brain the platform was designed to prevent.
10. Benchmarking on laptops and calling it capacity planning.

## 11. Definition of Done (per PR)

- [ ] Domain logic free of I/O imports; adapters at edges; package-by-feature respected
- [ ] `ctx` propagated; goroutines owned + cancellable; graceful shutdown unaffected
- [ ] Transactions: business write + outbox atomic; inbox dedup on consumers; RLS tenant set
- [ ] Runtime RLS role tested for cross-tenant reads/writes; no owner/BYPASSRLS bypass; FORCE RLS used where ownership cannot be separated
- [ ] Errors wrapped with context; API errors mapped centrally; no swallowed errors
- [ ] Tests: unit (table-driven) + integration (testcontainers) green with `-race`; new rules have failing-first tests
- [ ] Lint/vet/vulncheck clean; no new dependencies without justification in PR description
- [ ] Logs structured with correlation/tenant/branch; new metrics for new paths; traces propagate
- [ ] Events match the contracts matrix (schema + naming + partition key); no PII
- [ ] Matching security companion completed at design time and after implementation; OWASP/ASVS/API risks and uncertainties resolved
- [ ] If hot path touched: benchmark included with `benchstat` before/after

## 12. Reputable Sources (canon for this profile)

- **Effective Go** — go.dev/doc/effective_go; **Go Code Review Comments** — go.dev/wiki/CodeReviewComments
- **Google Go Style Guide** — google.github.io/styleguide/go; **Uber Go Style Guide** — github.com/uber-go/guide
- **Go Proverbs** (Rob Pike) — go-proverbs.github.io
- **100 Go Mistakes and How to Avoid Them** (Teiva Harsanyi) — the best pitfalls catalog in the ecosystem
- **Concurrency in Go** (Katherine Cox-Buday); Go blog: "Pipelines and cancellation", "Context"
- **pgx docs** — github.com/jackc/pgx; **franz-go docs** — github.com/twmb/franz-go
- **A Guide to the Go Garbage Collector** — go.dev/doc/gc-guide (GOMEMLIMIT/GOGC)
- **OpenTelemetry Go** — opentelemetry.io/docs/languages/go
- **The Twelve-Factor App** — 12factor.net
- Ardan Labs blog (Bill Kennedy) for mechanical sympathy; Dave Cheney's "Practical Go"

---

> **Full business context:** [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) — the complete top-down description of the business domain, the solution, every microservice, the business-rule catalog, and the end-to-end workflows (POS → backend → OMS / CRM / Finance / Notifications). Load it alongside this profile whenever a task touches business behavior rather than pure code mechanics.

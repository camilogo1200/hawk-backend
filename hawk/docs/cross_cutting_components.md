# Cross-cutting Components (Platform Conventions — Architecture Explainer with Engineering Standards)
## Part 1 (Sections 1 → 8)

## What this document is
This is the “platform constitution” for your microservices ecosystem. It defines cross-cutting rules that make the system secure, correct under at-least-once delivery, observable, auditable, operable, and evolvable.

Standard language:
- **MUST** = required for correctness/security/operability
- **SHOULD** = strongly recommended; can be deferred with justification
- **MAY** = optional; adopt when needed

---

# 1) Messaging & Integration Conventions (RabbitMQ)

## Why this exists
RabbitMQ delivery is **at-least-once** in practical terms. Therefore:
- duplicates can happen
- ordering is not guaranteed globally
- consumers can crash and reprocess messages
- network issues can delay delivery

Correctness comes from **design**, not from transport guarantees.

## What we standardize
### 1.1 Event envelope (MUST)
Every event must include enough metadata to support:
- traceability (investigations)
- idempotency (dedupe)
- compatibility (schema evolution)

**MUST include**
- event_id (globally unique)
- event_type (stable name)
- schema_version
- produced_at
- producer_service
- correlation_id (workflow identifier)
- causation_id (trigger identifier: request_id or upstream event_id)

**MUST include when applicable**
- company_id, branch_id
- branch_financial_day_id (finance-relevant events)
- keycloak_user_id, device_id (actor/device context)

### 1.2 Naming and routing (MUST)
- Events describe **facts** (“something happened”), not intentions (“please do X”).
- Prefer stable, dot-separated names:
    - `orders.order_created`
    - `payments.payment_succeeded`
    - `finance.bfd_opened`

**SHOULD**
- use topic exchanges per domain (`orders.events`, `payments.events`)
- set routing_key = event_type (simple binding patterns)

### 1.3 Producer reliability: Outbox pattern (MUST)
Prevents: “DB commit succeeded, event publish failed → other services never learn.”

**Rule**
- Write domain state + outbox row in the **same DB transaction**
- Publish from outbox using broker confirms
- Mark outbox row “published” only after broker confirm

### 1.4 Consumer correctness: Inbox/Processed (MUST)
Prevents duplicates from causing double side effects.

**Rule**
- Dedupe by event_id (persist processed markers)
- Apply side effects + mark processed in a single DB transaction

### 1.5 Retries and DLQ (MUST)
- bounded retries with backoff + jitter
- poison messages go to DLQ with error metadata
- DLQ must trigger alerts and have replay runbooks

### 1.6 Schema evolution (MUST)
- additive changes preferred
- breaking changes bump schema_version
- consumers support **N and N-1** versions during rollouts

## What to avoid (anti-patterns)
- publishing events outside transactions for state changes
- consumers that assume “exactly once”
- embedding PII/secrets in events

---

# 2) Security & Device Proof (User JWT + Device DST + PoP + Replay Defense)

## Why this exists
You need assurance that operations are executed by:
- an authenticated employee (user identity)
- from an approved device (hardware identity)
- within a specific branch boundary (operational control)
- without replay or tampering (integrity)

## Two-principal security model (MUST)
Every protected request must be authenticated as:
1) **User principal**: Keycloak JWT
2) **Device principal**: DST + Proof-of-Possession signature

### 2.1 Required request evidence (MUST)
- `Authorization: Bearer <user_jwt>`
- `X-Device-Session: <dst_jwt>`
- `X-Device-Signature: <signature>`
- `X-Device-Nonce: <nonce>`
- `X-Device-Timestamp: <timestamp>`

### 2.2 Gateway is the enforcement choke point (MUST)
Gateway validates offline:
- user JWT (JWKS cache)
- DST (issuer keys / cached)
- PoP signature (cached device public key)
  and enforces:
- nonce/timestamp replay defense
- device ↔ branch binding (fail-closed)

### 2.3 Replay defense (MUST)
- nonce is unique per request
- gateway stores nonce in Redis using SETNX + TTL
- timestamp must be within allowed skew (configurable)
- nonce TTL >= skew window + safety margin

### 2.4 “Immediate enforcement” without hot-path dependency calls (MUST)
- do not call Keycloak or Device Registry on every request
- enforcement is achieved via:
    - short-lived tokens
    - revocation events to update gateway caches
    - fail-closed rules for high-risk routes

### 2.5 Upload flow exception (SHOULD)
- authorize upload with signed JSON request
- upload file with short-lived upload_token (scoped, TTL-limited; preferably single-use)

## What to avoid
- logging tokens/signatures
- per-request Keycloak introspection
- unsigned commands for sensitive routes

---

# 3) Keycloak Integration Strategy (Identity, Roles, Events, Revocation Semantics)

## Why this exists
Keycloak provides centralized identity, but you must avoid turning it into a runtime bottleneck or single point of latency for every API call.

## What Keycloak does (and does not do)
### 3.1 Keycloak responsibilities
- employee authentication
- session lifecycle
- role/group assignment
- token issuance (access + refresh)

### 3.2 Keycloak is not the hot-path authorization oracle (MUST)
- gateway validates access tokens offline (JWKS cache)
- services authorize using Staff projections (async), not repeated Keycloak calls

## Role model baseline
- SUPER_ADMIN, OWNER, MANAGER, CASHIER
- groups for assignment; roles for enforcement (preferred)

## Revocation “reality”
Offline JWT validation cannot instantly invalidate an already issued access token.

### Platform strategy for near-immediate enforcement (MUST)
- short access-token TTL
- Keycloak events (logout/user disabled/role changed)
- Staff updates + projections → services deny operations quickly

## Keycloak events into RabbitMQ (SHOULD)
- publish sanitized events:
    - `auth.user_logged_out`
    - `auth.user_disabled`
    - `auth.user_role_changed`
- never include tokens, secrets, or PII beyond IDs

---

# 4) Observability (Logs/Metrics/Traces) + Audit (Append-only per service)

## Why this exists
You need:
- **Observability**: to diagnose incidents quickly (what’s broken, where, why)
- **Audit**: to prove actions and satisfy governance (who did what, from which device)

## Observability standards
### 4.1 Logging (MUST)
- structured JSON logs to stdout/stderr
- required fields when known:
    - service, env, level
    - request_id, correlation_id, causation_id
    - company_id, branch_id
    - keycloak_user_id, device_id
    - error_code (stable taxonomy)
- **MUST NOT** log:
    - JWTs, DSTs, signatures, pairing/setup tokens, upload tokens
    - raw PII (phone/email/address/document numbers)

### 4.2 Metrics (MUST)
- HTTP RED metrics: rate, errors, duration (per route/service)
- gateway policy metrics: rate-limit hits, circuit opens, auth failures, nonce replay rejects
- messaging metrics: publish failures, consumer lag, queue depth, DLQ depth

### 4.3 Tracing (SHOULD)
- propagate trace context from Gateway
- tag publish/consume spans with event_id
- correlate request spans with downstream event handling

## Audit standards (MUST)
- each service has append-only audit tables (system-of-record for governance)
- store: occurred_at, action_type, entity_type, entity_id
- include: user_id, device_id, company_id, branch_id, business_day_id (if relevant)
- include correlation identifiers for investigations

## Tooling position
- Datadog preferred default for central logs/traces/metrics
- LGTM optional
- ELK optional (advanced search/retention) and separate from “Elasticsearch for domain search”

---

# 5) Configuration & Feature Management (Externalized config)

## Why this exists
Configuration changes are frequent and should not require rebuilding images. Environment drift must be minimized.

## Rules
### 5.1 Externalized config (MUST)
- config via environment variables (baseline)
- per-environment values via compose/K8s ConfigMaps
- no environment-specific config baked into images

### 5.2 Secrets handling (MUST)
- secrets via secret store mechanisms (K8s Secrets initially; Vault/KMS later)
- never commit secrets into source control

### 5.3 Gateway hot reload config (MUST)
- upstream URLs/routing policies can be reloaded without restarting gateway instances
- config swap must be atomic and validated

---

# 6) Data Storage, Replication, and “CQRS spectrum”

## Why this exists
You want scalability and clean boundaries without unnecessary complexity.

## Rules
### 6.1 Database-per-service (MUST)
- each service owns its schema and data
- no cross-service DB reads/writes

### 6.2 Read scaling baseline (v1)
- writer DB + read replicas (same schema) for scaling reads
- this is “replication/read scaling”, not full CQRS

### 6.3 True CQRS (SHOULD when justified)
Adopt distinct read models when:
- queries diverge materially from write models
- you need denormalized list views / aggregates / precomputed projections

### 6.4 Event-driven projections (MUST for hot-path policy checks)
Services keep small local projections from events:
- Org status (company/branch)
- Staff roles/assignments
- Finance business day and funding accounts
- Device status (where needed)

Critical operations fail-closed if required projection is missing/stale beyond tolerance.

---

# 7) Failure / Resilience Standards

## Why this exists
Without resilience patterns, partial failures cascade into full outages.

## Rules
### 7.1 Timeouts everywhere (MUST)
- all network calls have explicit timeouts
- DB calls use context deadlines
- never use infinite waits

### 7.2 Retries require idempotency (MUST)
- only retry safely if operation is idempotent:
    - idempotency keys for command endpoints
    - event_id dedupe and deterministic upserts for consumers
- bounded retries with backoff + jitter

### 7.3 Circuit breakers at the Gateway (MUST)
- per-upstream breakers to prevent cascading failures
- fail fast when breakers are open (consistent error codes)

### 7.4 Rate limiting at the Gateway (MUST)
- at minimum per device_id and user_id
- tenant-aware policies (branch/company) may be added as needed

### 7.5 Bulkheads (MUST)
- isolate HTTP handling from consumer processing
- limit concurrency per workload class
- cap DB connection pools to avoid exhaustion

### 7.6 Backpressure and queues (MUST)
- consumers set prefetch limits
- bounded retries then DLQ
- autoscale consumers based on lag/backlog (later in K8s)

### 7.7 Fail-closed vs fail-open (MUST)
- fail-closed:
    - device proof, finance day gates, payment/refund execution
- degrade/fail-open only for low-risk reads (admin dashboards) with “data delayed” messaging

---

# 8) Release, Versioning, and Migrations

## Why this exists
Distributed rollouts run mixed versions by default. Compatibility must be designed, not hoped for.

## Rules
### 8.1 Immutable artifacts (MUST)
- container images tagged with git sha (immutable)
- /version endpoint exposes build metadata and supported schema versions

### 8.2 REST API compatibility (MUST)
- additive changes within a major version
- breaking changes require /v2, /v3 path changes

### 8.3 Event compatibility (MUST)
- additive changes preferred
- breaking changes bump schema_version
- consumers support N and N-1 during rollout

### 8.4 Rollout order (MUST)
- deploy consumers first (tolerant)
- then deploy producers (emit new fields/versions)

### 8.5 DB migrations: expand/contract (MUST)
- expand schema first (add nullable fields/tables)
- backfill/migrate data if needed
- switch reads/writes
- contract (remove old fields) only after full rollout

### 8.6 Rollback stance (SHOULD)
- prefer roll-forward fixes for event contract issues
- rollback only when DB schema remains backward compatible

# Cross-cutting Components (Platform Conventions — Architecture Explainer with Engineering Standards)
## Part 2 (Sections 9 → 12)

# 9) Deployment & Runtime (Docker/K8s + Compose Parity)

## Why this exists
You want to start coding fast (local docker-compose), but also avoid a painful “rewrite for production.” These conventions ensure:
- reproducible builds
- minimal runtime attack surface
- predictable health signaling for orchestration
- consistent behavior from local → cloud

## Container build standards (MUST)
### 9.1 Multi-stage builds (MUST)
- Build in a Go builder image.
- Run with a minimal runtime image that contains:
    - OS base + CA certs + your executable only
- No compilers/package managers in runtime images unless explicitly required.

### 9.2 Minimal runtime + non-root (MUST)
- Runtime image should be minimal (Alpine or distroless-like).
- Run as non-root user by default.
- Do not mount writable filesystem paths unless necessary (attachments service is an exception).

### 9.3 Immutable configuration (MUST)
- Images must be environment-agnostic.
- All environment settings are externalized (env vars/config maps/secrets).

## Local development parity (SHOULD)
### 9.4 docker-compose as canonical local topology (SHOULD)
- Compose includes:
    - all microservices
    - RabbitMQ
    - Redis (gateway nonce store + caches as needed)
    - Keycloak (dev identity)
    - per-service Postgres instances (or isolated DBs) aligned with database-per-service
- Gateway is the single public entrypoint for APIs.

## Kubernetes readiness (MUST)
### 9.5 Standard health endpoints (MUST)
Every service exposes:
- `GET /healthz` (liveness): process is alive (no dependency checks)
- `GET /readyz` (readiness): safe to receive traffic
    - DB reachable
    - RabbitMQ reachable if the service consumes/publishes critically
    - required config loaded

### 9.6 Readiness as “safe to route traffic” (MUST)
- Readiness must fail if the service cannot safely handle requests.
- This prevents “flapping” instances from taking traffic and causing cascading retries.

## Startup behavior (MUST)
### 9.7 No strict startup ordering assumptions (MUST)
- Services must tolerate dependencies being unavailable at startup.
- Use retries with backoff for DB/RabbitMQ/Redis connections.

## Operational scaling conventions (SHOULD)
### 9.8 Consumer scaling based on backlog (SHOULD)
- In Kubernetes later:
    - autoscale consumers using queue lag/backlog signals
- Ensure concurrency and prefetch limits are tuned to avoid DB overload.

---

# 10) Data Governance, Retention, and PII Minimization

## Why this exists
Your system has financial operations and employee/customer data. You must control:
- what data is stored where
- who can see it
- how long it is retained
- how it is safely removed/anonymized

## Data minimization (MUST)
### 10.1 No secrets in logs/events (MUST)
Never log or publish:
- JWTs, DSTs, signatures
- pairing/setup tokens
- upload tokens
- any private key material

### 10.2 No raw PII in events (MUST)
Events carry:
- identifiers (customer_id, keycloak_user_id)
- operational metadata (amounts, statuses, timestamps)
  Not:
- emails, phones, addresses, document numbers

### 10.3 PII ownership boundaries (MUST)
- Customer PII is owned only by Customer Service.
- Staff PII is owned only by Staff Service.
  Other services keep references (IDs) only.

## Retention strategy (baseline, configurable)
### 10.4 Audit vs logs vs analytics (MUST distinction)
- **Audit tables** (per service): long-term governance record (append-only)
- **Central logs/traces/metrics**: shorter-term investigations and performance
- **Analytics**: longer-term aggregates and insights, isolated from OLTP

### 10.5 DLQ retention window (MUST)
- DLQ is operational, not archival.
- Keep a defined window (e.g., 7–30 days) and replay as needed.

## Anonymization / deletion behavior (MUST)
### 10.6 Preserve financial and audit integrity (MUST)
- Avoid hard deletes if they break ledger/audit referential integrity.
- Prefer anonymization:
    - clear PII fields
    - keep immutable IDs for linkage
    - record anonymization action in audit

## Access controls (MUST)
### 10.7 Least privilege (MUST)
- separate DB credentials per service
- role-based access through APIs:
    - cashier: operational scope
    - manager: branch governance
    - owner: company governance
    - super admin: platform support (tightly controlled)

---

# 11) Search & Indexing (Postgres first; Elasticsearch when justified)

## Why this exists
Search needs grow quickly, and naive search can:
- overload OLTP DB
- force expensive joins and scans
- become slow and unpredictable

Your strategy is pragmatic:
- start with Postgres indexes
- adopt Elasticsearch only when there is a clear payoff

## Default approach (v1) (MUST)
### 11.1 PostgreSQL-based search first (MUST)
- indexed filters and pagination
- simple LIKE/ILIKE searches for small datasets
- JSONB GIN indexes where dynamic attributes require structured querying

## When to adopt Elasticsearch (SHOULD triggers)
### 11.2 Triggers for Elasticsearch (SHOULD)
Adopt ES when you need:
- true full-text relevance scoring
- complex multi-filter queries at scale
- cross-domain “unified search” (admin web)
- consistently low latency for large datasets

## How to sync Elasticsearch (MUST if ES is adopted)
### 11.3 Event-driven indexing (MUST)
- Search index is a projection, not a source of truth.
- Build a Search Indexer Service that:
    - consumes domain events (RabbitMQ)
    - upserts documents by entity_id
    - dedupes by event_id
    - supports schema_version evolution

### 11.4 Deterministic rebuild/backfill (MUST)
Index must be rebuildable via:
- authoritative snapshot export endpoints, or
- event replay (if retention supports it)

## PII policy in search (MUST)
### 11.5 Tenant scoping + role filtering (MUST)
- every search query must enforce company_id scoping
- restrict indexed PII:
    - index only what is required
    - apply strict access rules in the search API

---

# 12) Testing & Quality Gates (Platform-wide)

## Why this exists
At-least-once delivery and distributed rollouts create tricky edge cases. Testing must prove:
- correctness under duplicates/retries/out-of-order events
- contract compatibility across versions
- security enforcement at the gateway

## Testing pyramid (MUST)
### 12.1 Unit tests (MUST)
- domain invariants (state machines, totals, finance gates)
- idempotency logic and dedupe rules
- signature canonicalization logic (PoP verification utilities)

### 12.2 Integration tests with real dependencies (MUST)
Use Testcontainers in CI for:
- PostgreSQL
- RabbitMQ
- Redis (nonce store / shared caches)
  Validate:
- outbox publish correctness
- inbox dedupe correctness
- migrations apply cleanly on a fresh DB

### 12.3 Contract tests (MUST)
- REST:
    - OpenAPI schema consistency and backward compatibility checks
- Events:
    - schema_version compatibility
    - consumers can parse N and N-1

### 12.4 Smoke / end-to-end tests (SHOULD)
Run through docker-compose + Gateway:
- business day open
- cashier session open
- sale + split payment
- ledger postings observed
- order + partial delivery flow

## Mandatory edge cases (MUST)
### 12.5 Event-driven correctness tests (MUST)
- duplicates: same event_id twice → one effect
- out-of-order: older versions ignored if versioned updates exist
- poison messages: retries then DLQ without blocking other processing

### 12.6 Security tests (MUST)
- invalid JWT / invalid DST
- signature mismatch
- nonce replay
- timestamp skew
- device disabled/session revoked

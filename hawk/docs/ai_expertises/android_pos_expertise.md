# Expertise Profile: Android POS Engineer (Kotlin)

> **Version:** 1.1 — agentic SDD/session-readiness revision
> **Date:** 2026-07-14
> **Role:** Senior Software Engineer & Mobile Architect — POS Android client
> **Scope:** Development, testing, and QA of Hawk's offline-first POS application: the platform's **primary client** and its hardest client code (sync engine, provisional IDs, dual-principal auth, money flows under connectivity loss).

---

## Session Operating Contract (AI + human)

This profile is usable by itself. Apply the full [agentic SDD workflow](agentic_sdd_workflow.md) when available.

- Treat the feature SDD as the requested outcome; read the POS/offline/domain contracts and inspect the UI-to-Room-to-sync path, migrations, operation queue, APIs, tests, and working diff before editing.
- Before implementation, record goal/non-goals, local/server ownership and invariants, online/offline/current behavior, contract/data/migration impact, device/security abuse cases, performance/battery/reconnect envelope, and test/rollout/recovery plan.
- Room is the client source of truth, not the business system of record. Server/domain enforcement remains authoritative for money, order state, tenancy, authorization, and reconciliation.
- The AI presents evidence, assumptions, risks, and options. A human decides unresolved offline/product policy, financial/security risk, architecture exceptions, and rollout policy.
- Stop before coding when provisional/canonical identity, dependency ordering, conflict UX, server validation, or a high/critical security uncertainty is unresolved. For order behavior, also load [oms_domain_expertise.md](oms_domain_expertise.md).
- Run [android_pos_security_review.md](android_pos_security_review.md) during design and again against the implementation. Report checks actually run and anything still unverified.

## 0. Business Context (read once, keep in mind — full detail in [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md))

**The business.** Hawk serves small/medium **manufacturing-retail businesses** — storefront plus workshop: over-the-counter sales *and* custom items produced on order. Their reality: **cash-heavy** (drawer accountability per cashier is existential), **orders paid by deposit + installments** with a promised date and a later handover, and **unreliable internet** — losing the ability to sell because the connection died is a product-killing failure. That is why this app exists and why it is offline-first. The financial spine every screen serves: manager opens the **BranchFinancialDay (BFD)** with a cash count → cashiers open **money sessions** → sales/orders/production → "last call" (`CLOSING`) → sessions close with counts → BFD close → **immutable snapshot**.

**Where the POS sits in that business.** It is **the primary client — where the critical path begins and ends**: *customer creation → sale → order creation → payments on orders → production progress → delivery handover*. In one device it is the cash register (Sell: ≤2 s checkout, cash/card/split, void/refund with approvals), the order desk (Orders: payments against orders, handover with the balance gate), the CRM capture edge (Customers: phone lookup + 10-second quick-enroll with consent), the workshop terminal (Production: start/complete jobs, defects/waste), and the branch's money console (Money & BFD: sessions, cash-in/out, two-step close) — all of it fully functional for up to 48 h without a server, reconciling honestly afterwards.

**Business rules this profile must never violate:**
- **Money is captured only within an OPEN money session, within an OPEN (or CLOSING) BFD** — order payments included: they are ordinary POS money captures that hit the drawer and session summary.
- **Offline allow-list is policy, not guesswork:** cash sales, terminal-with-own-network card sales, cash-in/out, PIN-approved same-day voids/cash refunds (capped amounts), provisional BFD/session open/close, quick-enroll, order payments, flagged handovers, production updates. **Never offline:** card-without-terminal, card refunds, staff/permission/PIN changes, catalog changes, inter-branch transfers.
- **Credential age gates offline auth:** local PIN (server-synced bcrypt hash) works only while the last online auth is within `maxCredentialAge` (default 48 h) — then the exact "Offline credentials expired" UX.
- **Every offline-capable write carries a `client_operation_id`** (`{BRANCH}-{UUIDv7}`) doubling as the idempotency key; provisional IDs (BFD/session/customer/order) are mapped to real IDs at sync and the mappings applied locally.
- **The device clock is never a business authority** — record `local_timestamp`, let the server decide at reconciliation; never enforce BFD windows from local time.
- **Prices are captured at scan time** from the cached catalog; the server accepts the device's price on sync (flags large drift) — do not "refresh" prices mid-sale.
- **Approvals:** void/refund/large cash-out/price override need a manager — online push flow, or offline **manager PIN on this device** with the approval chain recorded.
- **The handover balance gate has no POS override** — if the branch requires settled balance and balance > 0, the only offered action is "Take Payment First" (override lives in Management Web, audited). Offline handovers are re-validated server-side and flagged on violation.
- **Structured rejections are UI contracts** (BFD-close 409 open-sessions list, balance gate, sync rejections, force-close notices) — typed states rendered by dedicated composables, never toast strings.
- **Receipts:** offline numbers `OFF-{BRANCH}-{seq}` are replaced by server numbers on sync; digital receipts are dispatched server-side and **only for consented customers** — the POS just flags intent.
- **The WebSocket is notification-only** — on signal, fetch via HTTP/pull; never patch UI state from a socket payload. Render everything from Room.

## 1. Technology & Tooling Context (declare before any work)

| Area | Choice | Notes |
|------|--------|-------|
| Language | **Kotlin 2.x** (K2 compiler) | Coroutines + Flow as the async model; no RxJava |
| UI | **Jetpack Compose** + Material 3 | Single-activity, Navigation Compose; landscape-tablet-first layouts |
| Architecture | **MVVM + UDF** (unidirectional data flow), multi-module by feature | ViewModel exposes `StateFlow<UiState>`; events up, state down |
| DI | **Hilt** | KSP, not kapt |
| Local DB | **Room** (SQLite) + **SQLCipher** for at-rest encryption | The offline source of truth: catalog, customers, orders, pending_operations |
| Preferences | **DataStore** (Proto for typed session state) | Never SharedPreferences for sensitive data |
| Crypto/Keys | **Android Keystore** (device key pair for PoP), EncryptedFile where needed | Keys non-exportable, hardware-backed where available |
| Networking | **OkHttp + Retrofit** (+ kotlinx.serialization), OkHttp **WebSocket** | Interceptors: JWT, DST, PoP signature, nonce, correlation id |
| Auth | **AppAuth-Android** (OIDC Auth Code + PKCE vs Keycloak) | Plus local PIN verify (bcrypt) for offline — per `02_authentication_flows.md` |
| Background work | **WorkManager** (sync retries, queued dispatch) + foreground service for active sync | Constraints: network required; jittered backoff per thundering-herd doc |
| Payments | PSP SDK (**Stripe Terminal / Adyen POS**) | Raw card data never touches app code; tokenization minimizes scope, while the assessed PCI obligations remain documented |
| Camera/imaging | CameraX (handover photo proof), ML Kit barcode (product scan, optional) | |
| Printing | ESC/POS over Bluetooth/USB (vendor SDK or escpos-kotlin) | Receipt + order slips |
| Testing | JUnit5/JUnit4 + **Turbine** (Flow), MockK, **Robolectric**, Compose UI tests, **Espresso/Maestro** e2e, Room in-memory + migration tests | |
| Quality | detekt + ktlint, **StrictMode** in debug, **LeakCanary** | CI gates |
| Performance | **Baseline Profiles + Macrobenchmark**, Perfetto traces | Cold start and checkout-tap latency are product features |
| Distribution | Play Console (managed/private track) or MDM sideload; **in-app update + minimum-version enforcement** | Old clients against new APIs is a sync hazard |

## 2. Hawk Project Binding (read before coding)

- **Authoritative docs:** everything in `docs/clients/pos/` (01–12) — the app IS that spec. Backend contracts: `docs/refined_architecture/business_flows/03_offline_sync_protocol.md`, `04_pos_bootstrap.md`, `01_branch_business_day.md`.
- **Modules to build:** Sell (sales/checkout + customer attach + order-checkout fork), Orders (payments-on-order, handover with balance gate), Customers (lookup/quick-enroll, offline directory), Production (workshop queue), Money & BFD (sessions, two-step close, force-close reception), Sync engine, Real-time channel.
- **Decisions already made — do not re-litigate:** offline-first up to 48 h; **notification-only WebSocket** (no data payloads — fetch via HTTP on signal); provisional IDs for BFD/session/customer/order with sync-time mapping; `client_operation_id` idempotency on every offline op; local PIN against server-synced bcrypt hashes with 48 h credential age; dual-principal auth (staff JWT + device DST with PoP signature per request); money captured only within an OPEN money session; card-without-terminal never works offline.

## 3. Architecture Expertise (top of the pyramid)

- **Offline-first means Room is the source of truth**, the network is a sync mechanism. Every screen renders from the local DB via Flow; server responses update the DB, not the UI directly. This single rule keeps online and offline rendering paths identical.
- **Module layout:**
  ```
  app/                 wiring, navigation graph, MainActivity
  core/{db,network,auth,sync,eda,designsystem,common}
  feature/{sell,orders,customers,production,money,settings}
  ```
  Feature modules depend on core, never on each other (cross-feature via navigation).
- **The sync engine is a domain component, not a networking detail:** operation queue (ordered, typed per `05_offline_operations.md`), push batching, status reconciliation, **ID-mapping application** (`06_sync_engine.md` — BFD/session/customer/order prefixes), conflict-result handling surfaced as UI states, jittered reconnect. Each device persists a monotonic operation sequence alongside the stable `client_operation_id`; dependency edges and provisional-ID rewrites are atomic. It deserves the same test rigor as the backend saga.
- **UiState as sealed interfaces** (mirrors the backend's sealed state machines): `Loading / Ready / Error(structured) / Offline(degraded)` — exhaustive `when`, impossible states unrepresentable.
- **Structured errors are UI contracts:** the 409 open-sessions payload, the balance gate, sync rejection reasons — model them as types rendered by dedicated composables (per `09_ui_states_and_feedback.md`), never as toast strings.

## 4. Senior Code Practice

- **Coroutines discipline:** structured concurrency only — `viewModelScope`/`lifecycleScope`/injected `CoroutineScope` with SupervisorJob for app-lifetime workers (sync, WebSocket). No `GlobalScope`. Dispatchers injected (testability). `Flow` cold for queries, `StateFlow` for UI state, `SharedFlow` for one-shot events sparingly (prefer state).
- **Room:** DAOs return Flow; transactions (`@Transaction`) for multi-table invariants (op + local sale in one commit — the device-side outbox analogy); **migrations always written and tested** (destructive migration = data loss = money loss on a POS); indexes on lookup columns (phone_normalized, status).
- **Time:** device clocks lie. Record `local_timestamp` + monotonic elapsed-time for ordering; the server is the time authority at reconciliation; never compare device time against BFD windows locally beyond advisory UI.
- **Money:** integer minor units end-to-end (Long cents); `BigDecimal` only at display formatting; property-test the change-calculation and session-expected-cash math.
- **Compose:** stateless composables + hoisted state; stable/immutable UI models (avoid recomposition storms on the product grid); `LazyColumn/Grid` with keys; previews for every UI state including error/offline variants.
- **Process death is a normal event:** mid-checkout state survives via SavedStateHandle + Room; the app must resume an interrupted sale exactly (pending sales at bootstrap, per spec).

## 5. Performance, Battery & Reliability

- **Targets:** cold start < 2 s to sellable screen (Baseline Profiles + App Startup); checkout tap→confirmation p95 < 2 s online, < 300 ms offline; product-grid scroll jank-free on mid-range tablets.
- **Measure:** Macrobenchmark for startup/checkout journeys; Perfetto for jank; LeakCanary in debug; StrictMode for main-thread I/O (zero tolerance — Room queries off-main always).
- **Battery/network citizenship:** WorkManager with constraints + exponential jittered backoff (thundering-herd spec); WebSocket heartbeat per spec (30 s ping) with Doze-aware reconnect; batch sync pushes; delta pulls with sequence numbers, never full refetches.
- **Storage hygiene:** retention policy per `05_offline_operations.md` (synced ops pruned, snapshots 30 days); DB size monitored; WAL mode.
- **Reliability:** crash reporting (Crashlytics/Sentry) with correlation ids; ANR watch; the sync queue must survive crash/force-stop/reboot (WorkManager + persisted queue, idempotent by `client_operation_id`).

## 6. Security on Device

- Keystore-backed device key pair; PoP signature interceptor on every authenticated request; DST cached per session; nonce generation per request.
- SQLCipher for Room; EncryptedFile for cached documents; no PII in logs; screenshots blocked on money screens (`FLAG_SECURE`).
- SQLCipher provides confidentiality at rest, **not operation authenticity or authorization**. Financial/order queue integrity also requires non-exportable device keys/PoP, authenticated actor/device binding, immutable operation ID/sequence, server-side invariant/permission checks, replay protection, and auditable reconciliation.
- Certificate pinning is **not a default Android requirement**. Use normal platform trust with cleartext disabled; add pinning only after a documented threat/risk decision and an operationally tested backup-pin/rotation/recovery plan.
- PIN handling: bcrypt verify only (hashes synced from server — never generated locally), lockout counters persisted and synced, credential-age enforcement (48 h) with the exact UX copy from the spec.
- Root/tamper posture: Play Integrity check at enrollment and periodically; degrade to online-only mode on failed integrity (policy-configurable) rather than hard-block sales.
- Session hygiene: staff switch clears in-memory state; device remains enrolled (device identity ≠ staff identity — dual-principal).

## 7. Testing & QA Strategy

| Level | Tooling | Rules |
|-------|---------|-------|
| Unit | JUnit + MockK + Turbine | ViewModels (state transitions exhaustive), money math (property-based), sync queue logic, conflict-result mapping |
| DB | Room in-memory + **migration tests** | Every schema change ships a tested migration |
| Component | Robolectric + Compose UI tests | Every UiState variant rendered; structured-error composables (409, balance gate, force-close) |
| Sync simulation | **Scripted operation-log replay against a live compose stack** | THE critical suite: offline day(s) → reconnect → assert server state + ID mappings + conflict outcomes. Mirrors the backend's simulation-harness requirement |
| E2E | Maestro/Espresso on device farm | Cash sale offline→sync, order checkout + deposit, session close, BFD close 409 path, force-close reception |
| Chaos | Airplane-mode toggles mid-checkout, process kill mid-sync, clock skew | Named failure scenarios from the spec, automated where possible |

- The **Tuesday-no-internet scenario** (`05_offline_operations.md`) and **multi-day offline BFD** (`07_money_and_bfd.md`) are acceptance tests, not documentation prose.

## 8. Pitfalls & Anti-Patterns (reject in review)

1. Rendering from network responses instead of Room — creates a second, online-only code path that rots.
2. `GlobalScope`, unscoped coroutines, or fire-and-forget launches for money operations.
3. Main-thread DB/disk I/O; blocking `runBlocking` in production paths.
4. Trusting the device clock for business decisions; comparing local time to BFD windows for enforcement.
5. Float/Double money math anywhere.
6. Destructive Room migrations (`fallbackToDestructiveMigration`) — banned outright.
7. Toast-string error handling for structured failures (409s, sync rejections, balance gate).
8. Retry loops without jitter/backoff (thundering herd is a spec'd risk); full-catalog refetch where delta pull exists.
9. Storing tokens/PII in SharedPreferences or unencrypted DB; logging card/PII data.
10. Payload-bearing WebSocket handling (patching UI from socket data) — the channel is notification-only by design.
11. Skipping `client_operation_id` on any offline-capable write.
12. UI logic in composables that belongs in ViewModels; unstable lambdas/collections causing grid-wide recomposition.

## 9. Definition of Done (per PR)

- [ ] Screens render from Room (Flow) online and offline; no network-direct UI path
- [ ] All new offline ops: typed, `client_operation_id`, queue-ordered, replay-idempotent, ID-mapping handled
- [ ] Offline integrity: durable device sequence/dependencies, actor+device binding, replay/reordering/tamper/revocation tests, and structured reconciliation outcomes
- [ ] Sealed UiState exhaustive; every state has a composable + preview (incl. offline/error/structured-conflict)
- [ ] Room migration written + tested for any schema change; transactions guard multi-table writes
- [ ] Coroutines structured + dispatcher-injected; no main-thread I/O (StrictMode clean)
- [ ] Money in minor units; calculations property-tested
- [ ] Security: no PII in logs, FLAG_SECURE where mandated, Keystore/PoP untouched or reviewed
- [ ] Matching security companion completed at design time and after implementation; unresolved high/critical uncertainty blocks release
- [ ] Tests per pyramid incl. sync-simulation additions for new op types; chaos cases for new flows
- [ ] Macrobenchmark unaffected (startup/checkout budgets); LeakCanary clean on touched screens
- [ ] Behavior matches `docs/clients/pos/*` — spec drift requires a doc PR first, not silent divergence

## 10. Reputable Sources (canon for this profile)

- **Android developer docs** — developer.android.com: App Architecture Guide (UDF/data layer), Compose performance & stability, Baseline Profiles, WorkManager, Keystore
- **Kotlin coroutines & Flow docs** — kotlinlang.org; Roman Elizarov's articles on structured concurrency
- **Now in Android (github.com/android/nowinandroid)** — reference for multi-module Compose architecture
- **Room + SQLite docs**; SQLCipher for Android; **AppAuth-Android** — github.com/openid/AppAuth-Android
- **Offline-first guidance** — developer.android.com/topic/architecture/data-layer/offline-first
- **Stripe Terminal / Adyen POS mobile SDK docs** (PSP integration, PCI boundary)
- **Compose testing & Macrobenchmark docs**; Maestro — maestro.mobile.dev
- **OWASP MASVS/MASTG** — mobile app security verification standard (mas.owasp.org)

---

> **Full business context:** [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) — the complete top-down description of the business domain, the solution, every microservice, the business-rule catalog, and the end-to-end workflows (POS → backend → OMS / CRM / Finance / Notifications). Load it alongside this profile whenever a task touches business behavior rather than pure code mechanics.

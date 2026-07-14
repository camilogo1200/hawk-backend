# POS Android — Bootstrap & Session Init

> **Version:** 3.0 (Refined — Login Review)
> **Date:** 2026-06-09
> **Pattern:** Parallel Client-Initiated Requests

---

## Overview

After authentication, the POS fetches session data via **parallel HTTP requests** to multiple backend services. There is no server-side aggregator — the Android client orchestrates the reads.

**Note:** Staff permissions are already available locally from the profile fetch that occurs during Phase 3 (credential caching) of the login flow. The bootstrap does NOT make a separate permissions call — it reads permissions from the Room `cached_credentials` table populated during authentication. See [Authentication Flows](02_authentication_flows.md) for the profile fetch.

---

## Online Bootstrap Sequence

```mermaid
flowchart TD
    A[Authentication - sequential, must complete first] --> B[JWT obtained]
    B --> C{PARALLEL REQUESTS - all fired simultaneously}

    C --> R1["① GET /api/v1/bfd/current"]
    C --> R2["② GET /api/v1/products/catalog-snapshot"]
    C --> R3["③ GET /api/v1/money/position"]
    C --> R4["④ GET /api/v1/sales/pending"]
    C --> R5["⑤ GET /api/v1/sync/pull"]
    C --> R6["⑥ GET /api/v1/customers/directory-snapshot (v2.1, paged, ETag)"]
    C --> R7["⑦ GET /api/v1/orders?branch_id (v2.1, open orders)"]

    R1 --> D[Progressive UI rendering - as each response arrives]
    R2 --> D
    R3 --> D
    R4 --> D
    R5 --> D

    D --> E[WebSocket connection established]
    E --> F[POS ready for operations]

    style C fill:#e8f4fd,stroke:#2196F3
    style F fill:#c8e6c9,stroke:#4CAF50
```

> **Note:** Staff permissions are NOT fetched during bootstrap. They are already cached from the profile fetch during login Phase 3 (credential caching).

### Implementation

```kotlin
class BootstrapUseCase(
    private val financeApi: FinanceApiClient,
    private val commerceApi: CommerceApiClient,
    private val identityApi: IdentityApiClient,
    private val syncApi: SyncApiClient,
    private val localDb: HawkDatabase
) {
    
    fun bootstrap(staffId: String, branchId: String, deviceId: String): Flow<BootstrapState> = flow {
        emit(BootstrapState.Started)
        
        // Permissions are already cached from profile fetch during login Phase 3.
        // Read them from local Room DB — no network call needed.
        val cachedPermissions = localDb.credentialDao().get(staffId)?.toPermissions()
        if (cachedPermissions != null) {
            emit(BootstrapState.PermissionsLoaded(cachedPermissions))
        }
        
        // Fire all remote requests in parallel using coroutines
        coroutineScope {
            val bfdDeferred = async { fetchBfd(branchId) }
            val catalogDeferred = async { fetchCatalog(branchId) }
            val moneyDeferred = async { fetchMoneyPosition(branchId) }
            val pendingSalesDeferred = async { fetchPendingSales(branchId, deviceId) }
            val syncPullDeferred = async { fetchSyncPull(branchId) }
            
            // Emit each result as it arrives
            launch { 
                val bfd = bfdDeferred.await()
                localDb.bfdDao().upsert(bfd)
                emit(BootstrapState.BfdLoaded(bfd))
            }
            launch {
                val catalog = catalogDeferred.await()
                localDb.productDao().replaceAll(catalog.products)
                emit(BootstrapState.CatalogLoaded(catalog.products.size))
            }
            launch {
                val position = moneyDeferred.await()
                emit(BootstrapState.MoneyPositionLoaded(position))
            }
            launch {
                val pending = pendingSalesDeferred.await()
                emit(BootstrapState.PendingSalesLoaded(pending))
            }
            launch {
                val syncResult = syncPullDeferred.await()
                localDb.syncMetadataDao().updateSequence(syncResult.currentSequence)
                emit(BootstrapState.SyncPullCompleted(syncResult.updates.size))
            }
        }
        
        emit(BootstrapState.Completed)
    }
}

sealed interface BootstrapState {
    data object Started : BootstrapState
    data class BfdLoaded(val bfd: BfdState) : BootstrapState
    data class CatalogLoaded(val productCount: Int) : BootstrapState
    data class PermissionsLoaded(val permissions: StaffPermissions) : BootstrapState  // from local cache
    data class MoneyPositionLoaded(val position: MoneyPosition) : BootstrapState
    data class PendingSalesLoaded(val sales: List<PendingSale>) : BootstrapState
    data class SyncPullCompleted(val updatesApplied: Int) : BootstrapState
    data object Completed : BootstrapState
    data class PartialFailure(val failed: String, val reason: String) : BootstrapState
}
```

---

## Progressive UI Rendering

As each parallel response arrives, the UI updates immediately:

```
┌─────────────────────────────────────────────────┐
│  POS Main Screen                                 │
│                                                  │
│  ┌──────────────┐  Status: ● Online              │
│  │ Business Day │  BFD: ✅ OPEN (08:00)          │  ← arrives first (~50ms)
│  └──────────────┘                                │
│                                                  │
│  ┌──────────────┐  Permissions: from login cache  │  ← instant (local)
│  │ Staff: Ana R.│  Role: CASHIER                 │
│  └──────────────┘                                │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │ Product Grid                               │  │  ← arrives third (~200ms)
│  │ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ │  │
│  │ │Wdg A│ │Wdg B│ │Wdg C│ │Wdg D│ │Wdg E│ │  │
│  │ │$25  │ │$100 │ │$15  │ │$50  │ │$30  │ │  │
│  │ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  Cash Drawer: $500.00  │  Card Receipts: $0.00   │  ← arrives fourth (~150ms)
│                                                  │
│  ⚠️ 1 pending sale from previous session         │  ← arrives fifth
│     [Resume]  [Discard]                          │
└─────────────────────────────────────────────────┘
```

### Error Handling per Endpoint

| Endpoint | On Failure | UI Impact |
|----------|-----------|-----------|
| BFD | Show "Cannot verify business day status" + retry button | Blocks operations until resolved |
| Catalog | Use cached catalog, show "Catalog may be outdated" warning | Non-blocking, slightly degraded |
| Money Position | Hide money display | Non-blocking (display only) |
| Pending Sales | Skip resume prompt | Non-blocking |
| Sync Pull | Skip, will catch up later | Non-blocking |

**Note:** Permissions are not fetched during bootstrap — they are already cached locally from the profile fetch during login Phase 3. If the profile fetch failed during login, cached permissions from the last successful login are used.

**Critical rule:** If BFD fetch fails AND no cached BFD exists, the POS cannot operate online. Either retry or fall back to offline mode with provisional BFD.

---

## Offline Bootstrap

When the POS starts with no connectivity:

```kotlin
fun offlineBootstrap(staffId: String): Flow<BootstrapState> = flow {
    emit(BootstrapState.Started)
    
    // Everything from local cache
    val bfd = localDb.bfdDao().getLatestForBranch(currentBranchId)
    val products = localDb.productDao().getAllActive()
    val credentials = localDb.credentialDao().get(staffId)
    val pendingOps = localDb.operationsDao().getPendingSync()
    
    emit(BootstrapState.BfdLoaded(bfd ?: BfdState.noBfd()))
    emit(BootstrapState.CatalogLoaded(products.size))
    emit(BootstrapState.PermissionsLoaded(credentials.toPermissions()))
    
    // Money position is display-only — show last known value with timestamp
    val lastKnownPosition = localDb.moneyPositionDao().getLastKnown(currentBranchId)
    emit(BootstrapState.MoneyPositionLoaded(lastKnownPosition))
    
    // Show pending operations count
    emit(BootstrapState.OfflineInfo(
        pendingOpsCount = pendingOps.size,
        catalogAge = Duration.between(products.first().lastSyncedAt, Instant.now()),
        credentialAge = Duration.between(credentials.cachedAt, Instant.now())
    ))
    
    emit(BootstrapState.Completed)
}
```

### Offline UI Indicators

```
┌─────────────────────────────────────────────────┐
│  POS Main Screen                                 │
│                                                  │
│  ⚠️ OFFLINE MODE                                │
│  Last connected: Yesterday 17:05                 │
│  Credential age: 15h (max 48h)                   │
│  Catalog cached: Yesterday 16:30                 │
│  Pending sync: 0 operations                      │
│                                                  │
│  Business Day: PROVISIONALLY OPEN (08:00)        │
│  Opened by: Carlos M. (offline PIN)              │
│                                                  │
│  [Product Grid - from cache]                     │
│                                                  │
│  Cash Drawer: $500.00 (opening count)            │
│  ⚠️ Card Receipts: unavailable offline           │
└─────────────────────────────────────────────────┘
```

---

## Branch Financial Day Gate at Bootstrap

After the parallel data fetch completes (or partially completes), the POS evaluates the Branch Financial Day state to decide whether the user can operate. This is the **first decision gate** after bootstrap.

### Decision Tree

```mermaid
flowchart TD
    START["Bootstrap fetches Branch Financial Day state"] --> CHECK{Branch Financial Day status?}

    CHECK -->|"OPEN or PROVISIONALLY_OPEN"| READY["✅ POS READY - proceed to operations"]

    CHECK -->|"CLOSED or NO Branch Financial Day"| ROLE1{User role?}
    ROLE1 -->|"BRANCH_MANAGER or ADMIN"| PROMPT["Prompt: Open Business Day screen"]
    PROMPT --> ONLINE_CHECK1{Connectivity?}
    ONLINE_CHECK1 -->|Online| BFD_OPEN["POST /api/v1/bfd/open → Finance"]
    ONLINE_CHECK1 -->|Offline| PROV_CREATE["Create provisional Branch Financial Day locally"]
    BFD_OPEN --> READY
    PROV_CREATE --> READY

    ROLE1 -->|"CASHIER or other"| BLOCKED["⛔ Business Day not open - Contact manager"]
    BLOCKED --> LISTEN["Block operations — listen for BFD_STATE_CHANGED notification"]
    LISTEN -->|"Branch Financial Day opens"| READY

    CHECK -->|"FETCH FAILED - Finance unreachable"| CACHE{Cached Branch Financial Day exists for today?}
    CACHE -->|"Yes - OPEN in cache"| DEGRADED["⚠️ Use cached state - Finance unavailable"]
    DEGRADED --> READY

    CACHE -->|"No cached Branch Financial Day"| ROLE2{User role?}
    ROLE2 -->|"BRANCH_MANAGER or ADMIN"| PROV_OFFLINE["Prompt: Open Day Offline - provisional"]
    PROV_OFFLINE --> READY
    ROLE2 -->|CASHIER| RETRY["⛔ Cannot verify business day - Contact manager + Retry button"]

    style READY fill:#c8e6c9,stroke:#4CAF50
    style BLOCKED fill:#ffcdd2,stroke:#f44336
    style RETRY fill:#ffcdd2,stroke:#f44336
    style DEGRADED fill:#fff9c4,stroke:#FFC107
    style PROV_CREATE fill:#fff9c4,stroke:#FFC107
    style PROV_OFFLINE fill:#fff9c4,stroke:#FFC107
```

### Scenario: Manager Opens Day at Bootstrap (Online)

```
1. Manager authenticates via Keycloak
2. Bootstrap fetches Branch Financial Day → status: CLOSED (or none for today)
3. POS shows "Business Day Opening Required" screen:

   ┌─────────────────────────────────────────┐
   │  Open Business Day                       │
   │                                          │
   │  Date: 2026-06-09                       │
   │  Branch: Store BRF007                    │
   │  Manager: Carlos M.                      │
   │                                          │
   │  Opening Cash Count:                     │
   │  ┌──────────────────────────────────┐   │
   │  │ $100 bills: [3]  = $300.00      │   │
   │  │ $50 bills:  [2]  = $100.00      │   │
   │  │ $20 bills:  [5]  = $100.00      │   │
   │  │ Coins:      [0.00]              │   │
   │  ├──────────────────────────────────┤   │
   │  │ TOTAL: $500.00                   │   │
   │  └──────────────────────────────────┘   │
   │                                          │
   │  [Open Day]                              │
   └─────────────────────────────────────────┘

4. Manager enters cash count → taps "Open Day"
5. POS calls: POST /api/v1/bfd/open → Finance service
6. Finance validates and returns: { bfd_id, status: OPEN }
7. POS stores Branch Financial Day locally → transitions to READY
```

### Scenario: Manager Opens Day at Bootstrap (Finance Down)

```
1. Manager authenticates via Keycloak (Keycloak is independent from Finance)
2. Bootstrap fires 5 parallel requests:
   ① Branch Financial Day  → Finance → FAILS (service down)
   ② Catalog               → Commerce → succeeds
   ③ Money position         → Finance → FAILS (service down)
   ④ Pending sales          → Commerce → succeeds
   ⑤ Sync pull              → Commerce → succeeds
3. POS detects: Branch Financial Day fetch failed + no cached Branch Financial Day
4. POS shows:

   ┌─────────────────────────────────────────┐
   │  ⚠️ Finance Service Unavailable         │
   │                                          │
   │  Cannot verify Business Day status.      │
   │                                          │
   │  [Retry]                                 │
   │  [Open Day Offline]                      │
   │    Provisional mode — operations will    │
   │    be reconciled when Finance recovers.  │
   │                                          │
   │  ⚠️ Money position and card receipts    │
   │  unavailable until service recovers.     │
   └─────────────────────────────────────────┘

5. Manager taps "Open Day Offline" → provisional Branch Financial Day created
6. All operations proceed with provisional tagging
7. When Finance recovers (WebSocket notification or next sync):
   - Provisional Branch Financial Day reconciled with real Branch Financial Day
   - Money position fetched and displayed
```

### Scenario: Cashier Logs In, No Open Branch Financial Day

```
1. Cashier authenticates (online or offline)
2. Bootstrap detects: no open Branch Financial Day + user is CASHIER
3. POS shows:

   ┌─────────────────────────────────────────┐
   │  ⛔ Business Day Not Open                │
   │                                          │
   │  A manager must open the business day    │
   │  before operations can begin.            │
   │                                          │
   │  Contact your branch manager.            │
   │                                          │
   │  [Refresh]  [Sign Out]                   │
   └─────────────────────────────────────────┘

4. If online: POS listens for BFD_STATE_CHANGED WebSocket notification
   → On notification, POS fetches Branch Financial Day via HTTP
   → If status is OPEN, auto-transitions to READY
5. If offline: cashier must wait for manager to open day on this device
```

### Design Decision: Direct Finance Call for Branch Financial Day (Alternative A)

| Aspect | Detail |
|--------|--------|
| **Decision** | The POS calls the Finance service directly (`GET /api/v1/bfd/current`) at **bootstrap** and on `BFD_STATE_CHANGED`/`BFD_CLOSING` notifications to obtain Branch Financial Day state. At **checkout**, the POS gates locally on its cached BFD + open money session; the authoritative validation happens server-side in Commerce (projection-authoritative, per `01_branch_business_day.md` v2.1) — the POS does not call Finance per checkout. |
| **Alternatives Considered** | **Alternative A (chosen):** Direct Finance call with provisional fallback. **Alternative B:** Commerce maintains a Branch Financial Day projection (event-fed from Finance), POS reads from Commerce at bootstrap. **Alternative C:** Commerce handles all Branch Financial Day reads (bootstrap + checkout). **Alternative D:** Graceful degradation without provisional mode. |
| **Why Alternative A** | Finance is the authoritative source for all financial state. Reading Branch Financial Day directly from Finance eliminates projection staleness risk and ensures the POS always gets the most current state. The provisional Branch Financial Day fallback (for offline or Finance-down scenarios) ensures the POS never stops sales — the guiding principle is that the business must always be able to operate. |
| **Trade-offs** | Alternative A introduces a synchronous dependency on Finance at bootstrap and checkout. If Finance is slow, bootstrap latency increases. This is mitigated by: (1) circuit breaker with fast timeout (3 seconds), (2) provisional Branch Financial Day fallback when Finance is unreachable, (3) cached Branch Financial Day used when Finance is down but a recent state exists locally. |
| **Offline / Finance-Down Behavior** | When Finance is unreachable, the POS creates a provisional Branch Financial Day (manager authorization required). All operations are tagged provisional and reconciled with the real Branch Financial Day when connectivity returns. See [Money & BFD Management](07_money_and_bfd.md) for full provisional flow. |
| **Decided** | 2026-06-09 |
| **Status** | Accepted |

### Design Principle: Never Stop Sales

The Branch Financial Day is critical for financial tracking and accountability, but it must **never prevent a business from operating**. The guiding rules:

| Rule | Implementation |
|------|---------------|
| Sales must always be possible | Provisional Branch Financial Day enables offline/degraded sales |
| Money must always be tracked | Every operation is tagged with a Branch Financial Day identifier (real or provisional) |
| Responsibility must be assigned | Every operation records who performed it, who approved it, and under what authentication method |
| Risk must be visible | Provisional operations show ⚠️ indicators. Managers see "pending reconciliation" in audit. |
| Reconciliation must be automatic | When connectivity returns, provisional Branch Financial Days map to real ones. Server recalculates expected cash. Discrepancies trigger manager notifications. |
| Cashiers cannot self-authorize | Only BRANCH_MANAGER or ADMIN can open a Branch Financial Day (online or provisional). Cashiers are blocked without an open Branch Financial Day. |

---

## Session Lifecycle

```mermaid
flowchart TD
    LAUNCH[App Launch] --> MODE{Connectivity?}

    %% Online path
    MODE -->|Online| KC[Keycloak Auth]
    KC --> BOOT[Parallel Bootstrap]
    BOOT --> GATE1{Branch Financial Day Gate}
    GATE1 -->|"Branch Financial Day OPEN"| WS[WebSocket Connect]
    WS --> READY_ON["✅ Ready - Online"]
    GATE1 -->|"No Branch Financial Day"| ROLE_ON{User role?}
    ROLE_ON -->|Manager| OPEN_DAY[Open Day via Finance]
    OPEN_DAY --> WS
    ROLE_ON -->|Cashier| BLOCK_ON["⛔ Blocked - Contact manager"]

    %% Offline path
    MODE -->|Offline| PIN[PIN Auth]
    PIN --> LOCAL_BOOT[Local Bootstrap]
    LOCAL_BOOT --> GATE2{Branch Financial Day Gate}
    GATE2 -->|"Provisional Branch Financial Day exists"| READY_OFF["✅ Ready - Offline mode"]
    GATE2 -->|"No Branch Financial Day"| ROLE_OFF{User role?}
    ROLE_OFF -->|Manager| PROV[Open provisional Branch Financial Day]
    PROV --> READY_OFF
    ROLE_OFF -->|Cashier| BLOCK_OFF["⛔ Blocked - Contact manager"]

    %% During operation
    READY_ON -->|"Loses connectivity"| SWITCH["⚠️ Offline indicator — queue operations"]
    SWITCH -->|"Connectivity returns"| REAUTH[Re-auth → Sync → Resume online]
    REAUTH --> READY_ON

    %% Session end
    READY_ON --> END[Session End]
    READY_OFF --> END
    END --> CLOSE_SESSION[Close money session]
    CLOSE_SESSION --> WARN{"Pending operations?"}
    WARN -->|Yes| WARN_MSG["Warn: X operations pending sync"]
    WARN -->|No| SIGNOUT
    WARN_MSG --> SIGNOUT[Sign out — clear JWT, keep PIN cache]

    style READY_ON fill:#c8e6c9,stroke:#4CAF50
    style READY_OFF fill:#fff9c4,stroke:#FFC107
    style BLOCK_ON fill:#ffcdd2,stroke:#f44336
    style BLOCK_OFF fill:#ffcdd2,stroke:#f44336
```

---

## Catalog Caching with ETag

```kotlin
suspend fun fetchCatalog(branchId: String): CatalogSnapshot {
    val currentEtag = localDb.syncMetadataDao().getCatalogEtag()
    
    val response = commerceApi.getCatalogSnapshot(
        branchId = branchId,
        ifNoneMatch = currentEtag  // HTTP header: If-None-Match
    )
    
    return when (response.code()) {
        200 -> {
            // Catalog changed — update local DB
            val catalog = response.body()!!
            localDb.productDao().replaceAll(catalog.products)
            localDb.syncMetadataDao().setCatalogEtag(response.headers()["ETag"])
            catalog
        }
        304 -> {
            // Catalog unchanged — use local cache
            CatalogSnapshot(
                products = localDb.productDao().getAllActive(),
                fromCache = true
            )
        }
        else -> throw CatalogFetchException(response.code())
    }
}
```

This avoids re-downloading the entire catalog when nothing has changed — critical for bootstrap speed and bandwidth efficiency.

# POS Android — Real-Time Updates

> **Version:** 3.0 (Refined — Login Review)
> **Date:** 2026-06-09

---

## Overview

The POS uses a **WebSocket connection** as a **notification-only signal channel**. WebSocket messages carry no business data — they tell the POS "something changed." The POS then fetches the actual data via standard HTTP through the Gateway.

This pattern ensures:

- **Single source of truth**: REST API is the only data format. No dual serialization.
- **Full Gateway pipeline**: Every data fetch goes through JWT, PoP, nonce, rate limiting, logging, tracing.
- **Testability**: REST endpoints are independently testable without a live WebSocket.
- **Bandwidth efficiency**: WS messages are ~100-byte notifications, not full entity payloads.
- **Cache-friendly**: HTTP fetches use ETag/If-None-Match naturally.
- **Debouncing**: Rapid notifications (e.g., bulk catalog update) collapse into a single HTTP fetch.

When WebSocket is unavailable, the POS falls back to periodic polling.

---

## WebSocket Connection

### Connection Establishment

```
After successful bootstrap:
  1. POS opens WebSocket connection:
     ws://gateway/ws/pos?token={jwt}&device_id={deviceId}&branch_id={branchId}
  
  2. Gateway validates JWT and routes to Commerce Service (POS BFF module)
  
  3. Server registers device subscription:
     - Branch events (bfd.*, money.*, catalog.*)
     - Device-specific events (sync results, approval responses)
     - Staff-specific events (approval requests for managers)
```

### Connection Lifecycle

```kotlin
class WebSocketClient(
    private val tokenProvider: TokenProvider,
    private val connectivityMonitor: ConnectivityMonitor
) {
    private val _connectionState = MutableStateFlow<WsState>(WsState.Disconnected)
    val connectionState: StateFlow<WsState> = _connectionState.asStateFlow()
    
    private val _notifications = MutableSharedFlow<EventNotification>()
    val notifications: SharedFlow<EventNotification> = _notifications.asSharedFlow()
    
    fun connect() {
        val token = tokenProvider.getAccessToken()
        val url = "$WS_BASE_URL?token=$token&device_id=$deviceId&branch_id=$branchId"
        
        okHttpClient.newWebSocket(
            Request.Builder().url(url).build(),
            object : WebSocketListener() {
                override fun onOpen(ws: WebSocket, response: Response) {
                    _connectionState.value = WsState.Connected
                }
                
                override fun onMessage(ws: WebSocket, text: String) {
                    val notification = json.decodeFromString<EventNotification>(text)
                    scope.launch { _notifications.emit(notification) }
                }
                
                override fun onFailure(ws: WebSocket, t: Throwable, response: Response?) {
                    _connectionState.value = WsState.Disconnected
                    scheduleReconnect()
                }
                
                override fun onClosed(ws: WebSocket, code: Int, reason: String) {
                    _connectionState.value = WsState.Disconnected
                }
            }
        )
    }
    
    private fun scheduleReconnect() {
        val delay = calculateBackoff(reconnectAttempt++)
        handler.postDelayed({ 
            if (connectivityMonitor.isOnline.value) connect() 
        }, delay)
    }
    
    private fun calculateBackoff(attempt: Int): Long {
        val base = 1000L * (1 shl attempt.coerceAtMost(6)) // 1s, 2s, 4s, ... 64s max
        val jitter = Random.nextLong(0, base / 2)
        return base + jitter
    }
}

sealed interface WsState {
    data object Connected : WsState
    data object Connecting : WsState
    data object Disconnected : WsState
}
```

---

## Notification Envelope

All WebSocket messages are lightweight **notifications**, not data payloads:

```json
{
  "event_id": "evt-019e43d5-...",
  "type": "BFD_STATE_CHANGED",
  "entity_type": "BFD",
  "entity_id": "bfd-2026-06-09-branch-007",
  "action": "CLOSED",
  "branch_id": "branch-007",
  "timestamp": "2026-06-09T17:05:00Z"
}
```

**No `payload` field.** The notification tells the POS *what* changed, not the new state. The POS fetches the actual data via HTTP.

### Notification Types

| Notification Type | Entity Type | Triggers HTTP Fetch To | Target Service |
|-------------------|-------------|----------------------|----------------|
| `BFD_STATE_CHANGED` | BFD | `GET /api/v1/bfd/current?branch_id={id}` | Finance |
| `PRODUCT_PRICE_CHANGED` | Product | `GET /api/v1/products/{id}` | Commerce |
| `PRODUCT_UPDATED` | Product | `GET /api/v1/products/{id}` | Commerce |
| `PRODUCT_DEACTIVATED` | Product | `GET /api/v1/products/{id}` | Commerce |
| `PRODUCT_CREATED` | Product | `GET /api/v1/products/{id}` | Commerce |
| `CATALOG_BULK_UPDATE` | Catalog | `GET /api/v1/products/catalog-snapshot` (ETag) | Commerce |
| `APPROVAL_REQUIRED` | Approval | `GET /api/v1/approvals/{id}` | Finance |
| `APPROVAL_DECIDED` | Approval | `GET /api/v1/approvals/{id}` | Finance |
| `SYNC_BATCH_COMPLETED` | SyncBatch | `GET /api/v1/sync/status?batch_id={id}` | Commerce |
| `MONEY_POSITION_UPDATED` | MoneyPosition | `GET /api/v1/money/position?branch_id={id}` | Finance |
| `STAFF_DEACTIVATED` | Staff | **Immediate local action** (see below) | — |
| `STAFF_PERMISSIONS_CHANGED` | Staff | `GET /api/v1/staff/{id}/profile` | Identity |
| `BRANCH_CONFIG_UPDATED` | BranchConfig | `GET /api/v1/branches/{id}/config` | Identity |
| `DEVICE_REVOKED` | Device | **Immediate local action** (see below) | — |
| `BFD_CLOSING` | BFD | **Immediate local action** — show "last call" banner, disable session-open + cash-in/out (v2.1) | — |
| `SESSION_FORCE_CLOSED` | MoneySession | **Immediate local action** — lock session screen, show manager message (v2.1) | — |
| `ORDER_STATUS_CHANGED` | Order | `GET /api/v1/orders/{id}` → refresh `orders_cache` (v2.1) | Fulfillment |
| `PRODUCTION_JOB_ASSIGNED` | ManufacturingJob | `GET /api/v1/manufacturing/queue?branch_id={id}` (v2.1) | Fulfillment |
| `CUSTOMER_DIRECTORY_CHANGED` | Customer | Delta pull, `categories=customers` (v2.1) | Customer via Sync |

### Immediate-Action Notifications (No Fetch)

Two notification types trigger local security actions without an HTTP fetch:

| Notification | Action | Reason |
|-------------|--------|--------|
| `STAFF_DEACTIVATED` (current user) | Clear session, show login screen | Security: revoked staff must not continue operating |
| `DEVICE_REVOKED` | Clear all tokens, show "Device revoked" screen | Security: compromised device must stop immediately |

For `STAFF_DEACTIVATED` of a *different* staff member (not the current user), the POS removes that staff from `cached_credentials` (they can no longer PIN-auth on this device).

---

## Event Dispatcher (Notification → Fetch)

```kotlin
class EventDispatcher(
    private val webSocketClient: WebSocketClient,
    private val fetchCoordinator: FetchCoordinator,
    private val localDb: HawkDatabase,
    private val sessionManager: SessionManager,
    private val notificationManager: PosNotificationManager
) {
    fun startListening() {
        scope.launch {
            webSocketClient.notifications.collect { notification ->
                handleNotification(notification)
            }
        }
    }
    
    private suspend fun handleNotification(notification: EventNotification) {
        when (notification.type) {
            // === Fetch-on-Notify events ===
            "BFD_STATE_CHANGED" -> 
                fetchCoordinator.fetchBfdState(notification.branchId)
            
            "PRODUCT_PRICE_CHANGED",
            "PRODUCT_UPDATED",
            "PRODUCT_CREATED" -> 
                fetchCoordinator.fetchProduct(notification.entityId)
                
            "PRODUCT_DEACTIVATED" -> 
                fetchCoordinator.fetchProduct(notification.entityId)
                
            "CATALOG_BULK_UPDATE" -> 
                fetchCoordinator.fetchCatalogSnapshot(notification.branchId)
                
            "APPROVAL_REQUIRED" -> 
                fetchCoordinator.fetchApproval(notification.entityId)
                
            "APPROVAL_DECIDED" -> 
                fetchCoordinator.fetchApproval(notification.entityId)
                
            "SYNC_BATCH_COMPLETED" -> 
                fetchCoordinator.fetchSyncStatus(notification.entityId)
                
            "MONEY_POSITION_UPDATED" -> 
                fetchCoordinator.fetchMoneyPosition(notification.branchId)
                
            "STAFF_PERMISSIONS_CHANGED" -> 
                fetchCoordinator.fetchStaffProfile(notification.entityId)
                
            "BRANCH_CONFIG_UPDATED" -> 
                fetchCoordinator.fetchBranchConfig(notification.branchId)
            
            // === Immediate-Action events (no fetch) ===
            "STAFF_DEACTIVATED" -> handleStaffDeactivated(notification)
            "DEVICE_REVOKED" -> handleDeviceRevoked(notification)
            
            else -> logUnknownNotification(notification)
        }
    }
    
    private suspend fun handleStaffDeactivated(notification: EventNotification) {
        if (notification.entityId == sessionManager.currentStaffId) {
            // Current user deactivated — force logout
            sessionManager.forceLogout(reason = "Staff account deactivated")
        } else {
            // Different staff — remove from local credentials cache
            localDb.credentialDao().markDeactivated(notification.entityId)
        }
    }
    
    private suspend fun handleDeviceRevoked(notification: EventNotification) {
        sessionManager.forceLogout(reason = "Device has been revoked")
        // Clear all cached credentials and tokens
        localDb.credentialDao().clearAll()
        tokenProvider.clearAll()
    }
}
```

---

## Fetch Coordinator (Debouncing + HTTP Calls)

The FetchCoordinator manages the actual HTTP calls triggered by notifications. It handles **debouncing** (multiple rapid notifications collapse into one fetch) and **deduplication** (same entity won't be fetched twice simultaneously).

```kotlin
class FetchCoordinator(
    private val financeApi: FinanceApiClient,
    private val commerceApi: CommerceApiClient,
    private val identityApi: IdentityApiClient,
    private val syncApi: SyncApiClient,
    private val localDb: HawkDatabase,
    private val notificationManager: PosNotificationManager
) {
    // Debounce window: notifications within this window are collapsed
    private val debounceMs = 500L
    
    // Track in-flight fetches to prevent duplicate calls
    private val inFlight = ConcurrentHashMap<String, Job>()
    
    suspend fun fetchBfdState(branchId: String) {
        debouncedFetch("bfd:$branchId") {
            val bfd = financeApi.getBfdCurrent(branchId)
            localDb.bfdDao().upsert(bfd)
            // UI auto-updates via Room Flow observation
        }
    }
    
    suspend fun fetchProduct(productId: String) {
        debouncedFetch("product:$productId") {
            val product = commerceApi.getProduct(productId)
            localDb.productDao().upsert(product)
            
            // Check if product is in any active draft sale
            val activeSales = localDb.salesDao().getActiveDraftsWithProduct(productId)
            if (activeSales.isNotEmpty() && product.priceChanged) {
                notificationManager.showPriceChangeWarning(
                    productId = productId,
                    productName = product.name,
                    oldPrice = product.previousPrice,
                    newPrice = product.price,
                    affectedSaleCount = activeSales.size
                )
            }
        }
    }
    
    suspend fun fetchCatalogSnapshot(branchId: String) {
        // Debounce aggressively for bulk updates — many product notifications
        // collapse into a single catalog snapshot fetch
        debouncedFetch("catalog:$branchId", debounceMs = 2000L) {
            val currentEtag = localDb.syncMetadataDao().getCatalogEtag()
            val response = commerceApi.getCatalogSnapshot(branchId, ifNoneMatch = currentEtag)
            
            when (response.code()) {
                200 -> {
                    localDb.productDao().replaceAll(response.body()!!.products)
                    localDb.syncMetadataDao().setCatalogEtag(response.headers()["ETag"])
                }
                304 -> { /* unchanged, no action */ }
            }
        }
    }
    
    suspend fun fetchApproval(approvalId: String) {
        debouncedFetch("approval:$approvalId") {
            val approval = financeApi.getApproval(approvalId)
            
            when (approval.status) {
                "PENDING" -> notificationManager.showApprovalRequest(approval)
                "APPROVED" -> notificationManager.showApprovalDecided(approval, approved = true)
                "REJECTED" -> notificationManager.showApprovalDecided(approval, approved = false)
            }
        }
    }
    
    suspend fun fetchSyncStatus(batchId: String) {
        debouncedFetch("sync:$batchId") {
            val status = syncApi.getStatus(batchId)
            
            for (result in status.results) {
                when (result.status) {
                    "ACCEPTED" -> {
                        localDb.operationsDao().markSynced(
                            result.clientOperationId, result.serverEntityId
                        )
                        result.mappings?.let { applyIdMappings(it) }
                    }
                    "REJECTED" -> {
                        localDb.operationsDao().markRejected(
                            result.clientOperationId, result.reason
                        )
                        notificationManager.showRejectedOperation(
                            result.clientOperationId, result.reason
                        )
                    }
                    "FLAGGED" -> {
                        localDb.operationsDao().markFlagged(
                            result.clientOperationId, result.serverEntityId
                        )
                        notificationManager.showFlaggedOperation(result.clientOperationId)
                    }
                }
            }
        }
    }
    
    suspend fun fetchMoneyPosition(branchId: String) {
        debouncedFetch("money:$branchId") {
            val position = financeApi.getMoneyPosition(branchId)
            localDb.moneyPositionDao().upsert(position)
        }
    }
    
    suspend fun fetchStaffProfile(staffId: String) {
        debouncedFetch("staff:$staffId") {
            val profile = identityApi.getStaffProfile(staffId)
            localDb.credentialDao().updateFromProfile(staffId, profile)
        }
    }
    
    suspend fun fetchBranchConfig(branchId: String) {
        debouncedFetch("config:$branchId") {
            val config = identityApi.getBranchConfig(branchId)
            localDb.branchConfigDao().update(config)
        }
    }
    
    /**
     * Debounced fetch: if the same key is requested again within the debounce window,
     * the previous pending fetch is cancelled and reset. Only the last request fires.
     * Prevents duplicate concurrent fetches for the same entity.
     */
    private suspend fun debouncedFetch(
        key: String, 
        debounceMs: Long = this.debounceMs,
        block: suspend () -> Unit
    ) {
        inFlight[key]?.cancel()
        inFlight[key] = scope.launch {
            delay(debounceMs)
            try {
                block()
            } catch (e: Exception) {
                // Log but don't crash — data will be refreshed on next notification or TTL
                log.warn("Fetch failed for $key: ${e.message}")
            } finally {
                inFlight.remove(key)
            }
        }
    }
}
```

---

## Approval Workflow via Notification + Fetch

**Online approval flow (manager on separate device):**

```
Cashier Device                    Server                    Manager Device
     │                              │                            │
     │ POST /approvals/request      │                            │
     │ { type: VOID, sale_id: ... } │                            │
     │─────────────────────────────→│                            │
     │                              │                            │
     │                              │ WS notification:           │
     │                              │ { type: APPROVAL_REQUIRED, │
     │                              │   entity_id: "appr-123" }  │
     │                              │───────────────────────────→│
     │                              │                            │
     │                              │ GET /approvals/appr-123    │  ← fetch full details
     │                              │←───────────────────────────│
     │                              │───────────────────────────→│
     │                              │                            │ Manager sees
     │                              │                            │ approval prompt
     │                              │                            │
     │                              │ POST /approvals/appr-123/  │
     │                              │ approve                    │
     │                              │←───────────────────────────│
     │                              │                            │
     │ WS notification:             │                            │
     │ { type: APPROVAL_DECIDED,    │                            │
     │   entity_id: "appr-123" }    │                            │
     │←─────────────────────────────│                            │
     │                              │                            │
     │ GET /approvals/appr-123      │  ← fetch decision          │
     │─────────────────────────────→│                            │
     │←─────────────────────────────│                            │
     │ Show: "Void approved"        │                            │
```

---

## Cache Invalidation Strategy

The POS uses **notification-triggered fetches with TTL fallback**:

```
Primary:   WebSocket notification → HTTP fetch → update local cache
Secondary: ETag-based conditional GET on bootstrap → detect changes missed during disconnect
Tertiary:  TTL expiry → force refresh after configurable staleness threshold
```

### Invalidation by Data Type

| Data | Primary (WS Notification → Fetch) | Secondary (ETag) | TTL Fallback |
|------|-----------------------------------|-------------------|-------------|
| Products/Prices | `PRODUCT_*` → `GET /products/{id}` | Catalog ETag on bootstrap | 72h (warn-only) |
| BFD State | `BFD_STATE_CHANGED` → `GET /bfd/current` | BFD endpoint on bootstrap | 30s staleness check |
| Staff Permissions | `STAFF_PERMISSIONS_CHANGED` → `GET /staff/{id}/profile` | Profile fetch during login | 48h (credential age) |
| Branch Config | `BRANCH_CONFIG_UPDATED` → `GET /branches/{id}/config` | Config endpoint on bootstrap | 24h |
| Money Position | `MONEY_POSITION_UPDATED` → `GET /money/position` | Money endpoint on bootstrap | Display-only, no TTL |
| Approvals | `APPROVAL_*` → `GET /approvals/{id}` | — | — (event-driven only) |
| Sync Results | `SYNC_BATCH_COMPLETED` → `GET /sync/status` | — | Polling fallback (see below) |

---

## Fallback Polling

When WebSocket is unavailable (connection failed, behind restrictive firewall), the POS falls back to periodic polling. The polling fetches the same HTTP endpoints — the only difference is the trigger mechanism.

```kotlin
class FallbackPoller(
    private val fetchCoordinator: FetchCoordinator,
    private val syncApi: SyncApiClient,
    private val localDb: HawkDatabase
) {
    private var pollingJob: Job? = null
    
    fun startPolling() {
        pollingJob = scope.launch {
            while (isActive) {
                try {
                    // Poll for BFD state (critical)
                    fetchCoordinator.fetchBfdState(currentBranchId)
                    
                    // Poll for sync results (if any batches pending)
                    val pendingBatches = localDb.syncMetadataDao().getPendingBatchIds()
                    for (batchId in pendingBatches) {
                        fetchCoordinator.fetchSyncStatus(batchId)
                    }
                    
                    // Poll for pull updates (catches product/staff/config changes)
                    val lastSeq = localDb.syncMetadataDao().getLastPullSequence()
                    val pull = syncApi.pull(sinceSequence = lastSeq)
                    for (update in pull.updates) {
                        applyUpdate(update)
                    }
                    localDb.syncMetadataDao().setLastPullSequence(pull.currentSequence)
                    
                } catch (e: Exception) {
                    // Log and continue polling
                }
                
                delay(30_000) // Poll every 30 seconds
            }
        }
    }
    
    fun stopPolling() {
        pollingJob?.cancel()
    }
}
```

### WebSocket vs Polling Decision

```kotlin
class RealtimeManager(
    private val webSocketClient: WebSocketClient,
    private val fallbackPoller: FallbackPoller
) {
    fun start() {
        scope.launch {
            webSocketClient.connectionState.collect { state ->
                when (state) {
                    WsState.Connected -> {
                        fallbackPoller.stopPolling()
                    }
                    WsState.Disconnected -> {
                        // Start polling after WebSocket fails to reconnect
                        delay(10_000) // Give WebSocket time to reconnect
                        if (webSocketClient.connectionState.value == WsState.Disconnected) {
                            fallbackPoller.startPolling()
                        }
                    }
                    WsState.Connecting -> { /* wait */ }
                }
            }
        }
        
        webSocketClient.connect()
    }
}
```

---

## Heartbeat & Keep-Alive

```
Client sends PING every 30 seconds:
  { "type": "PING", "timestamp": "2026-06-09T10:00:30Z" }

Server responds PONG:
  { "type": "PONG", "timestamp": "2026-06-09T10:00:30Z" }

If no PONG received within 10 seconds:
  -> Mark connection as stale
  -> Close and reconnect with backoff
```

---

## Connection Recovery

```
On WebSocket disconnect:
  1. Immediately mark UI as "Connection lost"
  2. Attempt reconnect with exponential backoff:
     1s -> 2s -> 4s -> 8s -> 16s -> 32s -> 64s (max)
     + random jitter (0 to half of interval)
  3. On reconnect:
     a. Send last-known sequence number
     b. Server sends any missed notification IDs since that sequence
     c. POS fetches current state for each missed notification via HTTP
     d. UI removes "Connection lost" indicator
  4. If reconnect fails for > 2 minutes:
     a. Start fallback polling
     b. Show "Real-time updates unavailable" indicator
  5. Continue WebSocket reconnect attempts in background
```

---

## Design Decision: Why Notification-Only WebSocket?

| Concern | Data-Push WebSocket | Notification + Fetch (chosen) |
|---------|---------------------|-------------------------------|
| **Data format** | Dual formats: REST API + WS payload. Must keep both in sync. | Single format: REST API only. |
| **Gateway pipeline** | WS data bypasses Gateway auth filters (PoP, nonce, rate limiting). | Every fetch goes through full Gateway pipeline. |
| **Testing** | Need live WS connection to test event payloads. | REST endpoints are independently testable. |
| **Caching** | No HTTP caching possible. Server pushes full payload every time. | ETag, If-None-Match, conditional GETs work naturally. |
| **Bandwidth** | Full entity payloads on every event (~1-10 KB per message). | ~100-byte notification + fetch only if needed. |
| **Debouncing** | Client must deduplicate overlapping events. | Client debounces notifications, one fetch covers all. |
| **Latency** | Single hop (~50ms). | Notification + fetch (~100-200ms). Negligible for POS UX. |
| **Complexity** | POS BFF must query/project entities for WS payload. | POS BFF only relays "something happened" — simpler. |
| **Audit trail** | WS data pushes not logged as API calls. | Every fetch is a logged API call with correlation ID. |

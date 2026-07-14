# POS Android — Sync Engine

> **Version:** 3.0 (Refined — Login Review)
> **Date:** 2026-06-09

---

## Overview

The sync engine is the bridge between offline operations and the server. It manages three flows:

1. **Push** — send locally queued operations to the server
2. **Status** — check processing results for pushed batches
3. **Pull** — fetch server-side updates (product changes, staff changes, etc.)

The engine runs automatically when connectivity is restored and can also be triggered manually.

---

## Sync Engine Architecture

```kotlin
class SyncEngine(
    private val syncApi: SyncApiClient,
    private val localDb: HawkDatabase,
    private val connectivityMonitor: ConnectivityMonitor,
    private val webSocketClient: WebSocketClient
) {
    
    private val _syncState = MutableStateFlow<SyncState>(SyncState.Idle)
    val syncState: StateFlow<SyncState> = _syncState.asStateFlow()
    
    fun startSync() {
        if (_syncState.value is SyncState.InProgress) return // prevent double-sync
        
        viewModelScope.launch {
            _syncState.emit(SyncState.InProgress(phase = "push"))
            
            try {
                // Phase 1: Push offline operations
                val pushResult = pushOfflineOperations()
                _syncState.emit(SyncState.InProgress(phase = "status"))
                
                // Phase 2: Poll for processing results
                val statusResult = pollSyncStatus(pushResult.batchId)
                _syncState.emit(SyncState.InProgress(phase = "pull"))
                
                // Phase 3: Pull server updates
                val pullResult = pullServerUpdates()
                
                _syncState.emit(SyncState.Completed(
                    pushed = pushResult.operationCount,
                    accepted = statusResult.acceptedCount,
                    rejected = statusResult.rejectedCount,
                    flagged = statusResult.flaggedCount,
                    pulled = pullResult.updatesApplied
                ))
            } catch (e: Exception) {
                _syncState.emit(SyncState.Failed(reason = e.message ?: "Unknown"))
            }
        }
    }
}

sealed interface SyncState {
    data object Idle : SyncState
    data class InProgress(val phase: String) : SyncState
    data class Completed(
        val pushed: Int,
        val accepted: Int,
        val rejected: Int,
        val flagged: Int,
        val pulled: Int
    ) : SyncState
    data class Failed(val reason: String) : SyncState
}
```

---

## Phase 1: Sync Push

The device sends all `PENDING_SYNC` operations to the server in chronological order:

```
1. Query: SELECT * FROM pending_operations 
          WHERE sync_status = 'PENDING_SYNC' 
          ORDER BY local_timestamp ASC

2. Group operations into batches (max 100 per batch)

3. For each batch:
   POST /api/v1/sync/push
   Authorization: Bearer {jwt}
   X-Device-Id: device-42
   X-Branch-Id: branch-007
   
   {
     "operations": [ ... ordered by local_timestamp ... ]
   }
   
4. Server responds: 202 Accepted
   {
     "sync_batch_id": "batch-...",
     "status": "PROCESSING",
     "operations_received": N
   }
   
5. Store batch_id locally for status polling
```

### Push Ordering Rules

Operations MUST be sent in chronological order because the server processes them sequentially:

```
Correct order:
  1. BFD_PROVISIONAL_OPEN       (08:00)
  2. CASHIER_SESSION_OPEN       (08:15)
  3. CASH_SALE                  (09:00)
  4. CASH_SALE                  (09:30)
  5. VOID_SALE                  (14:00)
  6. CASHIER_SESSION_CLOSE      (17:00)
  7. BFD_PROVISIONAL_CLOSE      (17:05)

Wrong order would cause:
  - Sale before BFD open → REJECTED (no open BFD)
  - Session close before open → REJECTED (no open session)
```

### Push Batching Strategy

```kotlin
suspend fun pushOfflineOperations(): PushResult {
    val pending = localDb.operationsDao()
        .getPendingSync()
        .sortedBy { it.localTimestamp }
    
    if (pending.isEmpty()) return PushResult.empty()
    
    // Batch into chunks of max 100
    val batches = pending.chunked(100)
    val batchIds = mutableListOf<String>()
    
    for (batch in batches) {
        val response = syncApi.push(SyncPushRequest(operations = batch))
        batchIds.add(response.syncBatchId)
    }
    
    return PushResult(
        operationCount = pending.size,
        batchIds = batchIds
    )
}
```

---

## Phase 2: Sync Status

After pushing, the device polls for processing results:

```
GET /api/v1/sync/status?batch_id=batch-...
Authorization: Bearer {jwt}

Response (200):
{
  "sync_batch_id": "batch-...",
  "status": "COMPLETED",  // or "PROCESSING", "PARTIAL"
  "results": [
    {
      "client_operation_id": "BRF007-...",
      "status": "ACCEPTED",
      "server_entity_id": "bfd-2026-05-20-branch-007",
      "server_timestamp": "2026-05-20T14:00:01Z",
      "mappings": {
        "provisional_bfd_id": "BRF007-prov-...",
        "real_bfd_id": "bfd-2026-05-20-branch-007"
      }
    },
    {
      "client_operation_id": "BRF007-...",
      "status": "REJECTED",
      "reason": "BFD_ALREADY_CLOSED",
      "server_timestamp": "2026-05-20T14:00:03Z"
    }
  ]
}
```

### Status Polling Strategy

```kotlin
suspend fun pollSyncStatus(batchIds: List<String>): StatusResult {
    var allCompleted = false
    var attempts = 0
    val maxAttempts = 30
    val results = mutableListOf<OperationResult>()
    
    while (!allCompleted && attempts < maxAttempts) {
        for (batchId in batchIds) {
            val response = syncApi.getStatus(batchId)
            
            when (response.status) {
                "COMPLETED" -> {
                    results.addAll(response.results)
                    processResults(response.results)
                }
                "PROCESSING" -> {
                    // Still processing, wait and retry
                }
                "PARTIAL" -> {
                    // Some done, some pending
                    val completed = response.results.filter { it.status != "PENDING" }
                    processResults(completed)
                }
            }
        }
        
        allCompleted = batchIds.all { isCompleted(it) }
        if (!allCompleted) {
            delay(2000) // Poll every 2 seconds
            attempts++
        }
    }
    
    return StatusResult(results)
}

private suspend fun processResults(results: List<OperationResult>) {
    for (result in results) {
        when (result.status) {
            "ACCEPTED" -> {
                localDb.operationsDao().markSynced(
                    clientOperationId = result.clientOperationId,
                    serverEntityId = result.serverEntityId,
                    syncedAt = Instant.now()
                )
                // Update local ID mappings (provisional → real)
                result.mappings?.let { applyMappings(it) }
            }
            "REJECTED" -> {
                localDb.operationsDao().markRejected(
                    clientOperationId = result.clientOperationId,
                    reason = result.reason
                )
            }
            "FLAGGED" -> {
                localDb.operationsDao().markFlagged(
                    clientOperationId = result.clientOperationId,
                    serverEntityId = result.serverEntityId,
                    syncedAt = Instant.now()
                )
            }
        }
    }
}
```

### WebSocket Alternative to Polling

If WebSocket is connected, the server sends a **notification** when processing completes. The notification carries no data — it tells the POS to fetch the status via HTTP:

```
WebSocket notification:
{
  "event_id": "evt-...",
  "type": "SYNC_BATCH_COMPLETED",
  "entity_type": "SyncBatch",
  "entity_id": "batch-...",
  "branch_id": "branch-007",
  "timestamp": "2026-06-09T14:00:01Z"
}
```

On receiving this notification, the POS calls `GET /api/v1/sync/status?batch_id=batch-...` through the Gateway to fetch the actual results. This eliminates polling while keeping all data fetches through the standard HTTP pipeline. See [Real-Time Updates](08_realtime_updates.md) for the notification-only WebSocket pattern.

---

## Phase 3: Sync Pull

The device fetches updates from the server that occurred while offline:

```
GET /api/v1/sync/pull?since_sequence=42&categories=products,bfd,staff
Authorization: Bearer {jwt}
X-Device-Id: device-42
X-Branch-Id: branch-007

Response (200):
{
  "updates": [
    {
      "sequence": 43,
      "type": "PRODUCT_PRICE_CHANGED",
      "entity_id": "prod-500",
      "data": { "new_price": 12.50, "old_price": 10.00 },
      "timestamp": "2026-05-20T09:00:00Z"
    },
    {
      "sequence": 44,
      "type": "STAFF_DEACTIVATED",
      "entity_id": "staff-999",
      "timestamp": "2026-05-20T09:30:00Z"
    }
  ],
  "current_sequence": 44,
  "has_more": false
}
```

### Applying Pull Updates

```kotlin
suspend fun pullServerUpdates(): PullResult {
    val lastSequence = localDb.syncMetadataDao().getLastPullSequence()
    var updatesApplied = 0
    var hasMore = true
    
    while (hasMore) {
        val response = syncApi.pull(
            sinceSequence = lastSequence,
            categories = "products,bfd,staff,config"
        )
        
        for (update in response.updates) {
            applyUpdate(update)
            updatesApplied++
        }
        
        localDb.syncMetadataDao().setLastPullSequence(response.currentSequence)
        hasMore = response.hasMore
    }
    
    return PullResult(updatesApplied)
}

private suspend fun applyUpdate(update: SyncUpdate) {
    when (update.type) {
        "PRODUCT_PRICE_CHANGED" -> {
            localDb.productDao().updatePrice(
                productId = update.entityId,
                newPrice = update.data.getDecimal("new_price")
            )
        }
        "PRODUCT_DEACTIVATED" -> {
            localDb.productDao().deactivate(update.entityId)
        }
        "STAFF_DEACTIVATED" -> {
            localDb.credentialDao().markDeactivated(update.entityId)
        }
        "STAFF_PERMISSIONS_CHANGED" -> {
            localDb.credentialDao().updatePermissions(
                staffId = update.entityId,
                permissions = update.data.getString("permissions")
            )
        }
        "BFD_CLOSED" -> {
            localDb.bfdDao().updateStatus(update.entityId, "CLOSED")
        }
        "BRANCH_CONFIG_UPDATED" -> {
            localDb.branchConfigDao().update(update.data.toConfig())
        }
    }
}
```

### Paginated Pull

If many updates accumulated while offline, the pull is paginated:

```
Request 1: GET /sync/pull?since_sequence=42&limit=100
Response: { updates: [...100 items...], current_sequence: 142, has_more: true }

Request 2: GET /sync/pull?since_sequence=142&limit=100
Response: { updates: [...30 items...], current_sequence: 172, has_more: false }
```

---

## Conflict Resolution

| Conflict Type | Resolution Strategy | Authority |
|---------------|---------------------|-----------|
| Product price changed while offline | Sale accepted at device price. Flagged if price difference exceeds configurable threshold. | Server |
| BFD closed while device offline | Operations after BFD close time are REJECTED | Server |
| Staff permissions revoked while offline | Operations ACCEPTED but FLAGGED for audit (were valid when performed) | Server + Audit |
| Duplicate sync push (network retry) | Deduplicated via `client_operation_id` (idempotency key) | Server |
| Same sale edited on two devices | Cannot happen — sales are device-bound (`device_id` + local sale ID) | N/A |
| Provisional BFD conflict (two devices opened same day) | First sync creates real BFD. Second maps to same real BFD. | Server (first-writer-wins for BFD) |
| Two managers close BFD offline | First sync creates authoritative close + snapshot. Second rejected. | Server |
| Staff deactivated while operating offline | Operations accepted, FLAGGED. Manager must review. | Server + Audit |
| Duplicate customer quick-enroll (same phone, two devices) — v2.1 | First-processed wins; second returns `applied_as_existing` with winner's `customer_id`; both sales re-point silently | Server (dedup by phone hash) |
| Cash payment on an order cancelled while offline — v2.1 | Operation REJECTED → flagged for manager (refund workflow) | Server |
| Handover on an order not READY server-side — v2.1 | Applied + FLAGGED (physical handover already happened — facts win, review follows) | Server + Audit |
| Production update for a cancelled order — v2.1 | Status op rejected + flagged; produced/waste stock movements still recorded (append-only facts) | Server + Audit |
| Ops from a force-closed session — v2.1 | Routed to the BFD exception queue for managerial reconciliation | Server + Manager |

### ID Mapping After Sync

When provisional IDs are mapped to real server IDs, the POS updates all local references:

```kotlin
private suspend fun applyMappings(mappings: Map<String, String>) {
    for ((provisionalId, realId) in mappings) {
        when {
            provisionalId.contains("prov") -> {
                // BFD mapping
                localDb.bfdDao().mapProvisionalToReal(provisionalId, realId)
                localDb.operationsDao().updateBfdId(provisionalId, realId)
                localDb.salesDao().updateBfdId(provisionalId, realId)
            }
            provisionalId.contains("sess") -> {
                // Session mapping
                localDb.moneySessionDao().mapProvisionalToReal(provisionalId, realId)
                localDb.operationsDao().updateSessionId(provisionalId, realId)
            }
            provisionalId.contains("cust") -> {
                // v2.1: Customer mapping (offline quick-enroll → real/deduped id)
                localDb.customerDao().mapProvisionalToReal(provisionalId, realId)
                localDb.salesDao().updateCustomerId(provisionalId, realId)
                localDb.ordersDao().updateCustomerId(provisionalId, realId)
            }
            provisionalId.contains("ord") -> {
                // v2.1: Order mapping (offline order-creating sale → real order)
                localDb.ordersDao().mapProvisionalToReal(provisionalId, realId)
                localDb.operationsDao().updateOrderId(provisionalId, realId)
            }
        }
    }
}
```

---

## Thundering Herd Mitigation

When internet returns after an outage, many devices reconnect simultaneously.

### Client-Side: Jittered Reconnect

```kotlin
fun scheduleSync() {
    val jitterMs = Random.nextLong(0, 45_000) // 0-45 seconds
    handler.postDelayed({ startSync() }, jitterMs)
}
```

### Server-Side Protections

1. **Kafka Sync Inbox**: `/sync/push` writes directly to Kafka (202 Accepted), no synchronous processing
2. **Partition by branch_id**: Operations for same branch processed in order, different branches in parallel
3. **Rate limiting**: Gateway limits sync requests per branch (10 req/s replenish, 20 burst)
4. **Bootstrap vs Operations Separation**:
   - Product catalog: CDN/Redis cached with ETag support (heavy reads)
   - Sync push: lightweight writes to Kafka queue
   - Sync pull: delta updates (small payloads)

---

## Sync Retry Logic

```kotlin
suspend fun <T> withRetry(
    maxAttempts: Int = 3,
    initialDelay: Long = 1000,
    maxDelay: Long = 30000,
    factor: Double = 2.0,
    block: suspend () -> T
): T {
    var currentDelay = initialDelay
    var lastException: Exception? = null
    
    repeat(maxAttempts) { attempt ->
        try {
            return block()
        } catch (e: IOException) {
            lastException = e
            if (attempt < maxAttempts - 1) {
                delay(currentDelay)
                currentDelay = (currentDelay * factor).toLong().coerceAtMost(maxDelay)
            }
        } catch (e: HttpException) {
            when (e.code()) {
                401 -> throw AuthExpiredException() // Don't retry, re-auth needed
                409 -> throw ConflictException(e)   // Don't retry, conflict
                422 -> throw ValidationException(e) // Don't retry, invalid data
                429 -> {
                    // Rate limited — use Retry-After header
                    val retryAfter = e.response()?.headers()?.get("Retry-After")?.toLongOrNull() ?: 5
                    delay(retryAfter * 1000)
                }
                in 500..599 -> {
                    lastException = e
                    if (attempt < maxAttempts - 1) {
                        delay(currentDelay)
                        currentDelay = (currentDelay * factor).toLong().coerceAtMost(maxDelay)
                    }
                }
                else -> throw e
            }
        }
    }
    
    throw SyncRetryExhaustedException(lastException)
}
```

### Retry Behavior by Error Type

| Error | Retry? | Action |
|-------|--------|--------|
| Network timeout | YES (max 3) | Exponential backoff: 1s → 2s → 4s |
| HTTP 401 | NO | Trigger re-authentication |
| HTTP 409 | NO | Show conflict to manager |
| HTTP 422 | NO | Show validation error |
| HTTP 429 | YES | Wait for `Retry-After` header value |
| HTTP 5xx | YES (max 3) | Exponential backoff |
| All retries exhausted | NO | Queue stays PENDING_SYNC, retry on next sync cycle |

---

## Sync Lifecycle Events

The sync engine emits events that the UI observes:

```kotlin
sealed interface SyncEvent {
    data object SyncStarted : SyncEvent
    data class PushProgress(val sent: Int, val total: Int) : SyncEvent
    data class PushCompleted(val batchCount: Int) : SyncEvent
    data class StatusUpdate(val accepted: Int, val rejected: Int, val pending: Int) : SyncEvent
    data class PullProgress(val applied: Int) : SyncEvent
    data class SyncCompleted(val summary: SyncSummary) : SyncEvent
    data class SyncFailed(val phase: String, val reason: String) : SyncEvent
    data class OperationRejected(val operation: PendingOperation, val reason: String) : SyncEvent
}
```

The UI uses these to show progress indicators, completion notifications, and manager alerts for rejected/flagged operations.

---

## Background Sync

The sync engine also runs periodic background checks:

```kotlin
class SyncWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {
    
    override suspend fun doWork(): Result {
        if (!connectivityMonitor.isOnline.value) return Result.retry()
        
        val pendingCount = localDb.operationsDao().getPendingSyncCount()
        if (pendingCount == 0) return Result.success()
        
        return try {
            syncEngine.startSync()
            Result.success()
        } catch (e: Exception) {
            if (runAttemptCount < 5) Result.retry() else Result.failure()
        }
    }
}

// Scheduled via WorkManager
val syncRequest = PeriodicWorkRequestBuilder<SyncWorker>(
    repeatInterval = 15, repeatIntervalTimeUnit = TimeUnit.MINUTES,
    flexInterval = 5, flexTimeUnit = TimeUnit.MINUTES
).setConstraints(
    Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()
).build()
```

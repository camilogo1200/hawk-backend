# POS Android — App Architecture

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Architecture Pattern

The POS app follows a **layered offline-first architecture** with clear separation between:

1. **UI Layer** — Compose/Views, ViewModels, navigation
2. **Domain Layer** — Business logic, use cases, models (pure Kotlin, no Android dependencies)
3. **Data Layer** — Repositories, local database (Room), remote API clients, sync engine

```
┌──────────────────────────────────────────────────┐
│                    UI LAYER                       │
│  Jetpack Compose / XML Views                     │
│  ViewModels (StateFlow, lifecycle-aware)          │
│  Navigation (single-activity, Compose Nav)        │
└──────────────────────┬───────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────┐
│                  DOMAIN LAYER                     │
│  Use Cases (business logic)                       │
│  Domain Models (Sale, Product, Session, etc.)     │
│  Repository Interfaces                            │
│  Pure Kotlin — no Android or framework imports    │
└──────────────────────┬───────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────┐
│                   DATA LAYER                      │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────┐│
│  │ Room DB     │  │ Remote API   │  │ Sync     ││
│  │ (SQLite)    │  │ (Retrofit/   │  │ Engine   ││
│  │             │  │  Ktor)       │  │          ││
│  │ - Products  │  │              │  │ - Push   ││
│  │ - Sales     │  │ - Commerce   │  │ - Pull   ││
│  │ - Sessions  │  │ - Finance    │  │ - Status ││
│  │ - Ops Queue │  │ - Identity   │  │ - Queue  ││
│  │ - Creds     │  │ - WebSocket  │  │          ││
│  └─────────────┘  └──────────────┘  └──────────┘│
└──────────────────────────────────────────────────┘
```

---

## Local Database (Room/SQLite)

The local database is the **primary data source** for the UI. The app always reads from local storage, never directly from the network. Network responses update the local database, which then triggers UI updates via reactive queries (Flow/LiveData).

### Tables

| Table | Purpose | Sync Direction |
|-------|---------|---------------|
| `cached_credentials` | Staff PIN hashes, roles, permissions for offline auth | Server → Device (on login) |
| `cached_products` | Product catalog (id, sku, name, price, tax, category) | Server → Device (bootstrap + delta sync) |
| `cached_branch_config` | Branch settings, offline policy, receipt template | Server → Device (bootstrap) |
| `cached_bfd` | Current BFD state (real or provisional) | Server → Device + Device local (provisional) |
| `pending_operations` | Operations created offline waiting for sync | Device → Server (sync push) |
| `local_sales` | Active/draft sales on this device | Bidirectional (created locally, confirmed by server) |
| `local_money_sessions` | Current cashier session data | Bidirectional |
| `cached_snapshots` | Recent daily snapshots for reports | Server → Device (on demand) |
| `cached_customers` | Customer directory: id, name, normalized phone, counters (v2.1 — see [10_customers.md](10_customers.md)) | Server → Device (bootstrap + delta sync) |
| `provisional_customer_mappings` | Offline quick-enroll provisional → real customer ID | Device-managed (filled on sync) |
| `orders_cache` | Branch orders: status, promised date, balance (v2.1 — see [11_orders.md](11_orders.md)) | Server → Device + local optimistic updates |
| `production_jobs_cache` | Manufacturing queue for production role (v2.1 — see [12_production.md](12_production.md)) | Server → Device + queued status ops |
| `sync_metadata` | Last pull sequence, last sync timestamp | Device-managed |

### Data Flow Pattern

```
Network Response → Repository → Room Database → Flow<T> → ViewModel → UI

User Action → ViewModel → Use Case → Repository
                                         │
                              ┌──────────┤
                              ▼          ▼
                        [Online?]   [Offline?]
                              │          │
                         Remote API   Local Room
                              │     (pending_operations)
                              ▼
                         Room update
                              ▼
                         UI auto-updates via Flow
```

---

## Connectivity Management

### ConnectivityMonitor

A system service that observes network state and exposes it as a reactive stream:

```kotlin
class ConnectivityMonitor(context: Context) {
    
    val isOnline: StateFlow<Boolean>  // true when server is reachable
    val connectionType: StateFlow<ConnectionType>  // WIFI, CELLULAR, NONE
    
    // Not just network availability — also checks server reachability
    // by pinging the Gateway health endpoint periodically
    suspend fun checkServerReachable(): Boolean {
        return try {
            apiClient.healthCheck()  // GET /actuator/health
            true
        } catch (e: Exception) {
            false
        }
    }
}

enum class ConnectionType { WIFI, CELLULAR, NONE }
```

### Online/Offline Mode Transitions

```
ONLINE → OFFLINE:
  1. ConnectivityMonitor detects loss
  2. WebSocket disconnects (auto-detected)
  3. App switches to offline mode indicator in UI
  4. All write operations go to pending_operations queue
  5. Reads continue from local cache

OFFLINE → ONLINE:
  1. ConnectivityMonitor detects connectivity
  2. App verifies server reachability (health check)
  3. If JWT expired: trigger silent token refresh (or re-auth if refresh expired)
  4. Start sync engine (jittered delay: 0-45 seconds)
  5. Sync push → sync status → sync pull
  6. Re-establish WebSocket connection
  7. Switch UI back to online mode
```

---

## Security on Device

### Credential Storage

- JWT tokens stored in **Android Keystore** (hardware-backed encryption)
- PIN hashes stored in **Room database** (bcrypt hash — safe even if DB is extracted)
- Device private key (for PoP signatures) stored in **Android Keystore**

### Biometric / Lock Screen

- Device must have a screen lock enabled to use the POS app
- Optional: biometric unlock for shift start (fingerprint/face)

### Data at Rest

- Room database encrypted with **SQLCipher** (AES-256)
- All sensitive data (credentials, tokens) encrypted at rest

---

## Dependency Injection

Hilt (Dagger) for DI:

```
@Module
@InstallIn(SingletonComponent::class)
object AppModule {
    @Provides @Singleton
    fun provideDatabase(@ApplicationContext ctx: Context): HawkDatabase
    
    @Provides @Singleton
    fun provideApiClient(): HawkApiClient
    
    @Provides @Singleton
    fun provideSyncEngine(db: HawkDatabase, api: HawkApiClient): SyncEngine
    
    @Provides @Singleton
    fun provideConnectivityMonitor(@ApplicationContext ctx: Context): ConnectivityMonitor
}
```

---

## Error Handling Strategy

| Error Type | Handling |
|------------|---------|
| Network timeout | Retry with backoff (max 3). If all fail, queue operation offline. |
| HTTP 401 (unauthorized) | Attempt token refresh. If refresh fails, show login screen. |
| HTTP 409 (conflict) | Show conflict resolution UI to user. |
| HTTP 422 (validation error) | Show validation error message from server. |
| HTTP 503 (service unavailable) | Show "Service temporarily unavailable" + retry button. |
| Room write failure | Critical error — show alert, log to crash reporting. |
| Sync batch partially failed | Show per-operation results. Accepted → mark synced. Rejected → show to manager. |

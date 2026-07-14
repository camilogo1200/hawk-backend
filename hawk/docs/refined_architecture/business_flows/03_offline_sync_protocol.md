# Business Flow: Offline Sync Protocol

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20
> **Owner:** Commerce Service (POS BFF module)
> **Critical:** This document defines the core offline-first protocol for the POS Android client

---

## Overview

The POS Android client is offline-first. It must operate without server connectivity for extended periods (up to the configured `maxCredentialAge`, default 48 hours). This document defines:

1. What data is cached locally on the device
2. How offline authentication works
3. What operations are allowed offline
4. The sync protocol (push/pull) when connectivity resumes
5. Conflict resolution strategies
6. Thundering herd mitigation for mass reconnection
7. Multi-day offline scenarios

---

## 1. Local Storage (Offline Survival Kit)

The POS device maintains the following data in local storage (Android Room / SQLite):

### 1.1 Authentication Cache

```
Table: cached_credentials
─────────────────────────────────────
staff_id            UUID PK
display_name        TEXT
role                TEXT (BRANCH_MANAGER, CASHIER, etc.)
branch_id           UUID
permissions         JSON (array of permission strings)
pin_hash            TEXT (bcrypt)
cached_at           TIMESTAMP
max_offline_age     DURATION (from branch policy, default 48h)
```

**Populated when:** Staff signs in online (Keycloak auth).
**Cleared when:** Staff signs out, or credential age exceeds `max_offline_age`.

### 1.2 Product Catalog

```
Table: cached_products
─────────────────────────────────────
product_id          UUID PK
sku                 TEXT
name                TEXT
category            TEXT
price               DECIMAL
tax_rate            DECIMAL
is_active           BOOLEAN
last_synced_at      TIMESTAMP
```

**Populated when:** POS bootstrap (full catalog snapshot) or delta sync.
**Staleness tolerance:** Hours (prices rarely change mid-day).

### 1.3 Branch Configuration

```
Table: cached_branch_config
─────────────────────────────────────
branch_id           UUID PK
branch_name         TEXT
currency            TEXT (ISO 4217)
timezone            TEXT
receipt_template    TEXT
offline_policy      JSON (OfflinePolicy object)
last_synced_at      TIMESTAMP
```

### 1.4 BFD State

```
Table: cached_bfd
─────────────────────────────────────
bfd_id              TEXT (real or provisional)
branch_id           UUID
business_date       DATE
status              TEXT (OPEN, PROVISIONALLY_OPEN, CLOSED)
opened_by           UUID
opened_at           TIMESTAMP
opening_cash        DECIMAL
is_provisional      BOOLEAN
last_synced_at      TIMESTAMP
```

### 1.5 Pending Operations (Sync Queue)

```
Table: pending_operations
─────────────────────────────────────
client_operation_id TEXT PK (format: <BRANCH_ID>-<UUID>)
idempotency_key     TEXT (same as client_operation_id)
type                TEXT (CASH_SALE, CARD_SALE_TERMINAL, CASH_IN, etc.)
performed_by        UUID (staff_id)
authenticated_via   TEXT (ONLINE_JWT, LOCAL_PIN)
bfd_id              TEXT (real or provisional)
money_session_id    TEXT
device_id           UUID
local_timestamp     TIMESTAMP (device clock, untrusted by server)
data                JSON (operation-specific payload)
sync_status         TEXT (PENDING_SYNC, SYNCED, REJECTED, FLAGGED)
server_entity_id    TEXT (NULL until synced)
synced_at           TIMESTAMP (NULL until synced)
```

**Retention policy:**
- Operations marked `SYNCED` are retained for up to 30 days (configurable by user, max 30 days)
- A background cleanup job deletes `SYNCED` operations older than the configured retention
- Before the configured retention period, retrieve historical data from server via `/api/v1/sync/pull` or `/api/v1/snapshots`

### 1.6 Last Pull Sequence

```
Table: sync_metadata
─────────────────────────────────────
key                 TEXT PK
value               TEXT
─────────────────────────────────────
'last_pull_sequence' → '67'   (monotonic server sequence number)
'last_full_sync_at'  → '2026-05-19T17:00:00Z'
```

---

## 2. Offline Authentication

### 2.1 Normal Online Auth

```
Staff → POS App → Keycloak (OAuth2/OIDC) → JWT issued
POS App caches:
  - JWT (access + refresh tokens)
  - Staff profile (id, name, role, permissions)
  - PIN hash (bcrypt)
```

### 2.2 Offline Auth (No Internet)

```
Staff → POS App
  │
  ├─ Detect: no connectivity to Keycloak
  ├─ Show: "OFFLINE MODE — Enter your PIN"
  ├─ Staff enters PIN
  ├─ Verify: PIN against cached pin_hash (bcrypt)
  ├─ Check: credential_age = now - cached_at
  │   ├─ credential_age ≤ max_offline_age → ALLOWED
  │   └─ credential_age > max_offline_age → DENIED
  │       "Offline credentials expired. Internet required."
  ├─ Create local offline session:
  │   {
  │     staff_id: from cache,
  │     role: from cache,
  │     authenticated_via: "LOCAL_PIN",
  │     session_started_at: device_clock,
  │     credential_age: calculated
  │   }
  └─ Staff can now operate in offline mode
```

### 2.3 Credential Age Policy

```java
public record OfflinePolicy(
    Duration maxCredentialAge,        // default: 48h
    Duration maxCatalogAge,           // default: 72h — warn but allow
    int maxOfflineDays,               // default: 3
    Set<String> allowedOfflineOps,    // CASH_SALE, CASH_IN, CASH_OUT, CASH_REFUND
    boolean requireManagerForOffline  // default: true — manager must PIN-open the day
) {}
```

### 2.4 Tuesday-No-Internet Scenario

```
Monday: Staff signs in online. Credentials cached. BFD opened/closed normally.
Monday night: Internet dies.

Tuesday 08:00:
  Manager arrives. No internet. Not even for 1 second.
  
  1. Manager opens POS app → "No connection" detected
  2. Manager enters PIN → verified against Monday's cached hash
  3. credential_age = ~15h → within 48h limit → ALLOWED
  4. Manager opens provisional BFD (offline)
  5. Cashiers arrive, enter THEIR PINs (also cached from Monday)
  6. Each cashier opens a money session (offline)
  7. Operations proceed normally (cash sales, card sales via terminal, etc.)
  
Tuesday 18:00:
  Manager closes day locally (provisional BFD close)
  All operations saved in local sync queue

Wednesday 08:00 (still no internet):
  credential_age = ~39h → still within 48h → ALLOWED
  New provisional BFD for Wednesday
  
Thursday 08:00 (still no internet):
  credential_age = ~63h → EXCEEDS 48h → DENIED
  POS shows: "Offline credentials expired. Internet required."
  Store cannot operate without internet on Day 3+
```

---

## 3. Offline Operations — What's Allowed

| Operation | Offline? | Condition |
|-----------|----------|-----------|
| **Cash sale** | YES | No external dependency |
| **Card sale (terminal with own connectivity)** | YES | Terminal has independent network to PSP. POS records terminal receipt. |
| **Card sale (no terminal receipt)** | NO | Cannot authorize without PSP |
| **Cash-in** | YES | Local record, sync later |
| **Cash-out** | YES | Local record, sync later |
| **Void sale** | YES | Own sales only, manager PIN approval required |
| **Cash refund** | YES | Manager PIN approval, same-day sales only |
| **Card refund** | NO | PSP must process reversal |
| **Open BFD** | YES | Provisional. Manager PIN required. |
| **Close BFD** | YES | Provisional close. Authoritative close on sync. |
| **Open money session** | YES | Local record. |
| **Close money session** | YES | Local record with cash count. |
| **Product lookup** | YES | From cached catalog |
| **Price check** | YES | From cached catalog |
| **New staff creation** | NO | Must be created on server |
| **Permission changes** | NO | Server-only |
| **PIN/password change** | NO | Server-only |
| **Inter-branch transfer** | NO | Requires cross-branch coordination |

---

## 4. Client Operation ID Format

Every offline operation gets a unique identifier:

```
Format: <BRANCH_IDENTIFIER>-<GENERATED_UUID_v7>
Example: BRF001-019e43d5-2682-7207-8daa-a465c23369c7
```

- `BRANCH_IDENTIFIER`: Short code identifying the branch (e.g., `BRF001`)
- `GENERATED_UUID_v7`: UUID v7 (time-ordered) generated on the device
- This ID is also used as the `idempotency_key` for deduplication

---

## 5. Sync Protocol

### 5.1 Push — Device Sends Offline Operations to Server

```
POST /api/v1/sync/push
Authorization: Bearer {jwt}  (re-authenticated online)
X-Device-Id: device-42
X-Branch-Id: branch-007

{
  "operations": [
    {
      "client_operation_id": "BRF007-019e43d5-2682-7207-8daa-a465c23369c7",
      "idempotency_key": "BRF007-019e43d5-2682-7207-8daa-a465c23369c7",
      "type": "BFD_PROVISIONAL_OPEN",
      "performed_by": "staff-789",
      "authenticated_via": "LOCAL_PIN",
      "bfd_id": "BRF007-019e43d5-prov-...",
      "device_id": "device-42",
      "local_timestamp": "2026-05-20T08:00:00",
      "data": {
        "opening_cash": 500.00,
        "denomination_breakdown": { ... }
      }
    },
    {
      "client_operation_id": "BRF007-019e43d5-3333-7207-8daa-a465c23369c7",
      "idempotency_key": "BRF007-019e43d5-3333-7207-8daa-a465c23369c7",
      "type": "CASHIER_SESSION_OPEN",
      "performed_by": "staff-456",
      "authenticated_via": "LOCAL_PIN",
      "bfd_id": "BRF007-019e43d5-prov-...",
      "money_session_id": "BRF007-019e43d5-sess-...",
      "device_id": "device-42",
      "local_timestamp": "2026-05-20T08:15:00",
      "data": {
        "opening_cash_count": 500.00
      }
    },
    {
      "client_operation_id": "BRF007-019e43d5-4444-7207-8daa-a465c23369c7",
      "idempotency_key": "BRF007-019e43d5-4444-7207-8daa-a465c23369c7",
      "type": "CASH_SALE",
      "performed_by": "staff-456",
      "authenticated_via": "LOCAL_PIN",
      "bfd_id": "BRF007-019e43d5-prov-...",
      "money_session_id": "BRF007-019e43d5-sess-...",
      "device_id": "device-42",
      "local_timestamp": "2026-05-20T09:15:00",
      "data": {
        "items": [
          { "product_id": "prod-100", "name": "Widget A", "qty": 2, "unit_price": 25.00, "line_total": 50.00 },
          { "product_id": "prod-200", "name": "Widget B", "qty": 1, "unit_price": 100.00, "line_total": 100.00 }
        ],
        "subtotal": 150.00,
        "tax": 0.00,
        "total": 150.00,
        "payment_method": "CASH",
        "cash_received": 200.00,
        "change_given": 50.00
      }
    }
  ]
}
```

**Server response: `202 Accepted`**

```json
{
  "sync_batch_id": "batch-019e43d5-9999-...",
  "status": "PROCESSING",
  "operations_received": 3,
  "estimated_completion": "2026-05-20T14:00:05Z"
}
```

The server does NOT process synchronously. It accepts the batch into a **Kafka topic** (`sync.operations.{branch_id}`) and processes asynchronously. The device polls `/sync/status` or receives results via WebSocket.

### 5.2 Server-Side Processing

```
Kafka topic: sync.operations.branch-007 (ordered by partition)
  │
  ▼
SyncOperationProcessor (Kafka consumer)
  │
  ├─ For each operation (in order):
  │   ├─ Check idempotency_key → already processed? → return cached result
  │   ├─ Validate operation:
  │   │   ├─ Staff exists and was active at local_timestamp?
  │   │   ├─ BFD valid (real or create from provisional)?
  │   │   ├─ Product exists (for sales)?
  │   │   └─ Business rules pass?
  │   ├─ Route to appropriate service module:
  │   │   ├─ BFD_PROVISIONAL_OPEN → Finance (BFD reconciliation)
  │   │   ├─ CASHIER_SESSION_OPEN/CLOSE → Finance (Money Management)
  │   │   ├─ CASH_SALE → Commerce (create sale + payment + confirm)
  │   │   ├─ CARD_SALE_TERMINAL → Commerce (create sale + reconcile with PSP)
  │   │   ├─ CASH_IN / CASH_OUT → Finance (Money Management)
  │   │   ├─ CASH_REFUND → Commerce (refund saga)
  │   │   └─ VOID_SALE → Commerce (void saga)
  │   ├─ Record result in sync_results table
  │   └─ Publish domain events normally (same as if operation happened online)
  │
  └─ All operations for a branch processed in order (Kafka partition guarantee)
```

### 5.3 Status — Device Checks Processing Results

```
GET /api/v1/sync/status?batch_id=batch-019e43d5-9999-...
Authorization: Bearer {jwt}

Response (200):
{
  "sync_batch_id": "batch-019e43d5-9999-...",
  "status": "COMPLETED",
  "results": [
    {
      "client_operation_id": "BRF007-019e43d5-2682-...",
      "status": "ACCEPTED",
      "server_entity_id": "bfd-2026-05-20-branch-007",
      "server_timestamp": "2026-05-20T14:00:01Z",
      "mappings": {
        "provisional_bfd_id": "BRF007-019e43d5-prov-...",
        "real_bfd_id": "bfd-2026-05-20-branch-007"
      }
    },
    {
      "client_operation_id": "BRF007-019e43d5-3333-...",
      "status": "ACCEPTED",
      "server_entity_id": "session-5001",
      "server_timestamp": "2026-05-20T14:00:02Z"
    },
    {
      "client_operation_id": "BRF007-019e43d5-4444-...",
      "status": "ACCEPTED",
      "server_entity_id": "sale-10042",
      "server_timestamp": "2026-05-20T14:00:03Z"
    }
  ]
}
```

**Possible operation statuses:**

| Status | Meaning | Device Action |
|--------|---------|---------------|
| `ACCEPTED` | Operation processed successfully | Mark as `SYNCED`, store `server_entity_id` |
| `REJECTED` | Operation failed validation | Show to manager for resolution |
| `FLAGGED` | Accepted but flagged for review | Mark as `SYNCED` + show flag to manager |
| `PENDING` | Not yet processed | Poll again or wait for WebSocket push |

### 5.4 Pull — Device Fetches Server Updates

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

The device applies each update to its local Room database and stores `last_pull_sequence = 44`.

---

## 6. Conflict Resolution

| Conflict Type | Resolution | Authority |
|---------------|------------|-----------|
| **Product price changed while offline** | Server accepts the sale at the price the device had. Flagged for manager review if price difference exceeds threshold. | Server |
| **BFD closed while device offline** | Operations performed after BFD close time are REJECTED with `BFD_CLOSED_AT {time}` | Server |
| **Staff permissions revoked while offline** | Operations are ACCEPTED but FLAGGED for audit. They were valid when performed. | Server + Audit |
| **Duplicate sync push (network retry)** | Idempotent by `client_operation_id`. Server deduplicates. | Server |
| **Same sale edited on two devices** | Cannot happen — sales are device-bound (`device_id` + local sale ID) | N/A |
| **Provisional BFD conflict (two devices opened same day)** | First sync creates real BFD. Second sync maps to same real BFD. | Server (first writer wins for BFD creation) |
| **Two managers close BFD offline** | First sync creates authoritative close + snapshot. Second is rejected — already closed. | Server |

---

## 7. Thundering Herd Mitigation

When internet returns after an outage, many POS devices in a branch (or across branches) will attempt to sync simultaneously.

### 7.1 Jittered Reconnect (Client-Side)

Each device adds a random delay before initiating sync:

```java
int jitterSeconds = random.nextInt(45); // 0-45 seconds, configurable
scheduler.schedule(() -> syncEngine.startSync(), jitterSeconds, SECONDS);
```

### 7.2 Sync Inbox Queue (Server-Side)

The sync gateway does NOT process pushes synchronously. It accepts the batch into Kafka:

```
POST /sync/push → validate auth → write to Kafka → return 202 Accepted
```

Kafka partitioning by `branch_id` ensures operations for the same branch are processed in order, and different branches are processed in parallel across consumer instances.

### 7.3 Rate Limiting Per Branch

The gateway limits concurrent sync sessions per branch:

```yaml
# Spring Cloud Gateway rate limiter config
spring.cloud.gateway.routes:
  - id: sync-push
    uri: lb://hawk-commerce
    predicates:
      - Path=/api/v1/sync/push
    filters:
      - name: RequestRateLimiter
        args:
          redis-rate-limiter.replenishRate: 10   # 10 requests/second per branch
          redis-rate-limiter.burstCapacity: 20
          key-resolver: "#{@branchKeyResolver}"
```

### 7.4 Bootstrap vs. Operations Separation

Separate endpoints for heavy reads vs. lightweight writes:

| Endpoint | Payload | Caching |
|----------|---------|---------|
| `/api/v1/products/catalog-snapshot` | Full product catalog (heavy) | CDN/Redis cached, ETag support |
| `/api/v1/sync/push` | Offline operations (lightweight) | No cache — goes to Kafka |
| `/api/v1/sync/pull` | Delta updates (small) | No cache — real-time |

Product catalog can be served from a cache/CDN. Operations go to the sync queue. This prevents heavy catalog downloads from blocking operation sync.

---

## 8. Offline Money Session Protocol

### 8.1 Open Money Session (Offline)

```json
{
  "client_operation_id": "BRF007-019e43d5-sess-open-...",
  "type": "CASHIER_SESSION_OPEN",
  "performed_by": "staff-456",
  "authenticated_via": "LOCAL_PIN",
  "bfd_id": "BRF007-019e43d5-prov-...",
  "money_session_id": "BRF007-019e43d5-sess-...",
  "device_id": "device-42",
  "local_timestamp": "2026-05-20T08:15:00",
  "data": {
    "opening_cash_count": {
      "declared_amount": 500.00,
      "denomination_breakdown": {
        "bills_100": 3,
        "bills_50": 2,
        "bills_20": 5,
        "coins": 0.00
      }
    }
  }
}
```

### 8.2 Close Money Session (Offline)

```json
{
  "client_operation_id": "BRF007-019e43d5-sess-close-...",
  "type": "CASHIER_SESSION_CLOSE",
  "performed_by": "staff-456",
  "money_session_id": "BRF007-019e43d5-sess-...",
  "device_id": "device-42",
  "local_timestamp": "2026-05-20T17:00:00",
  "data": {
    "closing_cash_count": {
      "declared_amount": 1250.00
    },
    "expected_cash": 1200.00,
    "discrepancy": 50.00,
    "discrepancy_type": "OVER",
    "transaction_count": 42,
    "total_handled": 3500.00
  }
}
```

### 8.3 Sync Reconciliation

When the money session operations sync to the server:

1. Server creates real session records mapped from provisional IDs
2. Server recalculates expected cash based on actual accepted transactions
3. If server's calculation differs from device's (due to rejected operations), the discrepancy is updated
4. Manager is notified of any sessions requiring review

---

## 9. Backend Architecture for Sync

```
┌──────────────────────────────────────────────────────────┐
│                    Spring Cloud Gateway                   │
│   JWT + PoP validation → routes to Commerce service       │
└──────────────────────────┬───────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────┐
│              Commerce Service (POS BFF Module)            │
│                                                           │
│  POST /sync/push ──→ validate auth + batch structure      │
│                  ──→ write to Kafka: sync.operations.*    │
│                  ──→ return 202 Accepted                  │
│                                                           │
│  GET /sync/status ──→ read from sync_results table        │
│                                                           │
│  GET /sync/pull ──→ read from branch_event_log            │
│                    (materialized view of events for POS)  │
│                                                           │
│  WebSocket /ws/pos ──→ push sync results + invalidations  │
└──────────────────────────┬───────────────────────────────┘
                           │
           Kafka consumer: SyncOperationProcessor
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
         Commerce      Finance     (routes by
         (sales,       (money,      operation
          payments,     BFD,         type)
          refunds)      sessions)
              │            │
              └────────────┼────────────┘
                           │
                    Writes result to sync_results table
                    Publishes normal domain events to Kafka
```

### Database Tables (in Commerce service)

```sql
-- Sync batch tracking
CREATE TABLE sync_batches (
    batch_id        UUID PRIMARY KEY,
    device_id       UUID NOT NULL,
    branch_id       UUID NOT NULL,
    staff_id        UUID NOT NULL,
    operation_count INT NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'PROCESSING',
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

-- Per-operation results
CREATE TABLE sync_results (
    client_operation_id TEXT PRIMARY KEY,
    batch_id            UUID NOT NULL REFERENCES sync_batches(batch_id),
    status              VARCHAR(20) NOT NULL, -- ACCEPTED, REJECTED, FLAGGED, PENDING
    server_entity_id    TEXT,
    reason              TEXT,
    mappings            JSONB,  -- provisional → real ID mappings
    processed_at        TIMESTAMPTZ
);

CREATE INDEX idx_sync_results_batch ON sync_results(batch_id);
CREATE INDEX idx_sync_results_pending ON sync_results(status) WHERE status = 'PENDING';

-- Branch event log for delta pull
CREATE TABLE branch_event_log (
    sequence        BIGSERIAL PRIMARY KEY,
    branch_id       UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    entity_id       TEXT NOT NULL,
    data            JSONB NOT NULL,
    timestamp       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_branch_event_log_pull ON branch_event_log(branch_id, sequence);
```

---

## 10. Security Boundaries (Offline)

| Operation | Offline? | Reason |
|-----------|----------|--------|
| New staff creation | NEVER | Server-only identity management |
| Permission elevation | NEVER | A cashier cannot become a manager offline |
| Password/PIN change | NEVER | Must authenticate online first |
| Branch configuration change | NEVER | Admin operation, server-only |
| Product catalog modification | NEVER | Pushed from server only |
| Inter-branch transfers | NEVER | Requires cross-branch coordination |
| Card refunds | NEVER | PSP must process reversal |
| Account/wallet creation | NEVER | Server-only financial configuration |

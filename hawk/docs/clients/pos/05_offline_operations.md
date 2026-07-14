# POS Android — Offline Operations

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Offline Mode Detection

The POS continuously monitors connectivity through the `ConnectivityMonitor`:

```
ConnectivityMonitor checks:
  1. Android NetworkCallback (OS-level connectivity state)
  2. Gateway health endpoint: GET /actuator/health (periodic ping)
  3. WebSocket connection state

Offline is declared when:
  - NetworkCallback reports no connectivity, OR
  - Gateway health check fails 3 consecutive times (5s interval)
  - WebSocket disconnects AND health check fails

Online is declared when:
  - Gateway health check succeeds
  - WebSocket reconnects successfully
```

### Transition Handling

```
ONLINE → OFFLINE:
  1. ConnectivityMonitor emits isOnline = false
  2. WebSocket disconnects automatically
  3. UI shows "⚠️ OFFLINE MODE" banner
  4. All write operations route to pending_operations queue
  5. Reads continue from local Room cache
  6. Card payments require terminal with independent PSP connectivity

OFFLINE → ONLINE:
  1. ConnectivityMonitor detects connectivity restored
  2. Verify server reachability (health check)
  3. JWT state check:
     ├─ Access token valid → use it
     ├─ Access token expired + refresh valid → silent refresh
     └─ Both expired → show login screen (forced re-auth)
  4. Start sync engine with jittered delay (0-45 seconds)
  5. Sync push → sync status → sync pull
  6. Re-establish WebSocket connection
  7. UI switches back to online indicators
```

---

## Offline Authentication

When offline, staff authenticate via cached PIN:

```
Staff enters PIN →
  1. Look up all cached_credentials for this branch
  2. For each staff: BCrypt.verify(enteredPin, staff.pinHash)
  3. If match found:
     a. Check credential age: age = now() - staff.cachedAt
     b. If age ≤ maxOfflineAge (default 48h) → ALLOW
     c. If age > maxOfflineAge → DENY
        Show: "Offline credentials expired. Internet required."
  4. If no match → "Invalid PIN"
  5. After 5 failed attempts → lock device for 30 minutes
```

### Credential Age Timeline

```
T+0h:    Online login (Keycloak) → credentials cached
T+0-48h: Offline PIN auth ALLOWED
T+48h:   Offline credentials EXPIRED → internet required
T+72h:   Configurable max (3 days with explicit policy override)
```

---

## Allowed Offline Operations

| Operation | Offline? | Condition |
|-----------|----------|-----------|
| **Cash sale** | YES | No external dependency |
| **Card sale (terminal with own connectivity)** | YES | Terminal has independent PSP network. POS records terminal receipt ID. |
| **Card sale (no terminal connectivity)** | NO | Cannot authorize without PSP |
| **Cash-in** | YES | Local record, sync later |
| **Cash-out** | YES | Local record, sync later |
| **Void sale** | YES | Own device sales only. Manager PIN approval required. |
| **Cash refund** | YES | Manager PIN approval. Same-day sales only. |
| **Card refund** | NO | PSP must process reversal online |
| **Open BFD** | YES | Provisional. Manager PIN required. |
| **Close BFD** | YES | Provisional close. Authoritative close on sync. |
| **Open money session** | YES | Local record with opening cash count. |
| **Close money session** | YES | Local record with closing cash count and discrepancy. |
| **Customer lookup (local directory)** | YES | v2.1 — cached directory; server fallback skipped |
| **Customer quick-enroll** | YES | v2.1 — provisional customer ID, deduped by phone on sync |
| **Attach customer to sale** | YES | v2.1 — local operation on draft sale |
| **Order creation (via sale)** | YES | v2.1 — rides the offline sale; promised_date + deposit captured locally |
| **Cash payment on order** | YES | v2.1 — `ORDER_PAYMENT` op; local balance updated optimistically |
| **Order handover (mark delivered)** | YES (flagged) | v2.1 — `ORDER_HANDOVER` op; balance gate re-validated server-side on sync |
| **Production status update** | YES | v2.1 — `PRODUCTION_STATUS_UPDATE` op; produced/waste recorded as stock movements |
| **Product lookup** | YES | From cached catalog |
| **Price check** | YES | From cached catalog |
| **View daily snapshots** | YES | Last 30 days cached locally |
| **New staff creation** | NO | Server-only identity management |
| **Permission changes** | NO | Server-only |
| **PIN/password change** | NO | Must authenticate online first |
| **Branch configuration** | NO | Admin operation, server-only |
| **Product catalog modification** | NO | Pushed from server only |
| **Inter-branch transfers** | NO | Requires cross-branch coordination |
| **Account/wallet creation** | NO | Server-only financial configuration |

---

## Local Storage for Offline Survival

### pending_operations Table

All offline operations are queued in this table for sync when connectivity resumes:

```
Table: pending_operations
─────────────────────────────────────
client_operation_id TEXT PK (format: <BRANCH_ID>-<UUID_v7>)
idempotency_key     TEXT (same as client_operation_id)
type                TEXT (CASH_SALE, CARD_SALE_TERMINAL, CASH_IN, etc.)
performed_by        UUID (staff_id)
authenticated_via   TEXT (ONLINE_JWT, LOCAL_PIN)
bfd_id              TEXT (real or provisional)
money_session_id    TEXT
device_id           UUID
local_timestamp     TIMESTAMP (device clock — untrusted by server)
data                JSON (operation-specific payload)
sync_status         TEXT (PENDING_SYNC, SYNCED, REJECTED, FLAGGED)
server_entity_id    TEXT (NULL until synced)
synced_at           TIMESTAMP (NULL until synced)
```

### Operation Types and Payloads

```
CASH_SALE:
{
  "items": [ { "product_id", "name", "qty", "unit_price", "line_total" } ],
  "subtotal": 150.00,
  "tax": 0.00,
  "total": 150.00,
  "payment_method": "CASH",
  "cash_received": 200.00,
  "change_given": 50.00,
  "local_receipt_number": "OFF-BRF007-0042"
}

CARD_SALE_TERMINAL:
{
  "items": [ ... ],
  "total": 150.00,
  "payment_method": "CARD_TERMINAL_OFFLINE",
  "terminal_receipt_id": "TRM-12345",
  "auth_code": "AUTH-789",
  "last_four": "4242"
}

CASH_IN:
{
  "amount": 500.00,
  "reason": "Manager deposit",
  "approved_by": "staff-789"
}

CASH_OUT:
{
  "amount": 200.00,
  "reason": "Supplier payment",
  "approved_by": "staff-789"
}

VOID_SALE:
{
  "sale_client_operation_id": "BRF007-...",
  "reason": "Customer request",
  "approved_by": "staff-789",
  "approval_method": "OFFLINE_PIN"
}

CASH_REFUND:
{
  "original_sale_id": "BRF007-...",
  "refund_amount": 50.00,
  "reason": "Defective product",
  "approved_by": "staff-789",
  "approval_method": "OFFLINE_PIN"
}

BFD_PROVISIONAL_OPEN:
{
  "opening_cash": 500.00,
  "denomination_breakdown": { ... }
}

BFD_PROVISIONAL_CLOSE:
{
  "closing_cash": 1250.00,
  "denomination_breakdown": { ... }
}

CASHIER_SESSION_OPEN:
{
  "opening_cash_count": { "declared_amount": 500.00, "denomination_breakdown": { ... } }
}

CASHIER_SESSION_CLOSE:
{
  "closing_cash_count": { "declared_amount": 1250.00 },
  "expected_cash": 1200.00,
  "discrepancy": 50.00,
  "transaction_count": 42,
  "total_handled": 3500.00
}
```

---

## Client Operation ID

Every operation receives a unique, deterministic identifier:

```
Format: <BRANCH_IDENTIFIER>-<GENERATED_UUID_v7>
Example: BRF007-019e43d5-2682-7207-8daa-a465c23369c7
```

- **BRANCH_IDENTIFIER**: Short code assigned to the branch (e.g., `BRF007`)
- **UUID_v7**: Time-ordered UUID generated on the device
- This ID doubles as the `idempotency_key` for server-side deduplication
- UUIDs v7 ensure chronological ordering even across devices

---

## Offline Approval Workflow

Certain operations require manager approval. When offline, this is handled via local PIN:

```
Cashier initiates void/refund →
  1. POS shows: "Manager approval required (offline)"
  2. Manager walks to device
  3. Manager enters their PIN
  4. POS verifies manager PIN + validates role = BRANCH_MANAGER
  5. Operation recorded with:
     {
       "approved_by": manager_staff_id,
       "approval_method": "OFFLINE_PIN",
       "approval_timestamp": device_clock
     }
  6. Operation added to pending_operations queue
  7. On sync: server validates that manager was authorized at that time
     ├─ Authorized → ACCEPTED
     └─ Not authorized (permissions revoked while offline) → FLAGGED for audit
```

### Approval Required Operations

| Operation | Approver Role | Offline Method |
|-----------|--------------|----------------|
| Void sale | BRANCH_MANAGER | Manager PIN on device |
| Cash refund | BRANCH_MANAGER | Manager PIN on device |
| Cash-out (above threshold) | BRANCH_MANAGER | Manager PIN on device |
| Open provisional BFD | BRANCH_MANAGER | Manager's own PIN |
| Close provisional BFD | BRANCH_MANAGER | Manager's own PIN |

---

## Offline Receipt Numbering

Offline receipts use a local numbering scheme:

```
Format: OFF-{BRANCH_CODE}-{sequence}
Example: OFF-BRF007-0042

Sequence is per-device, auto-incrementing.
Resets when device syncs and gets server-assigned numbers.
```

When the operation syncs successfully, the server assigns the official receipt number:

```
Local:  OFF-BRF007-0042
Server: RCP-2026-05-20-0042

POS updates the local record with the server receipt number.
The local offline number is kept as reference in the operation history.
```

---

## Data Retention Policy

```
pending_operations retention:
  ├─ PENDING_SYNC: retained indefinitely (must sync)
  ├─ SYNCED: retained up to 30 days (configurable, max 30 days)
  ├─ REJECTED: retained until manager reviews + resolves
  ├─ FLAGGED: retained until manager reviews + acknowledges
  └─ Background cleanup job deletes SYNCED operations past retention age

cached_products retention:
  ├─ Active products: retained indefinitely, updated on sync
  └─ Deactivated products: retained for 7 days after deactivation, then pruned

cached_snapshots retention:
  ├─ Last 30 days of daily snapshots cached locally
  └─ Older snapshots available via server API when online
```

---

## Tuesday No-Internet Scenario (Full Day Offline)

Complete walkthrough of a full business day with zero connectivity:

```
Monday (online):
  17:00 — Manager closes BFD normally. All synced. Internet dies overnight.

Tuesday 08:00 (no internet):
  Manager arrives. POS detects no connectivity.
  
  1. Manager enters PIN → verified against Monday's cached hash
     credential_age = ~15h → within 48h limit → ALLOWED
  
  2. Manager opens provisional BFD:
     provisional_bfd_id: "BRF007-tues-prov-..."
     status: PROVISIONALLY_OPEN
     opening_cash: $500.00 (counted from drawer)
  
  3. Manager opens own money session:
     money_session_id: "BRF007-tues-sess-mgr-..."
     opening_cash: $500.00

Tuesday 08:15:
  Cashier Ana arrives. Enters PIN → verified, credential_age = ~15h → ALLOWED
  Ana opens money session:
     money_session_id: "BRF007-tues-sess-ana-..."
     opening_cash: $300.00 (from safe)

Tuesday 09:00-17:00:
  Normal operations. Cash sales, card sales (terminal has own PSP connectivity).
  All operations tagged with:
    bfd_id: "BRF007-tues-prov-..."
    money_session_id: respective cashier session
    authenticated_via: "LOCAL_PIN"
  
  Void requested at 14:00 → manager enters PIN on Ana's device → approved offline
  Cash refund at 15:30 → manager PIN approval → recorded locally

Tuesday 17:00:
  Ana closes money session:
    closing_cash: $1,050.00
    expected_cash: $1,000.00
    discrepancy: $50.00 (OVER)
  
  Manager closes own session.
  Manager closes provisional BFD:
    All sessions closed → close allowed
    Local daily summary generated (best-effort)

Tuesday 17:15:
  All operations stored in pending_operations:
    1. BFD_PROVISIONAL_OPEN
    2. CASHIER_SESSION_OPEN (manager)
    3. CASHIER_SESSION_OPEN (Ana)
    4. CASH_SALE x 35
    5. CARD_SALE_TERMINAL x 20
    6. VOID_SALE x 1
    7. CASH_REFUND x 1
    8. CASHIER_SESSION_CLOSE (Ana)
    9. CASHIER_SESSION_CLOSE (manager)
    10. BFD_PROVISIONAL_CLOSE

Wednesday 08:00 (internet restored):
  Manager signs in online (Keycloak re-auth, credential_age = ~39h, still valid)
  Sync engine starts with jittered delay
  POST /sync/push sends all Tuesday operations in order
  Server processes sequentially:
    - Creates real BFD for Tuesday
    - Maps provisional IDs → real IDs
    - Creates real money sessions
    - Processes each sale, void, refund
    - Creates authoritative daily snapshot
  POS receives sync results → marks operations SYNCED
  Normal Wednesday operations begin
```

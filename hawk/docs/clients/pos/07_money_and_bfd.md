# POS Android — Money Sessions & BFD Management

> **Version:** 3.0 (Refined — Login Review)
> **Date:** 2026-06-09

---

## BFD (Branch Financial Day) on Device

The BFD is the financial gating container. No sale, payment, cash movement, or financial operation can occur outside an open BFD. The POS enforces this locally.

### BFD States on Device

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN : Manager opens day (online)
    OPEN --> CLOSING : Manager initiates close
    CLOSING --> CLOSED : Reconciliation complete

    CLOSED --> PROVISIONALLY_OPEN : Manager opens day (offline / Finance down)
    PROVISIONALLY_OPEN --> RECONCILED : Sync with server
    RECONCILED --> CLOSED : Day close reconciled

    note right of PROVISIONALLY_OPEN : Created when Finance is\nunreachable. All operations\ntagged provisional.
```

| State | Description |
|-------|-------------|
| `CLOSED` | No operations allowed. Day finalized. |
| `OPEN` | Active business day. All operations allowed. |
| `CLOSING` | Manager initiated close. Final reconciliation in progress. |
| `PROVISIONALLY_OPEN` | Opened offline. Operations allowed locally. Pending server reconciliation. |
| `RECONCILED` | Provisional BFD mapped to real server BFD after sync. |

---

## Flow 1: Online BFD Open

```
Manager taps "Open Day" →
  1. Verify: manager role (BRANCH_MANAGER)
  2. Prompt: opening cash count with denomination breakdown
  3. POST /api/v1/bfd/open
     {
       "branch_id": "branch-007",
       "opening_cash_count": {
         "declared_amount": 500.00,
         "denomination_breakdown": {
           "bills_100": 3,
           "bills_50": 2,
           "bills_20": 5,
           "coins": 0.00
         }
       },
       "idempotency_key": "BRF007-019e43d5-..."
     }
  4. Server validates:
     - No BFD already open for this branch today
     - Staff has BRANCH_MANAGER role
  5. Server responds: { bfd_id, status: OPEN, opened_at }
  6. POS stores BFD in local cached_bfd table
  7. UI shows: "Business Day OPEN ✅"
  8. Operations now permitted
```

### Opening Cash Count UI

```
┌─────────────────────────────────────────┐
│          Open Business Day               │
│                                          │
│  Date: 2026-05-20                       │
│  Branch: Store BRF007                    │
│  Manager: Carlos M.                      │
│                                          │
│  Opening Cash Count:                     │
│  ┌──────────────────────────────────┐   │
│  │ $100 bills: [3]  = $300.00      │   │
│  │ $50 bills:  [2]  = $100.00      │   │
│  │ $20 bills:  [5]  = $100.00      │   │
│  │ $10 bills:  [0]  = $0.00        │   │
│  │ $5 bills:   [0]  = $0.00        │   │
│  │ $1 bills:   [0]  = $0.00        │   │
│  │ Coins:      [0.00]              │   │
│  ├──────────────────────────────────┤   │
│  │ TOTAL: $500.00                   │   │
│  └──────────────────────────────────┘   │
│                                          │
│  [Open Day]                              │
└─────────────────────────────────────────┘
```

---

## Flow 2: Online BFD Close (v2.1 — Two-Step, Session-Gated)

### Flow 2a: Begin Close — "Last Call" (optional but recommended)

```
Manager taps "Begin Close (Last Call)" →
  1. POST /api/v1/bfd/{bfdId}/begin-close
  2. BFD → CLOSING; finance.bfd.closing published
  3. ALL branch devices receive BFD_CLOSING notification:
     ┌─────────────────────────────────────────┐
     │ 🔶 Day is closing — last call            │
     │ Finish your current sales and close      │
     │ your session. No new sessions can open.  │
     └─────────────────────────────────────────┘
  4. During CLOSING:
     - Sales CONTINUE inside already-open sessions
     - "Open money session" action is DISABLED (with explanation)
     - Cash-in/cash-out disabled
  5. Manager screen shows the live open-sessions list
     (auto-refreshed on SESSION_CLOSED notifications)
```

### Flow 2b: Final Close

```
Manager taps "Close Day" →
  1. Verify: manager role
  2. Prompt: closing cash count with denomination breakdown
  3. POST /api/v1/bfd/close
  4. Server enforces the session gate TRANSACTIONALLY:
     └─ Any OPEN session → 409 BFD_CLOSE_BLOCKED_OPEN_SESSIONS
        POS renders the rejection payload directly:
     ┌─────────────────────────────────────────┐
     │ ⚠ Cannot close — sessions still open     │
     │                                          │
     │ 👤 Ana Ruiz · device-42 · since 08:15    │
     │    [ 🔔 Remind ]  [ ⛔ Force-close ]      │
     │ 👤 Luis P. · device-43 · since 09:02     │
     │    [ 🔔 Remind ]  [ ⛔ Force-close ]      │
     │                                          │
     │ [ Begin Last Call ]        [ Retry ]     │
     └─────────────────────────────────────────┘
        - Remind → push notification to that cashier's device
        - Force-close → audited manager action (see Flow 2c)
  5. Zero open sessions → close proceeds (original steps below)
```

```
  (close proceeds)
  POST /api/v1/bfd/close
     {
       "bfd_id": "bfd-2026-05-20-branch-007",
       "closing_cash_count": {
         "declared_amount": 1250.00,
         "denomination_breakdown": { ... }
       },
       "idempotency_key": "BRF007-..."
     }
  5. Server:
     - Validates all sessions closed
     - Validates no pending sync operations
     - Records closing cash count
     - Calculates expected vs actual cash (discrepancy)
     - Creates BranchDailySnapshot (immutable)
     - Updates BFD status → CLOSED
     - Publishes finance.bfd.closed event
  6. Server responds:
     {
       "bfd_id": "...",
       "status": "CLOSED",
       "closing_cash": 1250.00,
       "expected_cash": 1200.00,
       "cash_discrepancy": 50.00,
       "discrepancy_type": "OVER",
       "snapshot_id": "snapshot-2026-05-20-branch-007"
     }
  7. POS updates local BFD status
  8. POS caches daily snapshot locally (for 30-day retention)
  9. UI shows: day summary with discrepancy
```

### Flow 2c: Manager Force-Close of a Session (escape hatch)

For crashed / lost / offline devices, or a cashier who left without closing:

```
Manager taps [⛔ Force-close] on a session →
  1. Reason picker*: DEVICE_OFFLINE | DEVICE_LOST | CASHIER_UNAVAILABLE | OTHER
  2. Optional: closing cash count (if the drawer is physically countable)
     └─ skipped → session flagged variance_status: UNCOUNTED
  3. POST /api/v1/money/sessions/{id}/force-close
  4. Audited (manager as performed_by, owner preserved)
  5. finance.money.session_force_closed published
```

**On the affected device (if reachable):** receives `SESSION_FORCE_CLOSED` →
locks the session screen: *"Your session was closed by Carlos M. (device offline). Contact your manager."* Any locally queued operations from that session sync later into the **BFD exception queue** for managerial reconciliation — never silently applied or dropped.

### Closing Summary UI

```
┌─────────────────────────────────────────┐
│          Day Closed ✅                   │
│                                          │
│  Date: 2026-05-20                       │
│  Closed by: Carlos M. at 18:00          │
│                                          │
│  ┌──────────────────────────────────┐   │
│  │ Opening Cash:     $500.00        │   │
│  │ Cash Sales:       $3,200.00      │   │
│  │ Cash-ins:         $0.00          │   │
│  │ Cash-outs:        -$200.00       │   │
│  │ Cash Refunds:     -$150.00       │   │
│  │ Change Given:     -$600.00       │   │
│  ├──────────────────────────────────┤   │
│  │ Expected Cash:    $2,750.00      │   │
│  │ Actual Count:     $2,800.00      │   │
│  │ Discrepancy:      +$50.00 (OVER) │   │
│  ├──────────────────────────────────┤   │
│  │ Card Sales:       $1,800.00      │   │
│  │ Total Revenue:    $5,000.00      │   │
│  │ Transactions:     65             │   │
│  │ Voids:            1              │   │
│  └──────────────────────────────────┘   │
│                                          │
│  Cashier Sessions:                       │
│  • Ana R. (08:15-17:00): 42 txns        │
│    Discrepancy: +$50.00                  │
│  • Carlos M. (08:00-18:00): 23 txns     │
│    Discrepancy: $0.00                    │
│                                          │
│  [View Full Report]  [Print Summary]     │
└─────────────────────────────────────────┘
```

---

## Flow 3: Provisional Branch Financial Day Open (Offline or Finance Down)

A provisional Branch Financial Day is created when the POS cannot communicate with the Finance service — either because the device is offline (no internet) or because the Finance service is unreachable while other services are online.

### When Does a Provisional Branch Financial Day Get Created?

| Trigger | Network State | What Happened |
|---------|--------------|---------------|
| Device has no internet | Fully offline | Manager authenticates via Personal Identification Number, opens day locally |
| Finance service is down | Partially online (Keycloak + Commerce work, Finance does not) | Manager authenticated via Keycloak, Bootstrap Branch Financial Day fetch failed |
| Timeout on Branch Financial Day fetch | Degraded connectivity | Slow network, Finance did not respond within timeout |

In all three cases, the flow is the same — the manager is prompted to open a provisional Branch Financial Day:

When there is no connectivity to the Finance service and the manager needs to start the business day:

```
Manager taps "Open Day" (offline) →
  1. POS detects no connectivity
  2. Prompt: "Open day in OFFLINE mode?"
     Warning: "Day will be provisionally opened. Server confirmation on sync."
  3. Manager enters PIN → verified against cached bcrypt hash
  4. Check: credential age within policy (max 48h)
  5. Prompt: opening cash count (same denomination UI)
  6. Create LOCAL provisional BFD:
     {
       provisional_bfd_id: "BRF007-019e43d5-prov-...",
       branch_id: current_branch,
       business_date: device_date,
       status: PROVISIONALLY_OPEN,
       opened_by: manager_staff_id,
       opened_at: device_clock,
       opening_cash: declared_amount,
       is_provisional: true,
       authenticated_via: LOCAL_PIN
     }
  7. Store in cached_bfd table
  8. Add BFD_PROVISIONAL_OPEN to pending_operations queue
  9. UI shows: "Business Day PROVISIONALLY OPEN ⚠️"
  10. All operations tagged with this provisional_bfd_id
```

---

## Flow 4: Provisional BFD Close (Offline)

```
Manager taps "Close Day" (offline) →
  1. Check: all cashier sessions closed (local check)
  2. Manager enters PIN → verified
  3. Prompt: closing cash count
  4. Calculate local expected cash:
     expected = opening + cash_sales + cash_ins - cash_outs - refunds - change_given
  5. Show discrepancy to manager
  6. Create local closing record:
     {
       type: BFD_PROVISIONAL_CLOSE,
       bfd_id: provisional_bfd_id,
       closing_cash: declared_amount,
       expected_cash: calculated,
       discrepancy: declared - expected,
       performed_by: manager_id,
       local_timestamp: device_clock
     }
  7. Update local BFD status → CLOSED
  8. Generate local daily summary (best-effort, not authoritative)
  9. Add to pending_operations queue
  10. UI shows: "Day Closed ✅ (pending sync)"
```

### Provisional BFD Reconciliation (On Sync)

```mermaid
flowchart TD
    SYNC["Sync pushes BFD_PROVISIONAL_OPEN to server"] --> EXISTS{"Real Branch Financial Day\nalready exists for branch+date?"}

    EXISTS -->|No| CREATE["Create real Branch Financial Day\nMap provisional_id → real_id"]
    EXISTS -->|"Yes (another device opened it)"| MERGE["MERGE: Map provisional_id → existing real Branch Financial Day ID\nReassign all operations under provisional to real"]

    CREATE --> VALIDATE["Validate: staff was authorized at local_timestamp"]
    MERGE --> VALIDATE
    VALIDATE --> RECORD["Record reconciliation event"]
    RECORD --> RETURN["Return: provisional_id → real_bfd_id mapping"]

    RETURN --> CLOSE_SYNC["Sync pushes BFD_PROVISIONAL_CLOSE"]
    CLOSE_SYNC --> SNAPSHOT["Server creates authoritative daily snapshot"]
    SNAPSHOT --> RECALC["Server recalculates expected cash\nfrom accepted operations"]
    RECALC --> DIFF{"Discrepancy differs\nfrom local calculation?"}
    DIFF -->|Yes| NOTIFY["Notify manager of adjusted discrepancy"]
    DIFF -->|No| DONE["Reconciliation complete"]
    NOTIFY --> DONE

    style CREATE fill:#c8e6c9,stroke:#4CAF50
    style MERGE fill:#fff9c4,stroke:#FFC107
    style NOTIFY fill:#fff9c4,stroke:#FFC107
    style DONE fill:#c8e6c9,stroke:#4CAF50
```

---

## Flow 5: Finance Service Down While Online (Hybrid Scenario)

This scenario occurs when the POS has internet (Keycloak and Commerce are reachable) but the Finance service is unreachable.

```mermaid
flowchart TD
    LOGIN["Manager logs in via Keycloak (succeeds)"] --> BOOT["Bootstrap fires 5 parallel requests"]

    BOOT --> F1["① Branch Financial Day → Finance"]
    BOOT --> C1["② Catalog → Commerce"]
    BOOT --> F2["③ Money position → Finance"]
    BOOT --> C2["④ Pending sales → Commerce"]
    BOOT --> C3["⑤ Sync pull → Commerce"]

    F1 -->|"TIMEOUT / 5xx"| FAIL["❌ FAILED"]
    C1 --> OK1["✅ Succeeds"]
    F2 -->|"TIMEOUT / 5xx"| FAIL
    C2 --> OK2["✅ Succeeds"]
    C3 --> OK3["✅ Succeeds"]

    FAIL --> DETECT["POS detects: partial bootstrap failure\n(Finance-dependent calls failed)"]
    DETECT --> CACHE{"Cached Branch Financial Day\nexists for today?"}

    CACHE -->|"Yes - OPEN in cache"| DEGRADED["⚠️ Use cached state\nFinance unavailable\nMoney position unavailable"]
    DEGRADED --> HYBRID["Hybrid Mode: online for Commerce,\ndegraded for Finance"]

    CACHE -->|No| ROLE{User role?}
    ROLE -->|BRANCH_MANAGER| PROV["Open Day Offline (provisional)\nSame as Flow 3 but online for Commerce"]
    PROV --> HYBRID
    ROLE -->|CASHIER| RETRY["⛔ Business Day not open\nContact manager + Retry button"]

    HYBRID --> RECOVERY["When Finance recovers:\n1. WebSocket: BFD_STATE_CHANGED\n2. Fetch Branch Financial Day via HTTP\n3. Reconcile provisional → real\n4. Restore money position display"]

    style FAIL fill:#ffcdd2,stroke:#f44336
    style OK1 fill:#c8e6c9,stroke:#4CAF50
    style OK2 fill:#c8e6c9,stroke:#4CAF50
    style OK3 fill:#c8e6c9,stroke:#4CAF50
    style HYBRID fill:#fff9c4,stroke:#FFC107
    style DEGRADED fill:#fff9c4,stroke:#FFC107
    style RETRY fill:#ffcdd2,stroke:#f44336
    style RECOVERY fill:#c8e6c9,stroke:#4CAF50
```

**Hybrid mode characteristics:**
- Sales use real-time product catalog from Commerce (online prices)
- Sales are tagged with provisional Branch Financial Day identifier
- Card payments work normally (Payment Service Provider is independent)
- Cash position is tracked locally (same as full offline)
- WebSocket notifications for non-Finance events work normally

### Design Principle: Partial Online Is Not Fully Offline

When some services are available and others are not, the POS operates in a **hybrid mode**:

| Capability | Finance Up | Finance Down (hybrid) | Fully Offline |
|------------|:----------:|:---------------------:|:-------------:|
| Sales (cash) | ✅ Real Branch Financial Day | ✅ Provisional Branch Financial Day | ✅ Provisional Branch Financial Day |
| Sales (card) | ✅ | ✅ (Payment Service Provider independent) | ⚠️ Depends on terminal connectivity |
| Product catalog | ✅ Online prices | ✅ Online prices (Commerce is up) | ⚠️ Cached prices |
| Money position display | ✅ Real-time | ❌ Local estimate only | ❌ Local estimate only |
| Branch Financial Day open/close | ✅ Authoritative | ⚠️ Provisional | ⚠️ Provisional |
| Money sessions | ✅ Authoritative | ⚠️ Provisional | ⚠️ Provisional |
| Checkout financial validation | ✅ Finance validates | ⚠️ Local validation only | ⚠️ Local validation only |
| Real-time notifications | ✅ All events | ⚠️ Commerce events only | ❌ None |

---

## Flow 6: Multi-Day Offline Branch Financial Day (unchanged from prior version)

```
Day 1 (Monday): Online — normal BFD open/close

Day 2 (Tuesday): No internet
  08:00 — Manager PIN auth (credential_age ~15h) → ALLOWED
  08:01 — Provisional BFD open for Tuesday
          opening_cash = Monday's closing cash
  17:00 — Provisional BFD close locally
          Local summary generated

Day 3 (Wednesday): Still no internet
  08:00 — Manager PIN auth (credential_age ~39h) → ALLOWED (within 48h)
  08:01 — Provisional BFD open for Wednesday
          opening_cash = Tuesday's closing cash
  17:00 — Provisional BFD close locally

Day 4 (Thursday): Internet returns
  08:00 — Manager signs in ONLINE (forced Keycloak re-auth)
  08:01 — Sync pushes in order:
          Tuesday BFD open → Tuesday ops → Tuesday close →
          Wednesday BFD open → Wednesday ops → Wednesday close
  Server processes each day sequentially, creating real BFDs
  Each day gets its own authoritative daily snapshot

Day 4 (Thursday): credential_age would be ~63h → EXCEEDS 48h
  If internet hadn't returned, Day 4 would be DENIED
  POS shows: "Offline credentials expired. Internet required."
```

---

## Money Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NOT_STARTED
    NOT_STARTED --> OPEN : Cashier opens session (online)
    OPEN --> CLOSING : Cashier initiates close
    CLOSING --> CLOSED : Reconciliation complete

    NOT_STARTED --> PROVISIONALLY_OPEN : Cashier opens session (offline)
    PROVISIONALLY_OPEN --> RECONCILED : Sync with server
    RECONCILED --> CLOSED : Session close reconciled

    note right of PROVISIONALLY_OPEN : Created during offline mode.\nTagged with provisional\nBranch Financial Day ID.
```

### Business Rules

| Rule | Description |
|------|-------------|
| One session per cashier per BFD | A cashier cannot open two sessions on the same business day |
| Session within BFD | Session open/close must fall within BFD open/close window |
| BFD cannot close with open sessions | All sessions must be closed before BFD close |
| Discrepancy alerting | Discrepancy above threshold triggers manager notification |
| Session transfer | Manager can transfer session between devices (online only) |

---

## Flow 7: Online Money Session Open

```
Cashier taps "Start Shift" →
  1. BFD must be OPEN
  2. Prompt: opening cash count with denominations
  3. POST /api/v1/money/sessions
     {
       "branch_id": "branch-007",
       "bfd_id": "bfd-2026-05-20-branch-007",
       "device_id": "device-42",
       "opening_cash_count": {
         "declared_amount": 300.00,
         "denomination_breakdown": { ... }
       },
       "idempotency_key": "BRF007-..."
     }
  4. Server validates:
     - BFD is OPEN
     - No other OPEN session for this staff on this BFD
     - Staff has CASH_SESSION_OPEN permission
  5. Server responds:
     { session_id, status: OPEN, opened_at, opening_cash }
  6. POS stores session in local_money_sessions
  7. All subsequent operations tagged with this money_session_id
```

---

## Flow 8: Online Money Session Close

```
Cashier taps "End Shift" →
  1. Prompt: closing cash count with denominations
  2. POST /api/v1/money/sessions/{sessionId}/close
     {
       "closing_cash_count": {
         "declared_amount": 1050.00,
         "denomination_breakdown": { ... }
       },
       "idempotency_key": "BRF007-..."
     }
  3. Server calculates:
     expected_cash = opening_cash + cash_sales + cash_ins
                     - cash_outs - cash_refunds - change_given
  4. Server responds:
     {
       "session_id": "session-5001",
       "status": "CLOSED",
       "opening_cash": 300.00,
       "closing_cash": 1050.00,
       "expected_cash": 1000.00,
       "discrepancy": 50.00,
       "discrepancy_type": "OVER",
       "transaction_summary": {
         "total_transactions": 42,
         "total_cash_sales": 3200.00,
         "total_card_sales": 1800.00,
         "total_cash_ins": 0.00,
         "total_cash_outs": 200.00,
         "total_refunds": 150.00,
         "net_cash_flow": 2700.00
       }
     }
  5. POS shows shift summary with discrepancy
```

### Shift Summary UI

```
┌─────────────────────────────────────────┐
│          Shift Closed ✅                 │
│                                          │
│  Cashier: Ana Rodriguez                  │
│  Shift: 08:15 - 17:00 (8h 45m)         │
│                                          │
│  Opening Cash:     $300.00               │
│  Cash Sales:       $3,200.00             │
│  Cash-ins:         $0.00                 │
│  Cash-outs:        -$200.00              │
│  Cash Refunds:     -$150.00              │
│  Change Given:     -$1,850.00            │
│  ──────────────────────────              │
│  Expected Cash:    $1,300.00             │
│  Actual Count:     $1,350.00             │
│  Discrepancy:      +$50.00 (OVER)        │
│                                          │
│  Card Sales:       $1,800.00             │
│  Transactions:     42                    │
│  Voids:            1                     │
│                                          │
│  [Print Summary]  [Done]                 │
└─────────────────────────────────────────┘
```

---

## Flow 9: Offline Money Session

### Open (Offline)

```
Cashier taps "Start Shift" (offline) →
  1. Verify: provisional BFD is PROVISIONALLY_OPEN
  2. Cashier enters PIN → verified locally
  3. Prompt: opening cash count
  4. Create local session:
     {
       client_operation_id: "BRF007-sess-open-...",
       type: CASHIER_SESSION_OPEN,
       money_session_id: "BRF007-sess-...",
       bfd_id: provisional_bfd_id,
       performed_by: staff_id,
       authenticated_via: LOCAL_PIN,
       data: { opening_cash_count: { ... } }
     }
  5. Store in local_money_sessions
  6. Add to pending_operations queue
  7. All operations during shift tagged with this money_session_id
```

### Close (Offline)

```
Cashier taps "End Shift" (offline) →
  1. Prompt: closing cash count
  2. POS calculates expected cash from local operations:
     expected = opening + local_cash_sales + local_cash_ins
                - local_cash_outs - local_refunds - local_change_given
  3. Create local close record:
     {
       client_operation_id: "BRF007-sess-close-...",
       type: CASHIER_SESSION_CLOSE,
       money_session_id: "BRF007-sess-...",
       data: {
         closing_cash_count: { declared_amount: 1050.00 },
         expected_cash: 1000.00,
         discrepancy: 50.00,
         transaction_count: 42,
         total_handled: 3500.00
       }
     }
  4. Add to pending_operations queue
  5. Show shift summary with "⚠️ Pending sync" indicator
```

### Sync Reconciliation

When money session operations sync to the server:

1. Server creates real session records mapped from provisional IDs
2. Server recalculates expected cash from accepted transactions only
3. If server calculation differs from device's (due to rejected operations):
   - Discrepancy is updated on server
   - Manager receives notification of adjusted discrepancy
4. Sessions included in authoritative daily snapshot

---

## Cash-In / Cash-Out Flows

### Cash-In (Adding Money to Drawer)

```
Manager/Cashier taps "Cash-In" →
  1. Enter amount and reason
  2. If amount > threshold: manager approval required
     ├─ [Online]: approval request via server
     └─ [Offline]: manager PIN on device
  3. Record operation:
     {
       type: CASH_IN,
       money_session_id: current_session,
       bfd_id: current_bfd,
       data: {
         amount: 500.00,
         reason: "Bank deposit",
         approved_by: manager_id (if required)
       }
     }
  4. Update local money position
  5. If online: POST /api/v1/money/movements
  6. If offline: add to pending_operations
```

### Cash-Out (Removing Money from Drawer)

```
Cashier taps "Cash-Out" →
  1. Enter amount and reason
  2. Manager approval always required for cash-out
     ├─ [Online]: approval request via server
     └─ [Offline]: manager PIN on device
  3. Record operation:
     {
       type: CASH_OUT,
       money_session_id: current_session,
       bfd_id: current_bfd,
       data: {
         amount: 200.00,
         reason: "Supplier payment",
         approved_by: manager_id
       }
     }
  4. Update local money position
  5. If online: POST /api/v1/money/movements
  6. If offline: add to pending_operations
```

---

## Money Position Display

The POS shows real-time (or best-effort offline) cash position:

```
┌─────────────────────────────────────────┐
│  Money Position (Current)                │
│                                          │
│  Cash Drawer:      $1,350.00             │
│    Opening:        $300.00               │
│    + Sales:        $3,200.00             │
│    + Cash-ins:     $0.00                 │
│    - Cash-outs:    -$200.00              │
│    - Refunds:      -$150.00              │
│    - Change:       -$1,800.00            │
│                                          │
│  Card Receipts:    $1,800.00             │
│  (terminal totals — display only)        │
│                                          │
│  ⚠️ Cash position is local estimate     │
│  Last server sync: 08:15                 │
└─────────────────────────────────────────┘
```

When online, the card receipts total comes from the server. When offline, it is calculated from local terminal receipt records.

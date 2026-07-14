# Business Flow: Branch Financial Day (BFD)

> **Version:** 2.1 (Refined — close gating + projection-authoritative validation)
> **Date:** 2026-07-01
> **Owner:** Finance Service (Finance Governance module)

---

## Overview

The BranchFinancialDay (BFD) is the financial gating container for all branch operations. No money movement, sale, or financial operation can occur outside an explicitly opened BFD. The BFD enforces temporal boundaries for accounting, reconciliation, and audit.

---

## BFD States

```
CLOSED → OPEN → CLOSING → CLOSED
                         ↗
              PROVISIONALLY_OPEN → RECONCILED → CLOSED
              (offline scenario)
```

| State | Description |
|-------|-------------|
| `CLOSED` | Default. No operations allowed. Previous day finalized. |
| `OPEN` | Active business day. All operations allowed. |
| `CLOSING` | **"Last call"** — manager initiated close. No **new** money sessions (or cash-in/out) may start. Sales continue **within already-open sessions** so cashiers can finish serving. Ends when all sessions are closed and the manager confirms the final close. |
| `PROVISIONALLY_OPEN` | Opened offline without server confirmation. Operations allowed locally. |
| `RECONCILED` | Provisional BFD has been synced and mapped to a real BFD. |

---

## Flow 1: Online BFD Open (Normal)

**Type:** Synchronous command
**Triggered by:** Branch Manager on POS or Management Web
**Auth:** JWT + role `BRANCH_MANAGER` or `ADMIN`

```
Manager → POS/Web → Gateway → Finance Service
                                 │
                                 ├─ Validate: no BFD already open for this branch today
                                 ├─ Validate: staff has BRANCH_MANAGER role
                                 ├─ Create BFD record (status: OPEN)
                                 ├─ Record opening cash count
                                 ├─ Publish event: finance.bfd.opened (Kafka, partition: branch_id)
                                 └─ Return: { bfd_id, status: OPEN, opened_at }
```

**Request:**
```json
POST /api/v1/bfd/open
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
  "idempotency_key": "BRF007-019e43d5-2682-7207-8daa-a465c23369c7"
}
```

**Response (200):**
```json
{
  "bfd_id": "bfd-2026-05-20-branch-007",
  "branch_id": "branch-007",
  "business_date": "2026-05-20",
  "status": "OPEN",
  "opened_by": "staff-789",
  "opened_at": "2026-05-20T08:00:00Z",
  "opening_cash": 500.00
}
```

**Event published:**
```json
{
  "event_type": "finance.bfd.opened",
  "aggregate_id": "bfd-2026-05-20-branch-007",
  "partition_key": "branch-007",
  "payload": {
    "bfd_id": "bfd-2026-05-20-branch-007",
    "branch_id": "branch-007",
    "business_date": "2026-05-20",
    "opened_by": "staff-789",
    "opened_at": "2026-05-20T08:00:00Z",
    "opening_cash": 500.00
  }
}
```

**Consumers:**
- Commerce: updates local BFD projection (gates checkout operations)
- Analytics: records BFD open for reporting

---

## Flow 2: Online BFD Close (Normal)

**Type:** Synchronous commands — two-step: optional "last call" (2a) + final close (2b)
**Pre-conditions:** All cashier money sessions must be closed. All pending syncs resolved.
**Auth:** JWT + role `BRANCH_MANAGER` or `ADMIN`

### Flow 2a: Begin Close — "Last Call" (optional but recommended)

Puts the BFD into `CLOSING` so no **new** money sessions can open while cashiers finish their queues and count their drawers.

```
Manager → POS/Web → Gateway → Finance Service
                                 │
                                 ├─ Validate: BFD exists and is OPEN
                                 ├─ Update BFD status: CLOSING (row-level lock on BFD record)
                                 ├─ Publish event: finance.bfd.closing (Kafka, partition: branch_id)
                                 └─ Return: { bfd_id, status: CLOSING, open_sessions: [...] }
```

**Effects:**
- Money session **open** requests are rejected while status is `CLOSING` (enforced transactionally — see *Concurrency Guarantee* below)
- Commerce's BFD projection flips to `CLOSING`; checkout remains allowed **only within an already-OPEN money session**
- Management UI / POS manager view shows the live list of open sessions and their owners

### Flow 2b: Final Close

```
Manager → POS/Web → Gateway → Finance Service
                                 │
                                 ├─ Validate: BFD exists and is OPEN or CLOSING
                                 ├─ Validate (transactional): ZERO money sessions with status OPEN
                                 │     └─ if any open → 409 with the open sessions list (below)
                                 ├─ Validate: no pending sync operations for this branch
                                 ├─ Record closing cash count
                                 ├─ Calculate expected vs actual cash (discrepancy)
                                 ├─ Create BranchDailySnapshot (see daily_snapshots.md)
                                 ├─ Update BFD status: CLOSED
                                 ├─ Publish event: finance.bfd.closed
                                 └─ Return: { bfd_id, status: CLOSED, snapshot_id, discrepancy }
```

**Rejection — cashier sessions still open (409 Conflict):**

```json
{
  "error": "BFD_CLOSE_BLOCKED_OPEN_SESSIONS",
  "message": "Cannot close the business day: cashier sessions are still open.",
  "bfd_id": "bfd-2026-05-20-branch-007",
  "open_sessions": [
    {
      "session_id": "session-5001",
      "staff_id": "staff-456",
      "staff_name": "Ana Ruiz",
      "device_id": "device-42",
      "opened_at": "2026-05-20T08:15:00Z"
    }
  ],
  "available_actions": [
    "Ask each cashier to close their session",
    "Force-close a session (manager, audited — see 05_money_sessions.md Flow 4)",
    "Use begin-close (Flow 2a) to block new sessions while waiting"
  ]
}
```

The Management app and the POS manager view render this list directly — the manager always sees **who** is still open, on **which device**, and since **when**.

### Concurrency Guarantee (why there is no race)

Money sessions and the BFD live in the **same Finance database**, so the gate is enforced by row-level locking — no drain timers, no distributed coordination:

- **Session open:** `SELECT ... FOR UPDATE` on the BFD row → verify status = `OPEN` → insert session — one transaction
- **BFD begin-close / close:** `SELECT ... FOR UPDATE` on the BFD row → (close only) verify zero sessions with status `OPEN` → transition — one transaction

"A session opens while the day closes" is therefore serialized by the database. The resulting **invariant chain**:

```
sale requires an OPEN money session
   → session open requires an OPEN BFD (locked check)
      → BFD close requires ZERO open sessions (locked check)
```

⇒ **no sale can complete against a CLOSED BFD through the online path.** Residual cases (force-closed sessions, offline sync replay) land in the Finance **BFD exception queue** — see *Validation Rule* below.

**Request:**
```json
POST /api/v1/bfd/close
{
  "bfd_id": "bfd-2026-05-20-branch-007",
  "closing_cash_count": {
    "declared_amount": 1250.00,
    "denomination_breakdown": {
      "bills_100": 8,
      "bills_50": 5,
      "bills_20": 12,
      "bills_10": 1,
      "coins": 0.00
    }
  },
  "idempotency_key": "BRF007-019e43d5-3333-7207-8daa-a465c23369c7"
}
```

**Response (200):**
```json
{
  "bfd_id": "bfd-2026-05-20-branch-007",
  "status": "CLOSED",
  "closed_by": "staff-789",
  "closed_at": "2026-05-20T18:00:00Z",
  "closing_cash": 1250.00,
  "expected_cash": 1200.00,
  "cash_discrepancy": 50.00,
  "discrepancy_type": "OVER",
  "snapshot_id": "snapshot-2026-05-20-branch-007"
}
```

---

## Flow 3: Offline Provisional BFD Open

**Type:** Local operation on POS device (no server)
**Triggered by:** Manager when no internet connectivity is available
**Auth:** Local PIN verification against cached credentials

```
Manager → POS App (offline)
              │
              ├─ Detect: no server connectivity
              ├─ Prompt: "Open day in OFFLINE mode?"
              ├─ Verify: manager PIN against cached bcrypt hash
              ├─ Verify: credential age within policy (max 48h default)
              ├─ Create LOCAL provisional BFD:
              │   {
              │     provisional_bfd_id: "BRF007-019e43d5-prov-...",
              │     status: PROVISIONALLY_OPEN,
              │     opened_by: staff_id (from cached credentials),
              │     opened_at: device_clock,
              │     opening_cash: manager_entered_amount,
              │     is_provisional: true,
              │     authenticated_via: LOCAL_PIN
              │   }
              ├─ All operations during offline tagged with provisional_bfd_id
              └─ Record in local sync queue (PENDING_SYNC)
```

### When Internet Returns — Provisional BFD Reconciliation

```
POS → POST /sync/push
  Body includes: { type: "BFD_PROVISIONAL_OPEN", data: { ... } }

Server (Finance Service):
  ├─ Check: does a real BFD already exist for this branch+date?
  │   ├─ NO → Create real BFD, map provisional_id → real_id
  │   └─ YES (another device opened it) → MERGE
  │         Map provisional_id → existing real BFD id
  │         All operations under provisional BFD get reassigned
  ├─ Validate: staff was authorized at that time
  ├─ Record reconciliation event
  └─ Return: { provisional_id → real_bfd_id mapping }
```

### Provisional BFD Close (Offline)

If the day ends while still offline:

1. Manager initiates close on POS
2. POS records local closing cash count
3. Local daily summary created (best-effort, not authoritative)
4. On sync: server receives the close request and creates the authoritative snapshot

---

## Flow 4: Multi-Day Offline

If the store operates for multiple days without internet:

```
Day 1 (Monday): Online — normal BFD open/close
Day 2 (Tuesday): No internet
  08:00 — Manager PIN auth → Provisional BFD open for Tuesday
  17:00 — Manager closes Tuesday provisional BFD locally
Day 3 (Wednesday): Still no internet
  08:00 — Manager PIN auth (credential age ~48h, at limit)
  08:01 — Wednesday provisional BFD open (opening cash = Tuesday closing cash)
  17:00 — Wednesday provisional BFD close locally
Day 4 (Thursday): Internet returns
  08:00 — Manager signs in ONLINE (forced Keycloak re-auth)
  08:01 — Sync pushes: Tuesday BFD open → Tuesday ops → Tuesday close →
                        Wednesday BFD open → Wednesday ops → Wednesday close
  Server processes each day sequentially, creating real BFDs for each
```

**Credential age limit:** After `maxCredentialAge` (default 48h), the POS rejects offline PIN auth and displays: "Offline credentials expired. Internet connection required."

---

## BFD Validation Rule (For Other Services)

**The event-fed local projection is authoritative. The synchronous Finance call is a recovery fallback, not the normal path.**

1. Read BFD state from the **local projection** (event-fed from Finance; a plain row in the consuming service's own database — no Redis layer required at this read rate)
2. If the projection is **fresh (staleness ≤ 5 minutes)**: trust it.
   - `OPEN` → all operations permitted
   - `CLOSING` → checkout permitted **only within an already-OPEN money session**; opening new sessions / cash-in / cash-out rejected
   - `CLOSED` → reject
3. If the projection is **stale (> 5 minutes)** — Kafka consumer lag, cold start — AND Finance is reachable: refresh synchronously via `GET /api/v1/bfd/current` and update the projection (this is the only remaining use of the Commerce → Finance sync call; its circuit breaker applies)
4. If stale AND Finance is unreachable: **fail-closed** (reject the operation).
   - Optional branch policy `allow_unverified_cash_sales` (default **OFF**): if last-known state was `OPEN` and staleness ≤ 30 minutes, permit **cash-only** sales flagged `bfd_state_unverified: true` (mirrors the offline provisional philosophy)
5. Offline device exception: a provisional BFD on the device is authoritative locally (unchanged)

**Why 5 minutes and not 30 seconds:** projection freshness is no longer the enforcement mechanism — the **money-session invariant chain is** (see Flow 2, *Concurrency Guarantee*). Sales require an open session, sessions cannot outlive the BFD, so the BFD check at checkout is defense-in-depth for edge cases only (force-closed sessions, replayed offline operations, cold start). Relaxing the bound costs nothing in correctness and removes the Redis `bfd:current` cache and routine sync-refresh traffic entirely.

```java
public void validateBfdAllowsCheckout(UUID branchId, UUID moneySessionId) {
    BfdProjection bfd = bfdProjectionStore.getLatest(branchId);

    if (bfd == null || bfd.isStale(Duration.ofMinutes(5))) {
        // Fallback only: stale or cold projection
        try {
            bfd = financeClient.getCurrentBfd(branchId);
            bfdProjectionStore.update(bfd);
        } catch (ServiceUnavailableException e) {
            // Optional branch policy may allow flagged cash-only sales here
            throw new BfdValidationException(
                "BFD state unknown — financial service unavailable. Operation rejected.",
                HttpStatus.SERVICE_UNAVAILABLE
            );
        }
    }

    // OPEN and CLOSING both allow checkout — but only within an OPEN money session
    if (bfd.status() != BfdStatus.OPEN && bfd.status() != BfdStatus.CLOSING) {
        throw new BfdValidationException(
            "No open business day for branch " + branchId, HttpStatus.CONFLICT);
    }
    moneySessionProjection.requireOpen(moneySessionId); // structural gate
}
```

### Consumer-Side Invariant Enforcement (Finance)

The invariant, stated precisely: *every `commerce.sale.completed` must reference a BFD that was `OPEN` or `CLOSING` at `completed_at`, and an `OPEN` money session.*

When Finance consumes a sale event that violates this (possible via force-closed sessions, offline sync replay, clock skew), it does **not** drop or crash — it posts the entry **flagged into the BFD exception queue** for managerial resolution (attach to the next BFD, or reopen-adjust). Offline sync reconciliation reuses this same queue.

### Branch Schedule Is Advisory — Never Enforcing

The operating schedule registered on the branch (per weekday, including weekend variations) drives:

- **Reminders:** "Business day not opened 30 minutes after scheduled opening"
- **Alerts:** "BFD still OPEN 2 hours past scheduled close" → notify manager/owner
- **Analytics:** schedule adherence, effective operating hours, off-schedule sales patterns

It must **never** gate sales or BFD transitions. Holidays, extended hours, and emergencies deviate from schedule; the BFD state machine is the only operational truth.

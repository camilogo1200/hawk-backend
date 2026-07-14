# Business Flow: Money Sessions (Cashier Shift Management)

> **Version:** 2.1 (Refined — transactional BFD gate + manager force-close)
> **Date:** 2026-07-01
> **Owner:** Finance Service (Money Management module)

---

## Overview

A Money Session represents a cashier's shift at a specific POS device. It tracks:

- Opening cash count (drawer count at shift start)
- All transactions performed during the session
- Closing cash count (drawer count at shift end)
- Cash discrepancy (expected vs actual)

Every financial operation during the session is tagged with the `money_session_id`.

---

## Session Lifecycle

```
NOT_STARTED → OPEN → CLOSING → CLOSED
                  ↗
       PROVISIONALLY_OPEN → RECONCILED → CLOSED
       (offline scenario)
```

---

## Flow 1: Online Session Open

**Type:** Synchronous command
**Auth:** JWT + any staff role with `CASH_SESSION_OPEN` permission

```
POST /api/v1/money/sessions
Authorization: Bearer {jwt}

{
  "branch_id": "branch-007",
  "bfd_id": "bfd-2026-05-20-branch-007",
  "device_id": "device-42",
  "opening_cash_count": {
    "declared_amount": 500.00,
    "denomination_breakdown": {
      "bills_100": 3,
      "bills_50": 2,
      "bills_20": 5,
      "coins": 0.00
    }
  },
  "idempotency_key": "BRF007-019e43d5-sess-open-..."
}

Response (201):
{
  "session_id": "session-5001",
  "staff_id": "staff-456",
  "branch_id": "branch-007",
  "bfd_id": "bfd-2026-05-20-branch-007",
  "device_id": "device-42",
  "status": "OPEN",
  "opened_at": "2026-05-20T08:15:00Z",
  "opening_cash": 500.00
}
```

**Validations:**
- BFD must be `OPEN` for this branch — **not `CLOSING` or `CLOSED`** — enforced transactionally with a row-level lock on the BFD record (`SELECT ... FOR UPDATE`), so a session can never open concurrently with a BFD close (see `01_branch_business_day.md`, *Concurrency Guarantee*)
- No other OPEN session for this staff on this BFD (one session per cashier per day)
- Staff must have `CASH_SESSION_OPEN` permission

---

## Flow 2: Online Session Close

**Type:** Synchronous command
**Auth:** JWT + session owner (same staff) or `BRANCH_MANAGER`

```
POST /api/v1/money/sessions/{sessionId}/close

{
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
  "idempotency_key": "BRF007-019e43d5-sess-close-..."
}

Response (200):
{
  "session_id": "session-5001",
  "status": "CLOSED",
  "closed_at": "2026-05-20T17:00:00Z",
  "opening_cash": 500.00,
  "closing_cash": 1250.00,
  "expected_cash": 1200.00,
  "discrepancy": 50.00,
  "discrepancy_type": "OVER",
  "transaction_summary": {
    "total_transactions": 42,
    "total_cash_sales": 3200.00,
    "total_card_sales": 1800.00,
    "total_cash_ins": 0.00,
    "total_cash_outs": 200.00,
    "total_refunds": 150.00,
    "total_voids": 50.00,
    "net_cash_flow": 2800.00
  }
}
```

**Expected cash calculation:**
```
expected_cash = opening_cash 
  + total_cash_sales 
  + total_cash_ins 
  - total_cash_outs 
  - total_cash_refunds 
  - change_given_total
```

---

## Flow 3: Offline Session (No Internet)

### Opening

The POS creates a local money session when no server connection is available:

```json
{
  "client_operation_id": "BRF007-019e43d5-sess-...",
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
      "denomination_breakdown": { ... }
    }
  }
}
```

All subsequent operations during this session reference this `money_session_id`.

### Closing

```json
{
  "client_operation_id": "BRF007-019e43d5-sess-close-...",
  "type": "CASHIER_SESSION_CLOSE",
  "performed_by": "staff-456",
  "money_session_id": "BRF007-019e43d5-sess-...",
  "local_timestamp": "2026-05-20T17:00:00",
  "data": {
    "closing_cash_count": { "declared_amount": 1250.00 },
    "expected_cash": 1200.00,
    "discrepancy": 50.00,
    "transaction_count": 42,
    "total_handled": 3500.00
  }
}
```

### Sync Reconciliation

When the session operations sync to the server:

1. Server creates the real session record
2. Server maps `provisional_session_id → real_session_id`
3. Server recalculates `expected_cash` from accepted transactions
4. If the server's calculation differs from the device's (due to rejected operations), the discrepancy is updated and the manager is notified

---

## Flow 4: Manager Force-Close (Escape Hatch)

**Type:** Synchronous command
**Auth:** JWT + role `BRANCH_MANAGER` or `ADMIN`
**When:** device crashed / lost / offline with an open session, or the cashier left without closing. This is the mechanism that unblocks BFD close when a session cannot be closed normally.

```
POST /api/v1/money/sessions/{sessionId}/force-close

{
  "reason": "DEVICE_OFFLINE",            // DEVICE_OFFLINE | DEVICE_LOST | CASHIER_UNAVAILABLE | OTHER
  "notes": "Tablet battery died, cashier shift ended",
  "closing_cash_count": null,             // optional — if the drawer cannot be counted now
  "idempotency_key": "BRF007-019e43d5-force-..."
}

Response (200):
{
  "session_id": "session-5001",
  "status": "CLOSED",
  "closed_by": "staff-789",               // the manager, not the session owner
  "close_type": "FORCED",
  "variance_status": "UNCOUNTED",         // COUNTED if closing_cash_count was provided
  "closed_at": "2026-05-20T17:45:00Z"
}
```

**Rules and effects:**

- Fully audited: `performed_by` = manager, original session owner preserved, reason mandatory
- Publishes `finance.money.session_force_closed` (Kafka, partition: `branch_id`)
- If no closing count is provided, the session carries `variance_status: UNCOUNTED` and is flagged in the daily snapshot for later reconciliation
- The affected device receives a WebSocket notification and locks the session locally
- **Offline device case:** operations performed offline under a force-closed session arrive later via sync — they are routed to the **BFD exception queue** (see `01_branch_business_day.md`) for managerial reconciliation, never silently applied or dropped

---

## Session Data in Daily Snapshots

When the BFD closes, each money session is included in the `BranchDailySnapshot`:

```java
record SessionRecord(
    UUID sessionId,
    String staffId,
    String staffName,
    String role,
    Instant sessionStart,
    Instant sessionEnd,
    int transactionCount,
    Money totalHandled,
    Money openingCash,
    Money closingCash,
    Money expectedCash,
    Money discrepancy,
    List<UUID> transactionIds
) {}
```

---

## Business Rules

| Rule | Description |
|------|-------------|
| One session per cashier per BFD | A cashier cannot open two sessions on the same business day |
| Session must be within BFD | Session open/close timestamps must fall within the BFD open/close window |
| Sales require an OPEN session | Every checkout must reference an OPEN money session — this is the structural gate that makes BFD-state freshness a defense-in-depth concern rather than the enforcement mechanism |
| No new sessions while BFD is CLOSING | Once the manager triggers begin-close ("last call"), session open requests are rejected; existing sessions continue until the cashier closes them |
| BFD cannot close with open sessions | Enforced transactionally (row lock on BFD). Close attempts return 409 with the list of open sessions and their owners |
| Force-close is audited | Manager force-close records the reason, flags `UNCOUNTED` variance when no drawer count was possible, and notifies the affected device |
| Discrepancy alerting | If cash discrepancy exceeds a configurable threshold, an alert is sent to the branch manager |
| Session transfer | A manager can transfer a session from one device to another (e.g., if a device fails) — online only |

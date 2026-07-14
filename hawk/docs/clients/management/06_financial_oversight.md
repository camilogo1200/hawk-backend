# Management Web — Financial Oversight

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Overview

The management client provides financial oversight capabilities for branch managers, regional managers, and finance officers. This includes BFD monitoring, daily snapshot review, discrepancy tracking, money position monitoring, and financial reports.

---

## BFD Monitoring

### Branch BFD Status Dashboard

```
GET /api/v1/bfd/status?organization_id=org-001

Response:
{
  "branches": [
    {
      "branch_id": "branch-007",
      "branch_name": "Downtown Store",
      "bfd_status": "OPEN",
      "bfd_id": "bfd-2026-05-20-branch-007",
      "opened_by": "Carlos Martinez",
      "opened_at": "2026-05-20T08:00:00Z",
      "open_sessions": 2,
      "transactions_today": 47
    },
    {
      "branch_id": "branch-012",
      "branch_name": "Mall Outlet",
      "bfd_status": "CLOSED",
      "last_closed_at": "2026-05-19T18:00:00Z",
      "last_snapshot_id": "snapshot-2026-05-19-branch-012"
    },
    {
      "branch_id": "branch-015",
      "branch_name": "Airport Kiosk",
      "bfd_status": "NO_BFD_TODAY",
      "last_closed_at": "2026-05-18T17:00:00Z"
    }
  ]
}
```

### Dashboard UI

```
┌─────────────────────────────────────────────────────────────┐
│  Business Day Status — All Branches                          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Branch          │ Status   │ Opened  │ Sessions │ Txns│   │
│  ├─────────────────┼──────────┼─────────┼──────────┼─────┤   │
│  │ Downtown Store  │ ● OPEN   │ 08:00   │ 2 active │  47 │   │
│  │ Mall Outlet     │ 🔶 CLOSING│ 08:05   │ 1 active │  63 │   │
│  │ Uptown Store    │ ○ CLOSED │ (yest.) │ —        │   — │   │
│  │ Airport Kiosk   │ ⚠ NO BFD │ (2 days)│ —        │   — │   │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ⚠ Airport Kiosk has not opened a business day in 2 days    │
│  ℹ Downtown open 2h past scheduled close (advisory alert)   │
└─────────────────────────────────────────────────────────────┘
```

The **Sessions** count is clickable → live open-sessions panel (owner, device, since) with per-session **[🔔 Remind]** and **[⛔ Force-close]** actions (audited, reason required, `UNCOUNTED` variance flag when no count is possible).

### Remote BFD Close (v2.1 — two-step, session-gated)

Managers can drive the close from here, same protocol as the POS:

1. **[Begin Close — Last Call]** → BFD → `CLOSING`: branch devices show the last-call banner, no new sessions can open, sales continue in open sessions.
2. **[Close Day]** → on **409 `BFD_CLOSE_BLOCKED_OPEN_SESSIONS`** the open-sessions list renders inline (Remind / Force-close per row); on success, snapshot summary displayed.

Schedule-based *advisory* alerts (from the branch operating schedule): "not opened 30 min after scheduled opening", "still open 2h past scheduled close" — reminders and notifications only, never enforcement.

---

## BFD History

### List BFD History for Branch

```
GET /api/v1/bfd/history?branch_id=branch-007&from=2026-05-01&to=2026-05-20&page=0&size=20

Response:
{
  "content": [
    {
      "bfd_id": "bfd-2026-05-20-branch-007",
      "business_date": "2026-05-20",
      "status": "OPEN",
      "opened_by": "Carlos Martinez",
      "opened_at": "2026-05-20T08:00:00Z",
      "closed_by": null,
      "closed_at": null,
      "snapshot_id": null
    },
    {
      "bfd_id": "bfd-2026-05-19-branch-007",
      "business_date": "2026-05-19",
      "status": "CLOSED",
      "opened_by": "Carlos Martinez",
      "opened_at": "2026-05-19T08:00:00Z",
      "closed_by": "Carlos Martinez",
      "closed_at": "2026-05-19T18:00:00Z",
      "snapshot_id": "snapshot-2026-05-19-branch-007",
      "total_revenue": 5200.00,
      "cash_discrepancy": 0.00,
      "transaction_count": 65
    }
  ]
}
```

---

## Daily Snapshots

The daily snapshot is an immutable financial summary created when the BFD closes. It contains comprehensive data about the day's financial operations.

### View Daily Snapshot

```
GET /api/v1/snapshots/{snapshotId}

Response:
{
  "snapshot_id": "snapshot-2026-05-19-branch-007",
  "branch_id": "branch-007",
  "business_date": "2026-05-19",
  "created_at": "2026-05-19T18:00:00Z",
  
  "opening_state": {
    "opened_by": "Carlos Martinez",
    "opened_at": "2026-05-19T08:00:00Z",
    "opening_cash": 500.00,
    "denomination_breakdown": { ... }
  },
  
  "closing_state": {
    "closed_by": "Carlos Martinez",
    "closed_at": "2026-05-19T18:00:00Z",
    "closing_cash": 2750.00,
    "denomination_breakdown": { ... },
    "expected_cash": 2700.00,
    "cash_discrepancy": 50.00,
    "discrepancy_type": "OVER"
  },
  
  "transaction_summary": {
    "total_transactions": 65,
    "total_cash_sales": 3200.00,
    "total_card_sales": 1800.00,
    "total_mixed_sales": 200.00,
    "total_revenue": 5200.00,
    "total_tax_collected": 988.00,
    "total_cash_ins": 0.00,
    "total_cash_outs": 200.00,
    "total_refunds": 150.00,
    "total_voids": 50.00,
    "net_cash_flow": 2700.00
  },
  
  "money_summary": {
    "accounts": [
      {
        "account_type": "CASH_DRAWER",
        "opening_balance": 500.00,
        "deposits": 3200.00,
        "withdrawals": 950.00,
        "closing_balance": 2750.00,
        "expected_balance": 2700.00,
        "discrepancy": 50.00
      },
      {
        "account_type": "CARD_RECEIPTS",
        "total_processed": 1800.00,
        "refunds_processed": 0.00,
        "net_total": 1800.00
      }
    ]
  },
  
  "sessions": [
    {
      "session_id": "session-5001",
      "staff_id": "staff-456",
      "staff_name": "Ana Rodriguez",
      "role": "CASHIER",
      "session_start": "2026-05-19T08:15:00Z",
      "session_end": "2026-05-19T17:00:00Z",
      "transaction_count": 42,
      "total_handled": 3500.00,
      "opening_cash": 300.00,
      "closing_cash": 1050.00,
      "expected_cash": 1000.00,
      "discrepancy": 50.00
    },
    {
      "session_id": "session-5002",
      "staff_id": "staff-789",
      "staff_name": "Carlos Martinez",
      "role": "BRANCH_MANAGER",
      "session_start": "2026-05-19T08:00:00Z",
      "session_end": "2026-05-19T18:00:00Z",
      "transaction_count": 23,
      "total_handled": 1700.00,
      "opening_cash": 200.00,
      "closing_cash": 1700.00,
      "expected_cash": 1700.00,
      "discrepancy": 0.00
    }
  ],
  
  "adjustments": []
}
```

### Snapshot Detail UI

```
┌─────────────────────────────────────────────────────────────┐
│  Daily Report: Downtown Store — May 19, 2026                 │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Financial Summary                                      │  │
│  │                                                        │  │
│  │ Opening Cash:         $500.00                         │  │
│  │ Cash Sales:           $3,200.00                       │  │
│  │ Card Sales:           $1,800.00                       │  │
│  │ Mixed Sales:          $200.00                         │  │
│  │ Total Revenue:        $5,200.00                       │  │
│  │ Tax Collected:        $988.00                         │  │
│  │ Cash-ins:             $0.00                           │  │
│  │ Cash-outs:            -$200.00                        │  │
│  │ Refunds:              -$150.00                        │  │
│  │ Voids:                -$50.00                         │  │
│  │ ─────────────────────────────────                     │  │
│  │ Expected Cash:        $2,700.00                       │  │
│  │ Actual Cash:          $2,750.00                       │  │
│  │ Discrepancy:          +$50.00 (OVER) ⚠️              │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Cashier Sessions                                       │  │
│  │                                                        │  │
│  │ Ana Rodriguez (Cashier)  08:15-17:00                  │  │
│  │   42 transactions │ $3,500 handled │ Disc: +$50 ⚠️   │  │
│  │                                                        │  │
│  │ Carlos Martinez (Manager)  08:00-18:00                │  │
│  │   23 transactions │ $1,700 handled │ Disc: $0 ✅      │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  [Export PDF]  [Export CSV]  [View Transactions]              │
└─────────────────────────────────────────────────────────────┘
```

---

## BFD Exception Queue (v2.1)

**Route:** `/finance/exceptions` — the review screen for events that violated the BFD invariant and were flagged instead of dropped: sales/payments replayed from offline sync after their BFD closed, and operations from force-closed sessions.

```
┌──────────────────────────────────────────────────────────────┐
│  BFD Exceptions — Downtown Store          (2 pending)        │
│                                                              │
│  ⚠ Cash sale $85.00 · device-42 · Ana Ruiz                   │
│    Performed (offline): Jul 01 17:55 · BFD closed: 17:40     │
│    Source: offline sync replay                               │
│    [ Attach to BFD Jul 01 (reopen-adjust) ]                  │
│    [ Attach to next BFD (Jul 02) ]                           │
│    [ View operation detail ]                                 │
│                                                              │
│  ⚠ Cash-in $200.00 · session force-closed (device offline)   │
│    [ Attach to next BFD ]  [ View detail ]                   │
└──────────────────────────────────────────────────────────────┘
```

- Every resolution is audited (who, when, which option) and posts the corresponding ledger/snapshot adjustment
- Pending exceptions badge the Finance nav item; unresolved > 24h escalates (notification to admin)
- Resolving into a closed day creates a **post-close adjustment** on its snapshot (below) — the snapshot itself is never modified

## Post-Close Adjustments

After a snapshot is created, it is **never modified**. Adjustments are recorded separately:

```
POST /api/v1/snapshots/{snapshotId}/adjustments
Authorization: Bearer {jwt} (ADMIN or FINANCE_OFFICER)

{
  "adjustment_type": "DISCREPANCY_RESOLUTION",
  "amount": 50.00,
  "reason": "Cash found in back office. Discrepancy resolved.",
  "adjusted_by": "staff-789"
}

Response (201):
{
  "adjustment_id": "adj-001",
  "snapshot_id": "snapshot-2026-05-19-branch-007",
  "adjustment_type": "DISCREPANCY_RESOLUTION",
  "amount": 50.00,
  "reason": "Cash found in back office. Discrepancy resolved.",
  "adjusted_by": "Carlos Martinez",
  "created_at": "2026-05-20T09:00:00Z"
}
```

---

## Money Position Monitoring

### Real-Time Cash Position

```
GET /api/v1/money/position?branch_id=branch-007

Response:
{
  "branch_id": "branch-007",
  "as_of": "2026-05-20T14:30:00Z",
  "bfd_id": "bfd-2026-05-20-branch-007",
  "positions": [
    {
      "account_type": "CASH_DRAWER",
      "device_id": "device-42",
      "staff_name": "Ana Rodriguez",
      "current_balance": 1350.00,
      "opening_balance": 300.00,
      "net_cash_flow": 1050.00
    },
    {
      "account_type": "CASH_DRAWER",
      "device_id": "device-43",
      "staff_name": "Carlos Martinez",
      "current_balance": 850.00,
      "opening_balance": 200.00,
      "net_cash_flow": 650.00
    }
  ],
  "total_cash_position": 2200.00,
  "total_card_receipts": 1200.00
}
```

### Multi-Branch Overview

```
GET /api/v1/money/position/overview?organization_id=org-001

Response:
{
  "branches": [
    {
      "branch_id": "branch-007",
      "branch_name": "Downtown Store",
      "total_cash": 2200.00,
      "total_cards": 1200.00,
      "active_sessions": 2,
      "bfd_status": "OPEN"
    },
    {
      "branch_id": "branch-012",
      "branch_name": "Mall Outlet",
      "total_cash": null,
      "total_cards": null,
      "active_sessions": 0,
      "bfd_status": "CLOSED"
    }
  ],
  "organization_total_cash": 2200.00,
  "organization_total_cards": 1200.00
}
```

---

## Discrepancy Reports

### Discrepancy History

```
GET /api/v1/reports/discrepancies?branch_id=branch-007&from=2026-05-01&to=2026-05-20

Response:
{
  "discrepancies": [
    {
      "date": "2026-05-19",
      "bfd_id": "bfd-2026-05-19-branch-007",
      "total_discrepancy": 50.00,
      "type": "OVER",
      "resolved": true,
      "sessions_with_discrepancy": [
        {
          "staff_name": "Ana Rodriguez",
          "discrepancy": 50.00,
          "type": "OVER"
        }
      ]
    },
    {
      "date": "2026-05-15",
      "bfd_id": "bfd-2026-05-15-branch-007",
      "total_discrepancy": -25.00,
      "type": "SHORT",
      "resolved": false,
      "sessions_with_discrepancy": [
        {
          "staff_name": "Pedro Gomez",
          "discrepancy": -25.00,
          "type": "SHORT"
        }
      ]
    }
  ],
  "summary": {
    "total_days_with_discrepancy": 2,
    "total_over": 50.00,
    "total_short": -25.00,
    "net_discrepancy": 25.00
  }
}
```

---

## Transaction History

### Browse Transactions

```
GET /api/v1/sales?branch_id=branch-007&bfd_id=bfd-2026-05-20&page=0&size=20

Response:
{
  "content": [
    {
      "sale_id": "sale-10042",
      "receipt_number": "RCP-2026-05-20-0042",
      "total": 150.00,
      "payment_method": "CASH",
      "staff_name": "Ana Rodriguez",
      "created_at": "2026-05-20T09:15:00Z",
      "status": "COMPLETED",
      "was_offline": false
    }
  ],
  "page": { ... }
}
```

### Transaction Detail

```
GET /api/v1/sales/{saleId}

Response includes full sale with line items, payment details, and audit trail.
```

Filters available: date range, staff, payment method, status (completed/voided/refunded), offline/online origin, amount range.

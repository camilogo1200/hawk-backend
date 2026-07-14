# Management Web — Approvals & Audit Trail

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Overview

The management UI provides tools for managing approval workflows and reviewing audit trails. Branch managers handle approval requests from POS devices. Finance officers and admins review flagged operations, offline activity, and the complete audit log.

---

## Approval Management

### Approval State Machine

```
PENDING → APPROVED → EXECUTED
       → REJECTED
       → EXPIRED (configurable timeout)
       → ESCALATED (auto-escalate after threshold)
```

### Pending Approvals View

```
GET /api/v1/approvals?branch_id=branch-007&status=PENDING

Response:
{
  "approvals": [
    {
      "approval_id": "appr-001",
      "type": "VOID_APPROVAL",
      "status": "PENDING",
      "requested_by": {
        "staff_id": "staff-456",
        "name": "Ana Rodriguez",
        "role": "CASHIER"
      },
      "branch_id": "branch-007",
      "target": {
        "entity_type": "SALE",
        "entity_id": "sale-10042",
        "receipt_number": "RCP-2026-05-20-0042",
        "amount": 150.00
      },
      "reason": "Customer changed their mind",
      "requested_at": "2026-05-20T14:30:00Z",
      "expires_at": "2026-05-20T14:40:00Z",
      "time_remaining_seconds": 420
    }
  ]
}
```

### Approval UI

```
┌─────────────────────────────────────────────────────────────┐
│  Pending Approvals (3)                                       │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ 🔴 VOID REQUEST                    Expires in 7 min   │  │
│  │                                                        │  │
│  │ Requested by: Ana Rodriguez (Cashier)                 │  │
│  │ Sale: RCP-2026-05-20-0042  │  Amount: $150.00        │  │
│  │ Reason: "Customer changed their mind"                 │  │
│  │                                                        │  │
│  │ [Approve ✓]  [Reject ✗]  [View Sale Details]         │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ 🟡 CASH-OUT APPROVAL               Expires in 3 min   │  │
│  │                                                        │  │
│  │ Requested by: Pedro Gomez (Cashier)                   │  │
│  │ Amount: $250.00  │  Reason: "Supplier payment"        │  │
│  │                                                        │  │
│  │ [Approve ✓]  [Reject ✗]                               │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Approve/Reject

```
PUT /api/v1/approvals/{approvalId}
Authorization: Bearer {jwt} (BRANCH_MANAGER)

{
  "decision": "APPROVED",
  "decided_by": "staff-789",
  "notes": "Verified with customer at register"
}

Response (200):
{
  "approval_id": "appr-001",
  "status": "APPROVED",
  "decided_by": "Carlos Martinez",
  "decided_at": "2026-05-20T14:32:00Z",
  "executed": true,
  "result": {
    "sale_id": "sale-10042",
    "status": "VOIDED"
  }
}
```

When approved:
1. Approval record updated
2. Target operation executed (void, refund, etc.)
3. Result pushed to cashier's POS device via WebSocket
4. Domain events published (e.g., `commerce.sale.voided`)

### Approval History

```
GET /api/v1/approvals/history?branch_id=branch-007&from=2026-05-01&to=2026-05-20

Response:
{
  "content": [
    {
      "approval_id": "appr-001",
      "type": "VOID_APPROVAL",
      "status": "APPROVED",
      "requested_by": "Ana Rodriguez",
      "decided_by": "Carlos Martinez",
      "approval_method": "ONLINE",
      "requested_at": "2026-05-20T14:30:00Z",
      "decided_at": "2026-05-20T14:32:00Z",
      "target_amount": 150.00
    },
    {
      "approval_id": "appr-002",
      "type": "REFUND_APPROVAL",
      "status": "APPROVED",
      "requested_by": "Pedro Gomez",
      "decided_by": "Carlos Martinez",
      "approval_method": "OFFLINE_PIN",
      "requested_at": "2026-05-19T15:30:00Z",
      "decided_at": "2026-05-19T15:31:00Z",
      "target_amount": 50.00
    }
  ]
}
```

---

## Audit Trail

### Flagged Operations

Operations that were accepted but flagged for review during sync:

```
GET /api/v1/audit/flagged?branch_id=branch-007&status=UNREVIEWED

Response:
{
  "flagged_operations": [
    {
      "client_operation_id": "BRF007-019e43d5-...",
      "type": "VOID_SALE",
      "performed_by": {
        "staff_id": "staff-456",
        "name": "Ana Rodriguez"
      },
      "approved_by": {
        "staff_id": "staff-789",
        "name": "Carlos Martinez"
      },
      "flag_reason": "Manager permissions were revoked at 16:00. Operation performed at 17:15 with OFFLINE_PIN approval.",
      "local_timestamp": "2026-05-19T17:15:00Z",
      "synced_at": "2026-05-20T08:05:00Z",
      "server_entity_id": "sale-10042",
      "amount": 150.00,
      "review_status": "UNREVIEWED"
    }
  ]
}
```

### Flagged Operations UI

```
┌─────────────────────────────────────────────────────────────┐
│  Flagged Operations (2 unreviewed)                           │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ ⚠️ VOID SALE — Performed with revoked permissions     │  │
│  │                                                        │  │
│  │ Staff: Ana Rodriguez │ Date: May 19, 17:15 (offline)  │  │
│  │ Approved by: Carlos Martinez (OFFLINE_PIN)             │  │
│  │ Amount: $150.00                                        │  │
│  │                                                        │  │
│  │ Flag: Manager permissions were revoked at 16:00.       │  │
│  │ Operation performed at 17:15 with offline approval.    │  │
│  │                                                        │  │
│  │ [Acknowledge ✓]  [Escalate ↑]  [View Details]         │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Review Flagged Operation

```
PATCH /api/v1/audit/flagged/{clientOperationId}/review
Authorization: Bearer {jwt} (BRANCH_MANAGER or ADMIN)

{
  "review_status": "ACKNOWLEDGED",
  "review_notes": "Verified operation was legitimate. Permissions were revoked after staff had already been approved offline.",
  "reviewed_by": "staff-789"
}
```

### Rejected Operations

Operations rejected during sync (different from flagged — these were not processed):

```
GET /api/v1/audit/rejected?branch_id=branch-007

Response:
{
  "rejected_operations": [
    {
      "client_operation_id": "BRF007-019e43d5-...",
      "type": "CASH_SALE",
      "performed_by": "Ana Rodriguez",
      "local_timestamp": "2026-05-19T17:15:00Z",
      "rejection_reason": "BFD_CLOSED_AT_17:00",
      "amount": 75.00,
      "resolution_status": "UNRESOLVED"
    }
  ]
}
```

---

## Offline Activity Report

Comprehensive view of all offline operations for a branch:

```
GET /api/v1/audit/offline-activity?branch_id=branch-007&from=2026-05-19&to=2026-05-20

Response:
{
  "offline_periods": [
    {
      "start": "2026-05-19T17:00:00Z",
      "end": "2026-05-20T08:00:00Z",
      "duration_hours": 15,
      "devices_affected": ["device-42", "device-43"],
      "operations_count": 47,
      "operations_by_type": {
        "CASH_SALE": 35,
        "CARD_SALE_TERMINAL": 8,
        "CASH_IN": 1,
        "VOID_SALE": 1,
        "CASH_REFUND": 1,
        "SESSION_OPEN": 2,
        "SESSION_CLOSE": 2,
        "BFD_OPEN": 1,
        "BFD_CLOSE": 1
      },
      "sync_results": {
        "accepted": 44,
        "rejected": 2,
        "flagged": 1
      },
      "total_offline_revenue": 4800.00,
      "authenticated_via": "LOCAL_PIN"
    }
  ]
}
```

---

## General Audit Log

All management actions are logged:

```
GET /api/v1/audit/log?branch_id=branch-007&from=2026-05-20&page=0&size=50

Response:
{
  "content": [
    {
      "audit_id": "audit-001",
      "action": "STAFF_CREATED",
      "performed_by": "Carlos Martinez",
      "target": "Ana Rodriguez (staff-456)",
      "timestamp": "2026-05-20T08:00:00Z",
      "details": { "role": "CASHIER", "branch": "branch-007" },
      "ip_address": "192.168.1.100"
    },
    {
      "audit_id": "audit-002",
      "action": "BFD_OPENED",
      "performed_by": "Carlos Martinez",
      "target": "bfd-2026-05-20-branch-007",
      "timestamp": "2026-05-20T08:00:00Z",
      "details": { "opening_cash": 500.00 }
    },
    {
      "audit_id": "audit-003",
      "action": "PRODUCT_PRICE_CHANGED",
      "performed_by": "Admin User",
      "target": "Widget A (prod-100)",
      "timestamp": "2026-05-20T09:00:00Z",
      "details": { "old_price": 25.00, "new_price": 27.50 }
    }
  ]
}
```

### Auditable Actions

| Category | Actions |
|----------|---------|
| Staff | Created, updated, deactivated, suspended, transferred, PIN reset, permissions changed |
| Branch | Created, configured, suspended, closed |
| Device | Enrolled, activated, suspended, revoked |
| Product | Created, updated, deactivated, price changed, bulk import |
| BFD | Opened, closed, provisional reconciled |
| Approval | Requested, approved, rejected, expired |
| Financial | Cash-in, cash-out, void, refund, discrepancy adjustment |
| Sync | Batch received, operations processed, rejections, flags |

### Audit Filters

Available filters for the audit log:
- Date range (from/to)
- Performed by (staff_id)
- Action type
- Target entity type
- Branch
- Source (management web, POS online, POS offline sync)

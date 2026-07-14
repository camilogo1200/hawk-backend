# Business Flow: POS Bootstrap (Session Init)

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20
> **Pattern:** Parallel Client-Initiated Requests (Option A)

---

## Overview

When a cashier starts their session on the POS Android app, the device needs data from multiple services. Instead of a single "Session Context Service" that aggregates everything, the **POS client orchestrates parallel HTTP requests** directly to the services it needs.

**Rationale:**
- No single bottleneck — if one service is slow, others still respond
- Progressive UI loading — the POS renders incrementally as each response arrives
- No wrapper service to maintain — the client orchestrates reads
- Cache-friendly — each endpoint has its own cache TTL
- Reads are safe — no state mutation, no compensation needed

---

## Bootstrap Contract

The POS client calls these endpoints after successful authentication. The first call (auth) must complete before the parallel calls begin. All subsequent calls are independent and fire in parallel.

### Step 1: Authentication (Sequential — Must Complete First)

```
POST /api/v1/auth/session/init
  → Keycloak OAuth2 token exchange
  → Returns: JWT (access + refresh), staff profile, device session token
  → POS caches credentials locally for offline use
```

### Step 2: Parallel Data Fetch (All Independent)

```
All requests include: Authorization: Bearer {jwt}, X-Device-Id: {device_id}

┌─────────────────────────────────────────────────────────────────┐
│  PARALLEL REQUESTS (fired simultaneously after auth)            │
│                                                                  │
│  GET /api/v1/finance/bfd/current?branch_id={id}                 │
│    → Current BFD state (OPEN/CLOSING/CLOSED, cash, opened_by)   │
│    → Cached until BFD_STATE_CHANGED WebSocket signal (no TTL)    │
│    → If BFD not open → POS shows "Day not opened" prompt         │
│                                                                  │
│  GET /api/v1/products/catalog-snapshot?branch_id={id}            │
│    → Full product catalog for this branch                        │
│    → Cache TTL: 1 hour                                           │
│    → ETag support for conditional GET (304 Not Modified)         │
│                                                                  │
│  GET /api/v1/staff/{staffId}/permissions                        │
│    → Effective permissions for this user at this branch          │
│    → Cache TTL: session lifetime                                 │
│                                                                  │
│  GET /api/v1/finance/money/position?branch_id={id}              │
│    → Current cash position (for display)                         │
│    → Cache TTL: 30 seconds                                       │
│                                                                  │
│  GET /api/v1/sales/pending?branch_id={id}&device_id={id}        │
│    → Any pending/interrupted sales on this device                │
│    → Cache TTL: none (must be fresh)                             │
│                                                                  │
│  GET /api/v1/sync/pull?since_sequence={last}&categories=all     │
│    → Delta updates since last sync (products, staff, config)     │
│    → Applied to local cache immediately                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Step 3: POS UI Renders Progressively

```
As each response arrives:
  ├─ BFD response    → Show "Day Open" indicator or "Open Day" prompt
  ├─ Permissions     → Enable/disable menu items based on role
  ├─ Catalog         → Populate product grid
  ├─ Money position  → Show cash drawer status
  ├─ Pending sales   → Resume interrupted sale if any
  └─ Sync pull       → Update local cache with missed changes
```

---

## Offline Bootstrap

When the POS starts with no internet (Tuesday-no-internet scenario):

```
Step 1: Local PIN Authentication (see offline_sync_protocol.md)
Step 2: Load ALL data from local Room/SQLite cache
  ├─ Products from cached_products table
  ├─ Staff permissions from cached_credentials table
  ├─ BFD state from cached_bfd table (may be provisional)
  ├─ Pending sales from pending_operations table
  └─ Branch config from cached_branch_config table
Step 3: Show offline indicator in UI
Step 4: Skip sync/pull (no server available)
```

---

## Response Contracts

### BFD Current State

```json
GET /api/v1/finance/bfd/current?branch_id=branch-007

200 OK:
{
  "bfd_id": "bfd-2026-05-20-branch-007",
  "branch_id": "branch-007",
  "business_date": "2026-05-20",
  "status": "OPEN",
  "opened_by": {
    "staff_id": "staff-789",
    "display_name": "Carlos M."
  },
  "opened_at": "2026-05-20T08:00:00Z",
  "opening_cash": 500.00
}

404 Not Found (no BFD open today):
{
  "message": "No BFD found for branch-007 on 2026-05-20",
  "last_closed_date": "2026-05-19"
}
```

### Product Catalog Snapshot

```json
GET /api/v1/products/catalog-snapshot?branch_id=branch-007
If-None-Match: "etag-abc123"

200 OK (or 304 Not Modified if ETag matches):
{
  "branch_id": "branch-007",
  "snapshot_at": "2026-05-20T08:00:00Z",
  "etag": "etag-def456",
  "products": [
    {
      "product_id": "prod-100",
      "sku": "WDG-A-001",
      "name": "Widget A",
      "category": "Widgets",
      "price": 25.00,
      "tax_rate": 0.16,
      "is_active": true
    }
  ],
  "total_products": 342
}
```

### Staff Permissions

```json
GET /api/v1/staff/staff-456/permissions

200 OK:
{
  "staff_id": "staff-456",
  "display_name": "Ana R.",
  "role": "CASHIER",
  "branch_id": "branch-007",
  "permissions": [
    "SALE_CREATE", "SALE_VIEW", "PAYMENT_CASH",
    "PAYMENT_CARD", "CASH_IN", "CASH_OUT_SMALL",
    "REFUND_VIEW", "PRODUCT_VIEW"
  ],
  "restricted": [
    "VOID_SALE", "REFUND_EXECUTE", "BFD_OPEN", "BFD_CLOSE",
    "CASH_OUT_LARGE", "STAFF_MANAGE"
  ]
}
```

### Money Position

```json
GET /api/v1/finance/money/position?branch_id=branch-007

200 OK:
{
  "branch_id": "branch-007",
  "bfd_id": "bfd-2026-05-20-branch-007",
  "as_of": "2026-05-20T10:30:00Z",
  "accounts": [
    {
      "account_name": "Main Cash Drawer",
      "account_type": "CASH",
      "balance": 1250.00
    },
    {
      "account_name": "Card Receipts",
      "account_type": "CARD",
      "balance": 3400.00
    }
  ],
  "total_cash": 1250.00,
  "total_all": 4650.00
}
```

### Pending Sales

```json
GET /api/v1/sales/pending?branch_id=branch-007&device_id=device-42

200 OK:
{
  "pending_sales": [
    {
      "sale_id": "sale-10041",
      "status": "DRAFT",
      "items_count": 3,
      "subtotal": 75.00,
      "created_at": "2026-05-20T10:25:00Z",
      "last_updated": "2026-05-20T10:28:00Z"
    }
  ]
}
```

---

## Error Handling

| Scenario | POS Behavior |
|----------|-------------|
| Auth fails | Show login screen, cannot proceed |
| BFD endpoint fails | Show "Unable to verify business day status. Retry?" |
| Catalog endpoint fails | Use cached catalog. Show "Catalog may be outdated" warning |
| Permissions endpoint fails | Use cached permissions. Show "Permissions may be outdated" |
| Money position fails | Hide money display. Non-blocking. |
| Pending sales fails | Skip resume. Non-blocking. |
| All endpoints fail after auth | Fall back to full offline mode (if credentials cached) |

---

## WebSocket Connection (Post-Bootstrap)

After bootstrap completes, the POS establishes a persistent WebSocket connection for real-time updates:

```
WS /ws/pos?branch_id=branch-007&device_id=device-42
Authorization: Bearer {jwt}

Server pushes:
  ├─ BFD state changes (opened, closed)
  ├─ Product price changes
  ├─ Staff deactivations (force re-auth if current user)
  ├─ Sync batch completion results
  └─ Approval notifications (manager devices)
```

If the WebSocket disconnects, the POS falls back to polling `/sync/pull` every 30 seconds until the connection is re-established.

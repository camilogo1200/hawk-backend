# POS Android — Orders Module

> **Version:** 2.1 (Refined)
> **Date:** 2026-07-01
> **Backend:** Fulfillment Service (orders, deliveries) + Commerce (payments with `order_id`)
> **Intent fit:** **OMS at the register** — the second half of the critical path: order created at sale → payments registered against the order over its life → time tracking visible → delivery marked at handover.

---

## Goal

Let branch staff **find an order, take money against it, and hand it over** — with the promised date and the payment balance always visible. Production management has its own section (see `12_production.md`); management-level oversight (kanban, scheduling, cancellations) lives in the Management Web.

---

## Navigation

`Orders` is a top-level destination in the POS bottom navigation:

```
[ Sell ]  [ Orders ]  [ Customers ]  [ Money ]  [ More ]
```

---

## Screens & Components

### 1. Order List (branch-scoped)

```
┌──────────────────────────────────────────────────┐
│  Orders                     [🔍 phone / order #] │
│  Filters: (All) (In production) (Ready) (Overdue)│
│                                                  │
│  #ORD-0119  Ana Ruiz          READY              │
│  Promised: Jul 02 · Balance: $50.00 ⚠            │
│                                                  │
│  #ORD-0117  Andrés Gómez      IN_PROGRESS        │
│  Promised: Jun 30 · OVERDUE 🔴 · Paid in full ✓  │
└──────────────────────────────────────────────────┘
```

- **Overdue** = `promised_date < today` and not `DELIVERED/CANCELLED` — red badge. This is order-time-tracking made visible at the counter.
- Search by customer phone (via local customer directory) or order number
- Data: `GET /api/v1/orders?branch_id=&status=&overdue=` — cached in Room (`orders_cache`) for offline browsing; refreshed on `ORDER_STATUS_CHANGED` WebSocket signal

### 2. Order Detail

```
┌──────────────────────────────────────────────────┐
│  #ORD-0119 · Ana Ruiz · 📞 300 123 4567          │
│  Promised: Jul 02        Status: READY           │
│                                                  │
│  Timeline (read-only)                            │
│   ● Created        Jun 25 10:30  (Ana P.)        │
│   ● In production  Jun 25 14:02  (Workshop)      │
│   ● Ready          Jul 01 09:15  (Workshop)      │
│                                                  │
│  Items: 1× Custom cabinet door  $200.00          │
│                                                  │
│  Payments                                        │
│   Deposit   Jun 25   $100.00                     │
│   Installm. Jun 28    $50.00                     │
│   ──────────────────────────                     │
│   Total $200.00 · Paid $150.00 · Balance $50.00  │
│                                                  │
│  [ 💵 Take Payment ]      [ 📦 Mark Delivered ]  │
└──────────────────────────────────────────────────┘
```

- **Timeline** is rendered from `order_status_history` — read-only on the POS
- **Payments panel** is the Fulfillment payment-balance projection; while offline it is computed from cached data + locally queued payments

### 3. Take Payment on Order

Runs the **normal checkout sheet** (cash / card / split — identical UX to `04_sales_and_checkout.md`), because an order payment IS a POS money capture: it requires an OPEN money session and an OPEN BFD, hits the drawer, and appears in the session summary.

```
Take Payment →
  1. Amount picker: [ Remaining balance $50.00 ] or custom (≤ balance)
  2. Checkout sheet (payment methods, change calculation)
  3. On success: payment recorded with order_id
     kind derived server-side: INSTALLMENT (balance remains) | SETTLEMENT (balance = 0)
  4. Order detail refreshes balance; receipt offered (digital if consented customer)
```

- API path: standard checkout with `{ "order_id": "..." }` in the payment payload → `commerce.payment.succeeded {order_id}` → Fulfillment updates balance
- **Overpayment is rejected** client-side and server-side (`amount ≤ balance`)

### 4. Mark Delivered (Handover)

```
Mark Delivered →
  1. Balance gate check (see below)
  2. Handover form:
     - Recipient name* (prefilled with customer name)
     - Signature capture (optional, canvas)
     - Photo (optional, camera)
  3. POST /api/v1/deliveries/{id}/handover
  4. Order → DELIVERED; Finance recognizes deposit as revenue (async)
```

**Balance gate:** if branch policy `require_settled_balance_before_handover = true` and balance > 0, the button is disabled and replaced with:

```
┌──────────────────────────────────────────────────┐
│  ⚠ Balance pending: $50.00                       │
│  Delivery requires full payment at this branch.  │
│  [ 💵 Take Payment First ]                        │
└──────────────────────────────────────────────────┘
```

(Same structured-rejection UX pattern as the BFD close 409 — the block explains itself and offers the resolving action. A manager-permission override exists **only** in the Management Web, audited.)

---

## Order Creation

Orders are **not created from this module** — they are created by the checkout fork in the Sale flow when a line item requires fulfillment (see `04_sales_and_checkout.md` → *Order Checkout*). This module manages orders after they exist.

---

## Local Storage

```sql
CREATE TABLE orders_cache (
    order_id        TEXT PRIMARY KEY,     -- or provisional until sync
    order_number    TEXT,
    customer_id     TEXT,
    customer_name   TEXT,                 -- denormalized for offline display
    status          TEXT NOT NULL,
    promised_date   TEXT,
    total_amount    REAL NOT NULL,
    amount_paid     REAL NOT NULL,        -- includes locally-queued payments
    updated_at      TEXT NOT NULL,
    is_stale        INTEGER DEFAULT 0     -- set when offline edits queued
);
```

---

## Offline Behavior (per confirmed policy)

| Operation | Offline? | Mechanics |
|-----------|----------|-----------|
| Browse orders | ✅ (cached) | `orders_cache`, marked "as of last sync" |
| Create order (via sale) | ✅ | Rides the offline sale; provisional order linkage resolved on sync |
| **Cash** payment on a known order | ✅ | `ORDER_PAYMENT` op queued; local `amount_paid` updated optimistically; flagged `is_stale` |
| Card payment on order | Per card rules | Terminal-with-own-connectivity allowed; PSP-via-server not |
| Mark delivered (handover) | ✅ flagged | `ORDER_HANDOVER` op queued with `authenticated_via: LOCAL_PIN`; balance gate evaluated against local balance and **re-validated server-side on sync** — a violation lands in the manager's flagged-operations review |
| Timeline / status changes | ❌ (read-only) | Status transitions come from Production/Fulfillment |

**Sync conflicts (see `06_sync_engine.md`):**

| Conflict | Resolution |
|----------|-----------|
| Payment against an order cancelled while offline | Reject op → flagged for manager (refund workflow) |
| Handover on an order not READY server-side | Apply + flag (physical handover already happened — facts win, review follows) |
| Duplicate payment (retry ambiguity) | `client_operation_id` dedup — never double-applied |

---

## Permissions

| Action | Permission |
|--------|-----------|
| Browse orders / detail | `ORDER_VIEW` (default CASHIER) |
| Take payment on order | `PAYMENT_CASH` / `PAYMENT_CARD` (existing) |
| Mark delivered | `ORDER_HANDOVER` (default CASHIER; branch-configurable) |
| Balance-gate override | — not available on POS (Management Web, manager, audited) |

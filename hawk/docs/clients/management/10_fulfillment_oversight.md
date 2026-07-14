# Management Web — Fulfillment Oversight (OMS)

> **Version:** 2.1 (Refined)
> **Date:** 2026-07-01
> **Backend:** Fulfillment Service (orders, manufacturing, deliveries) + Commerce (payments with `order_id`)
> **Intent fit:** **OMS command center** — run the order book: what's promised, what's late, what's unpaid, what ships today. The management counterpart of the POS Orders and Production modules.

---

## Goal

Give managers full visibility and control over the order lifecycle — **timeline (promised vs actual), money (paid vs balance), and production flow** — with the interventions the POS deliberately doesn't have (cancellation, reassignment, balance-gate override).

---

## Navigation

```
/fulfillment                      → Orders board (default)
/fulfillment/orders/:id           → Order detail
/fulfillment/manufacturing        → Production queue (all branches or per branch)
/fulfillment/deliveries           → Delivery planning (by date)
```

---

## 1. Orders Board (`/fulfillment`)

**Kanban by status** with a list-view toggle:

```
┌─ CREATED ──┐ ┌─ IN PROGRESS ┐ ┌─ READY ───┐ ┌─ DELIVERING ┐ ┌─ DELIVERED ─┐
│ #0121      │ │ #0117 🔴      │ │ #0119 ⚠   │ │ #0115       │ │ (today: 6)  │
│ Ana R.     │ │ OVERDUE Jun30 │ │ Bal $50   │ │             │ │             │
│ Jul 05     │ │ Paid ✓        │ │ Jul 02    │ │             │ │             │
└────────────┘ └───────────────┘ └───────────┘ └─────────────┘ └─────────────┘
```

Card contents: order #, customer, promised date (🔴 overdue), balance badge (⚠ if > 0), branch chip (multi-branch view for admins).

**Filters:** branch, overdue-only, unpaid-balance-only, promised-date range, customer search.
**KPIs strip (computed by query, no Analytics service needed):** open orders, overdue count, total outstanding balance, due this week.

## 2. Order Detail (`/fulfillment/orders/:id`)

### Section: Timeline
Full `order_status_history` rendered with **per-stage durations** (computed client-side from timestamps) and promised-vs-actual:

```
Created ──2d──▶ In production ──5d──▶ Ready ──1d──▶ Delivered
Jun 25          Jun 27               Jul 02        Jul 03
                                     Promised: Jul 02  (+1 day late)
```

### Section: Items & Specs
Order lines, product specs/notes, linked manufacturing jobs with statuses.

### Section: Payments
Payment ledger (deposit / installments / settlement / refunds), `total / paid / balance`, and the source sale + POS receipt references. Read-only — **money is captured only at the POS** (it must hit a money session); this screen observes.

### Section: Delivery
Schedule (date, notes), handover record (recipient, signature/photo proof), and the **balance-gate override**: a manager with `DELIVERY_OVERRIDE` can authorize handover with pending balance (reason required, audited) — the escape hatch the POS deliberately lacks.

### Actions (permission-gated, all audited)
| Action | Effect |
|--------|--------|
| Change promised date | Updates `promised_date` (reason required) — customer notified if consented |
| Manual status transition | For corrections (e.g., mark READY when workshop forgot) |
| Cancel order | Warning modal: shows paid amount → routes to refund workflow (approval) if payments exist |
| Reassign to branch | Cross-branch production reassignment (admin) |

## 3. Manufacturing Queue (`/fulfillment/manufacturing`)

- Table: job, order, branch, item summary, status, promised date, assigned notes — sorted by urgency
- Actions: status updates (same as POS Production, for corrections), **reprioritize** (drag order within QUEUED), mark FAILED (with reason → order flagged, manager decides rework vs cancel)
- **Defect/waste report:** waste entries recorded here or from POS show in a side panel with quantities and reasons (each is a `stock_movement WASTE` — links to [Inventory Movements](11_inventory_movements.md))

## 4. Deliveries (`/fulfillment/deliveries`)

- **Day planner:** deliveries grouped by scheduled date; each row: order, customer, address/notes, balance state, [Mark delivered] (same handover form as POS, for phone-confirmed handovers)
- Unscheduled-READY list → assign dates
- Late list: READY > N days (configurable) → nudge action (customer notification if consented)

---

## Real-Time Behavior

The board and queues subscribe to `fulfillment.order.status_changed` via the web real-time channel (SSE/WebSocket per `01_app_architecture.md`) — cards move across columns without refresh. Payment events update balances live.

---

## Permissions

| Action | Permission | Default roles |
|--------|-----------|---------------|
| View board / detail | `ORDER_VIEW` | Manager, Admin, Back-office |
| Promised date / status / reprioritize | `ORDER_MANAGE` | Manager, Admin |
| Cancel order | `ORDER_CANCEL` | Manager (own branch), Admin |
| Balance-gate override | `DELIVERY_OVERRIDE` | Manager, Admin (audited) |
| Cross-branch reassignment | `ORDER_MANAGE` + Admin | Admin |

# POS Android — Production Module

> **Version:** 2.1 (Refined)
> **Date:** 2026-07-01
> **Backend:** Fulfillment Service (Manufacturing) + Commerce (Inventory-light movements)
> **Intent fit:** **OMS / ERP-lite** — the workshop's view of the order book. Production progress recorded here drives the order timeline the cashier and the manager see, and feeds the stock-movement journal.

---

## Goal

Give workshop staff a simple, tablet-friendly queue: **what to produce, in what order, and one tap to record progress** — including defects/waste. This is deliberately a *facts recorder*, not a planning tool (scheduling, prioritization and reassignment live in the Management Web).

## Who Uses It

A new role/permission set: **PRODUCTION** (or CASHIER+production permissions in small shops). The section only appears in navigation for staff holding `PRODUCTION_VIEW`.

Navigation: `More → Production` (or promoted to the bottom bar for production-role users, replacing `Sell`).

---

## Screens & Components

### 1. Production Queue

```
┌──────────────────────────────────────────────────┐
│  Production — Branch Centro          (12 jobs)   │
│  Filters: (Queued) (In progress) (Due this week) │
│                                                  │
│  #JOB-0301 · Order #ORD-0119 · Ana Ruiz          │
│  1× Custom cabinet door                          │
│  Promised: Jul 02 🔶 due tomorrow                │
│  [ ▶ Start ]                                     │
│                                                  │
│  #JOB-0298 · Order #ORD-0117                     │
│  IN_PROGRESS since Jun 25                        │
│  [ ✔ Complete ]  [ ⚠ Report defect ]            │
└──────────────────────────────────────────────────┘
```

- Sorted by `promised_date` ascending (most urgent first); overdue in red
- Data: `GET /api/v1/manufacturing/queue?branch_id=` — cached for offline reading

### 2. Job Detail

- Order reference + line items with product specs/notes (from the order)
- Status history of the job (QUEUED → IN_PROGRESS → COMPLETED | FAILED)
- Actions (see below), notes field for workshop remarks

### 3. Actions

| Action | Effect |
|--------|--------|
| **Start** | Job → `IN_PROGRESS`; `PUT /api/v1/manufacturing/{id}/status`; publishes `fulfillment.manufacturing.started` |
| **Complete** | Job → `COMPLETED`; records produced quantity → **stock movement `PRODUCED`** (Commerce Inventory-light); order advances toward `READY` (`fulfillment.manufacturing.completed`) |
| **Report defect / waste** | Prompt: quantity + reason → **stock movement `WASTE`**; job stays `IN_PROGRESS` (rework) or is marked `FAILED` (manager decision in Management Web) |

Completing the **last** open job for an order flips the order to `READY` — the cashier sees it in Orders, the customer gets an "order ready" notification (if consented), the manager sees the timeline advance. One tap, three surfaces updated.

---

## Offline Behavior

| Operation | Offline? | Mechanics |
|-----------|----------|-----------|
| Browse queue | ✅ (cached) | "As of last sync" banner |
| Start / Complete / Defect | ✅ queued | `PRODUCTION_STATUS_UPDATE` ops in `pending_operations`, `authenticated_via: LOCAL_PIN`, applied in order on sync |

**Sync conflict:** status update for a job whose order was cancelled while offline → op rejected + flagged; workshop sees a "review" badge on the job. Physical facts (produced/waste quantities) are still recorded as stock movements — the journal is append-only and facts win.

---

## Local Storage

```sql
CREATE TABLE production_jobs_cache (
    job_id          TEXT PRIMARY KEY,
    order_id        TEXT NOT NULL,
    order_number    TEXT,
    customer_name   TEXT,
    item_summary    TEXT,
    status          TEXT NOT NULL,
    promised_date   TEXT,
    updated_at      TEXT NOT NULL
);
```

---

## Permissions

| Action | Permission |
|--------|-----------|
| View queue | `PRODUCTION_VIEW` |
| Start / complete jobs | `PRODUCTION_UPDATE` |
| Record defect/waste | `PRODUCTION_UPDATE` (waste above a configurable quantity threshold requires manager approval — same approval workflow as cash-out) |

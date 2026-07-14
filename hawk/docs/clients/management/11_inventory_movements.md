# Management Web — Inventory Movements (Light)

> **Version:** 2.1 (Refined)
> **Date:** 2026-07-01
> **Backend:** Commerce (Inventory-light module — append-only `stock_movement` journal)
> **Intent fit:** **ERP-lite seed** — the window into the movement journal. Deliberately minimal: at launch there are **no stock levels, no thresholds, no reservations** anywhere in the UI. The journal accumulates facts so the post-release inventory tier (levels, reorder advice) has history from day one.

---

## Goal

See every stock movement (what was produced, delivered, adjusted, wasted — by whom, against which order/sale) and register the manual ones (adjustments, waste found outside production).

> **Scope guard for implementers:** do NOT build stock-level displays, "current stock" columns, or low-stock warnings in this version. Levels are a post-release feature (Phase 9). If a stakeholder asks for them, the answer is "the journal already records everything needed — levels come next release."

---

## Navigation

```
/inventory                → Movement journal (list)
/inventory/new            → Register manual movement (ADJUST / WASTE)
```

---

## 1. Movement Journal (`/inventory`)

| Column | Notes |
|--------|-------|
| Date/time | `recorded_at` |
| Type | `PRODUCED` 🟢 / `DELIVERED` 🔵 / `ADJUSTED` 🟡 / `WASTE` 🔴 |
| Product | SKU + name |
| Quantity | signed (+ in, − out) |
| Reference | order # / sale # (links to Fulfillment / transaction detail) |
| Source | POS Production / POS Delivery / Manual / System |
| By | staff name |
| Reason | for ADJUSTED / WASTE |

**Filters:** branch, product, type, date range, staff, order.
**Summary strip (per filter):** produced total, delivered total, waste total (quantity + estimated value at current price — a cheap early signal of shrinkage).
**Export:** CSV.

Rows are **immutable** (append-only journal). A wrong entry is corrected by a compensating `ADJUSTED` entry referencing the original — same philosophy as the ledger.

## 2. Register Manual Movement (`/inventory/new`)

Form: branch*, product* (search), type* (`ADJUSTED` | `WASTE`), quantity* (signed for ADJUSTED), reason* (picker + free text), optional order/sale reference.

- Waste above a configurable quantity/value threshold requires approval (same approval workflow as cash-out)
- Publishes `commerce.stock.movement_recorded`

---

## Where Movements Come From

| Source | Movement | Automatic? |
|--------|----------|-----------|
| POS Production — job completed | `PRODUCED` | Yes |
| POS Production — defect reported | `WASTE` | Yes |
| POS Orders — delivery handover | `DELIVERED` | Yes |
| Management — manual entry | `ADJUSTED` / `WASTE` | No |
| Sale of stocked (non-manufactured) items | `DELIVERED` | Yes (from `commerce.sale.completed`, when the product is flagged stock-tracked) |

## Permissions

| Action | Permission | Default roles |
|--------|-----------|---------------|
| View journal | `INVENTORY_VIEW` | Manager, Admin |
| Manual ADJUST/WASTE | `INVENTORY_ADJUST` | Manager, Admin |
| Approve large waste | `WASTE_APPROVAL` | Manager, Admin |

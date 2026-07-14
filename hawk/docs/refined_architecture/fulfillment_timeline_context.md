# Fulfillment Timeline Context

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20
> **Owner:** Fulfillment Service

---

## Overview

The fulfillment timeline represents the lifecycle of an order from sale completion through manufacturing (if applicable) to delivery. This timeline is an **event-driven projection** — no single service owns the complete timeline view. Instead, each service publishes events, and the timeline is materialized by consumers (Analytics, Commerce for POS display).

---

## Lifecycle

```
Sale Completed
  │
  ▼
Order Created (Fulfillment)
  │
  ├─ [If manufacturing required]
  │   ▼
  │   Manufacturing Started
  │   │
  │   ▼
  │   Manufacturing Completed
  │
  ▼
Ready for Delivery / Pickup
  │
  ▼
Delivery Scheduled (if delivery)
  │
  ▼
Delivery Completed / Picked Up
  │
  ▼
Deposit → Revenue (Finance)
```

---

## Key Concepts

### Sale vs. Order vs. Delivery

| Concept | Owner | Represents |
|---------|-------|-----------|
| **Sale** | Commerce | The commercial transaction — "customer paid for X" |
| **Order** | Fulfillment | The fulfillment commitment — "we need to produce/deliver X" |
| **Delivery** | Fulfillment | The physical handover — "customer received X" |

A sale may or may not create an order. Regular over-the-counter sales where the customer takes the product immediately do **not** create orders. Only sales that require manufacturing, later delivery, or custom production create orders.

### Deposit-as-Liability

For custom orders with deposits:
- Deposit is recorded as a **liability** (customer has paid, but we haven't delivered)
- Only when `fulfillment.delivery.completed` event is received does Finance recognize the deposit as **revenue**
- This is GAAP/IFRS compliant: revenue recognition at delivery, not at payment

---

## Events Driving the Timeline

| Event | Producer | Meaning |
|-------|----------|---------|
| `commerce.sale.completed` | Commerce | Payment received, sale finalized |
| `fulfillment.order.created` | Fulfillment | Order created from sale |
| `fulfillment.order.status_changed` | Fulfillment | Order progressed (manufacturing started, ready, etc.) |
| `fulfillment.manufacturing.started` | Fulfillment | Production begun |
| `fulfillment.manufacturing.completed` | Fulfillment | Production finished |
| `fulfillment.delivery.completed` | Fulfillment | Customer received the product |

---

## Timeline Projection (Read Model)

The Analytics service builds a materialized timeline view:

```sql
CREATE TABLE order_timeline (
    order_id            UUID PRIMARY KEY,
    sale_id             UUID NOT NULL,
    branch_id           UUID NOT NULL,
    customer_id         UUID,
    status              VARCHAR(50) NOT NULL,
    sale_completed_at   TIMESTAMPTZ,
    order_created_at    TIMESTAMPTZ,
    manufacturing_started_at TIMESTAMPTZ,
    manufacturing_completed_at TIMESTAMPTZ,
    ready_at            TIMESTAMPTZ,
    delivery_scheduled_at TIMESTAMPTZ,
    delivery_completed_at TIMESTAMPTZ,
    revenue_recognized_at TIMESTAMPTZ,
    total_amount        DECIMAL(15,2),
    deposit_amount      DECIMAL(15,2),
    last_updated        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

This projection is consumed by the Management Web App for order tracking dashboards.

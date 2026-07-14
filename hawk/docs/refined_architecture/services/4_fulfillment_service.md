# Service: Fulfillment

> **Artifact:** `hawk-fulfillment`
> **Database:** `hawk_fulfillment_db`
> **Version:** 2.1 (Refined — order timeline, payments-on-orders, delivery balance gate)

---

## Bounded Contexts

### 1. Orders Module

**Responsibility:** Order lifecycle from sale completion to fulfillment.

**Domain Model:**
- `Order` — aggregate root. States: `CREATED → IN_PROGRESS → READY → DELIVERED | CANCELLED`. **v2.1:** carries `promised_date` (customer commitment set at sale) and a **payment balance projection** (`total_amount`, `amount_paid`, `balance`)
- `OrderLine` — line item (product, quantity, from sale)
- `OrderStatusHistory` — **v2.1:** append-only timeline (status, entered_at, performed_by — never overwritten). Lead-time and promised-vs-actual metrics are *derived later* from this history, not stored
- `OrderNote` — internal notes and updates

**Trigger:** Consumes `commerce.sale.completed`. Creates an order only if the sale requires fulfillment (custom items, delivery, manufacturing).
**v2.1:** also consumes `commerce.payment.succeeded` / `commerce.refund.executed` carrying `order_id` → updates the per-order payment balance (deposit → installments → settle). Finance remains the money truth (deposit-as-liability, revenue on delivery).

### 2. Manufacturing Module

**Responsibility:** Production tracking for custom/manufactured items.

**Domain Model:**
- `ManufacturingJob` — production job linked to an order
- `ProductionStep` — individual steps in manufacturing

**States:** `QUEUED → IN_PROGRESS → COMPLETED | FAILED`

### 3. Delivery Module

**Responsibility:** Delivery scheduling, handover tracking, proof of delivery.

**Domain Model:**
- `Delivery` — delivery record linked to an order
- `DeliverySchedule` — planned delivery date/time
- `HandoverRecord` — proof of delivery (signature, photo, timestamp)

**States:** `SCHEDULED → IN_TRANSIT → DELIVERED | FAILED`

**Key event:** `fulfillment.delivery.completed` triggers Finance to recognize deposit as revenue.

---

## Order States

```
CREATED ──[manufacturing needed]──→ IN_PROGRESS
       ──[no manufacturing]──→ READY
       
IN_PROGRESS ──[manufacturing done]──→ READY

READY ──[pickup]──→ DELIVERED
     ──[delivery scheduled]──→ DELIVERING ──→ DELIVERED
     
Any state ──[cancel]──→ CANCELLED (with compensation if payment exists)
```

---

## Database Schema

```sql
CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sale_id         UUID NOT NULL,
    branch_id       UUID NOT NULL,
    customer_id     UUID,                    -- references Customer service aggregate (v2.1)
    status          VARCHAR(30) NOT NULL DEFAULT 'CREATED',
    total_amount    DECIMAL(15,2) NOT NULL,
    amount_paid     DECIMAL(15,2) NOT NULL DEFAULT 0,   -- v2.1: projection from payment events
    promised_date   DATE,                                -- v2.1: customer commitment set at sale
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

-- v2.1: append-only timeline (never updated)
CREATE TABLE order_status_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID NOT NULL REFERENCES orders(id),
    status          VARCHAR(30) NOT NULL,
    entered_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    performed_by    UUID NOT NULL
);

-- v2.1: payments registered against the order (projection from commerce.payment.* events)
CREATE TABLE order_payments (
    id              UUID PRIMARY KEY,        -- payment_id from Commerce
    order_id        UUID NOT NULL REFERENCES orders(id),
    sale_id         UUID NOT NULL,
    amount          DECIMAL(15,2) NOT NULL,  -- negative for refunds
    kind            VARCHAR(20) NOT NULL,    -- DEPOSIT | INSTALLMENT | SETTLEMENT | REFUND
    recorded_at     TIMESTAMPTZ NOT NULL
);

CREATE TABLE order_lines (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id    UUID NOT NULL REFERENCES orders(id),
    product_id  UUID NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    quantity    INT NOT NULL,
    unit_price  DECIMAL(15,2) NOT NULL,
    line_total  DECIMAL(15,2) NOT NULL
);

CREATE TABLE manufacturing_jobs (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id    UUID NOT NULL REFERENCES orders(id),
    status      VARCHAR(30) NOT NULL DEFAULT 'QUEUED',
    started_at  TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    notes       TEXT
);

CREATE TABLE deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID NOT NULL REFERENCES orders(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'SCHEDULED',
    scheduled_date  DATE,
    delivered_at    TIMESTAMPTZ,
    recipient_name  VARCHAR(200),
    delivery_notes  TEXT
);
```

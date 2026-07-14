# Service: Commerce

> **Artifact:** `hawk-commerce`
> **Database:** `hawk_commerce_db`
> **Version:** 2.1 (Refined — customer attach, order-linked payments, inventory-light, projection-authoritative BFD)

---

## Bounded Contexts

### 1. Sales Module

**Responsibility:** Sale aggregate lifecycle, line items, pricing calculations.

**Domain Model:**
- `Sale` — aggregate root. States: `DRAFT → FINALIZING → COMPLETED | VOIDED`
- `SaleLine` — line item (product reference, quantity, unit price, line total)
- `SalePolicy` — domain rules (max items, max amount, BFD required)

**Hexagonal Structure:**
```
sales/
├── domain/
│   ├── model/
│   │   ├── Sale.java              (aggregate root)
│   │   ├── SaleLine.java          (entity)
│   │   ├── SaleStatus.java        (enum)
│   │   └── SalePolicy.java        (domain rules)
│   └── event/
│       ├── SaleCreated.java
│       ├── SaleCompleted.java
│       └── SaleVoided.java
├── application/
│   ├── port/inbound/
│   │   ├── CreateSaleUseCase.java
│   │   ├── UpdateSaleUseCase.java
│   │   └── VoidSaleUseCase.java
│   ├── port/outbound/
│   │   ├── SaleRepository.java
│   │   └── SaleEventPort.java
│   └── service/
│       ├── SaleCommandService.java
│       └── SaleQueryService.java
└── adapter/
    ├── inbound/rest/SaleController.java
    └── outbound/
        ├── persistence/SaleJpaAdapter.java
        └── messaging/SaleEventKafkaAdapter.java
```

**Key Business Rules:**
- A sale can only be created when BFD is OPEN (validated via BFD projection; checkout additionally requires an **OPEN money session** — the structural gate, see `01_branch_business_day.md`)
- Sale total must be positive
- Sale must have at least one line item to finalize
- Voiding requires manager approval (approval workflow)
- Sale is bound to a device (`device_id`) — prevents cross-device conflicts
- **v2.1:** sale carries optional `customer_id` + `customer_attached_via` (phone lookup / QR / manual / none) — captured at the register from day one so future growth analysis has the linkage; anonymous walk-ins stay the norm

### 2. Payments Module

**Responsibility:** Payment processing, PSP integration, refunds.

**Domain Model:**
- `Payment` — payment record (cash or tokenized card)
- `PaymentLeg` — individual payment component (for split payments)
- `Refund` — refund against an existing payment

**Key Details:**
- Cash payments are instant (no external call)
- Card payments use PSP tokenization (Stripe/Adyen)
- Hawk NEVER stores raw card numbers — only `psp_token`, `psp_transaction_id`
- Refunds require manager approval
- Card refunds go through PSP API; cash refunds are local
- **v2.1:** payments carry optional `order_id` — order deposits, installments, and balance settlements are all POS money captures (they hit the money session/BFD) whose events feed Fulfillment's per-order payment balance

See [Payment Integration](../business_flows/07_payment_integration.md) for full PSP flows.

### 3. Product Catalog Module

**Responsibility:** Product definitions, categories, pricing, tax configuration.

**Domain Model:**
- `Product` — product entity (SKU, name, category, price, tax rate)
- `Category` — product grouping
- `PricingRule` — price overrides, promotions (future)

**Key Operations:**
- CRUD for products and categories
- Catalog snapshot endpoint for POS bootstrap (ETag-supported for conditional GET)
- Product updates publish `commerce.catalog.product_updated` → triggers POS cache invalidation

### 4. Checkout Module

**Responsibility:** Checkout saga orchestration.

**This is the core POS flow.** See [Checkout Saga](../business_flows/02_checkout_saga.md) for the complete specification.

**Hexagonal Structure:**
```
checkout/
├── domain/
│   ├── model/
│   │   ├── CheckoutState.java         (sealed interface — all states)
│   │   ├── CheckoutResult.java        (value object — outcome)
│   │   └── CheckoutPolicy.java        (domain rules)
│   └── event/
│       └── CheckoutCompleted.java
├── application/
│   ├── port/inbound/
│   │   └── CheckoutUseCase.java       (inbound port)
│   ├── port/outbound/
│   │   ├── PaymentPort.java           ("process payment")
│   │   ├── SalePort.java              ("read/write sale")
│   │   ├── BfdValidationPort.java     ("validate BFD open")
│   │   └── CheckoutEventPort.java     ("publish events")
│   └── service/
│       └── CheckoutOrchestrator.java  (implements CheckoutUseCase)
└── adapter/
    ├── inbound/rest/CheckoutController.java
    └── outbound/
        ├── payment/PaymentModuleAdapter.java
        ├── persistence/CheckoutJpaAdapter.java
        ├── finance/BfdValidationHttpAdapter.java
        └── messaging/KafkaCheckoutEventAdapter.java
```

### 5. Inventory Module (Light — v2.1)

**Responsibility:** Append-only stock movement journal. **Not** a full inventory system.

**Domain Model:**
- `StockMovement` — append-only fact: `PRODUCED | DELIVERED | ADJUSTED | WASTE`, quantity, `product_id`, optional `order_id`/`sale_id`, performed_by, recorded_at

**Deliberate non-goals at launch:** no enforced stock levels, no reservations, no decrement gating at checkout. Levels are a **derivable view** (sum of movements); thresholds/reorder signals are post-release Insights work on top of this journal.

**Events:** publishes `commerce.stock.movement_recorded` (partition: `product_id`).

### 6. POS BFF Module

**Responsibility:** POS-specific endpoints that require composition or POS-specific logic.

**Handles only 3 concerns:**
1. **Sync Protocol** — `/sync/push`, `/sync/pull`, `/sync/status`
2. **WebSocket** — `/ws/pos` for real-time push to POS devices
3. **Checkout entry point** — routes to CheckoutOrchestrator

Everything else routes directly through the Gateway to the appropriate module. The BFF is **stateless** and **horizontally scalable**.

See [Offline Sync Protocol](../business_flows/03_offline_sync_protocol.md) for sync endpoint details.

---

## Local Projections (Event-Fed)

Commerce maintains local projections for data it needs from other services:

| Projection | Source Events | Purpose | Staleness Tolerance |
|------------|--------------|---------|---------------------|
| BFD State | `finance.bfd.opened/closing/closed` | Gate checkout/sale operations (**authoritative** — sync call to Finance only as stale/cold fallback) | 5 minutes (then fallback refresh; fail-closed if Finance also unreachable) |
| Money Sessions | `finance.money.session_opened/closed/force_closed` | **Structural checkout gate:** sale requires an OPEN session | 5 minutes (same rule as BFD) |
| Staff Permissions | `identity.staff.updated/deactivated` | Validate staff can perform operations | Session lifetime |
| Branch Config | `identity.branch.configured` | Currency, timezone, offline policy | 5 minutes |
| Customer Directory | `customer.created/updated/merged/anonymized` | POS phone lookup + offline attach | Best-effort (lookup fallback: sync call to Customer) |
| Order Status | `fulfillment.order.status_changed` | Display order status in POS | Minutes (display only) |

---

## Database Schema Highlights

```sql
-- Sales
CREATE TABLE sales (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID NOT NULL,
    bfd_id          UUID NOT NULL,
    device_id       UUID NOT NULL,
    staff_id        UUID NOT NULL,
    money_session_id UUID,
    customer_id     UUID,                    -- v2.1: nullable, anonymous walk-ins are the norm
    customer_attached_via VARCHAR(20),       -- PHONE_LOOKUP | QR | MANUAL | NONE
    status          VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
    subtotal        DECIMAL(15,2) NOT NULL DEFAULT 0,
    tax_total       DECIMAL(15,2) NOT NULL DEFAULT 0,
    total           DECIMAL(15,2) NOT NULL DEFAULT 0,
    receipt_number  VARCHAR(50),
    voided_by       UUID,
    void_reason     TEXT,
    void_approval_id UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    voided_at       TIMESTAMPTZ,
    
    -- For offline sync
    client_operation_id TEXT UNIQUE,
    idempotency_key     TEXT UNIQUE
);

CREATE INDEX idx_sales_branch_bfd ON sales(branch_id, bfd_id);
CREATE INDEX idx_sales_device_pending ON sales(device_id, status) WHERE status = 'DRAFT';

-- Sale Lines
CREATE TABLE sale_lines (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sale_id     UUID NOT NULL REFERENCES sales(id),
    product_id  UUID NOT NULL,
    product_name VARCHAR(200) NOT NULL,  -- denormalized for snapshot
    quantity    INT NOT NULL,
    unit_price  DECIMAL(15,2) NOT NULL,
    tax_rate    DECIMAL(5,4) NOT NULL DEFAULT 0,
    line_total  DECIMAL(15,2) NOT NULL,
    sort_order  INT NOT NULL DEFAULT 0
);

CREATE INDEX idx_sale_lines_sale ON sale_lines(sale_id);

-- Products
CREATE TABLE products (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id   UUID NOT NULL,
    sku         VARCHAR(50) NOT NULL,
    name        VARCHAR(200) NOT NULL,
    category    VARCHAR(100),
    price       DECIMAL(15,2) NOT NULL,
    tax_rate    DECIMAL(5,4) NOT NULL DEFAULT 0,
    is_active   BOOLEAN NOT NULL DEFAULT true,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_product_sku_branch UNIQUE(branch_id, sku)
);

-- Checkout Saga State (for crash recovery)
CREATE TABLE checkout_saga (
    checkout_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sale_id         UUID NOT NULL REFERENCES sales(id),
    branch_id       UUID NOT NULL,
    state_type      VARCHAR(50) NOT NULL,
    state_data      JSONB NOT NULL,
    started_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    staff_id        UUID NOT NULL
);

CREATE INDEX idx_checkout_pending ON checkout_saga(state_type) 
    WHERE completed_at IS NULL;
```

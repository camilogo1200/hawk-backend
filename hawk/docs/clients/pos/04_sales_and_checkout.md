# POS Android — Sales & Checkout Flows

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Sale Lifecycle on Device

```
[New Sale] → DRAFT → [Add Items] → DRAFT → [Checkout] → FINALIZING → COMPLETED
                                                       → FAILED (revert to DRAFT)
```

### Creating a Sale

```
User taps "New Sale" →
  1. Generate client_operation_id: BRF007-{UUID_v7}
  2. Create local sale record in Room:
     {
       localSaleId: auto-increment,
       clientOperationId: "BRF007-019e43d5-...",
       status: DRAFT,
       branchId: currentBranch,
       deviceId: currentDevice,
       staffId: currentStaff,
       bfdId: currentBfd (real or provisional),
       moneySessionId: currentSession,
       customerId: null,                    // v2.1: attached via [+ Customer] chip
       customerAttachedVia: "NONE",         // PHONE_LOOKUP | QR | MANUAL | NONE
       lines: [],
       createdAt: now()
     }
  3. Navigate to sale screen
```

### Attaching a Customer (v2.1 — optional, any time while DRAFT)

The sale header shows a persistent `[+ Customer]` chip → opens the Customer Search sheet (phone lookup against the local directory, quick-enroll fallback). Attach/detach is a purely local operation until checkout; the completed sale carries `customer_id` + `customer_attached_via` into `commerce.sale.completed`. Always skippable — anonymous sales are the norm. Full specification: [10_customers.md](10_customers.md).

### Adding Line Items

```
User taps product in grid →
  1. Look up product in local cached_products table
  2. Add SaleLine:
     {
       productId: product.id,
       productName: product.name,   // denormalized for offline
       quantity: 1,
       unitPrice: product.price,    // price at time of scan
       taxRate: product.taxRate,
       lineTotal: product.price * 1
     }
  3. Recalculate sale totals:
     subtotal = sum(line.lineTotal)
     taxTotal = sum(line.lineTotal * line.taxRate)
     total = subtotal + taxTotal
  4. Update local Room record
  5. UI updates reactively via Flow
```

### Quantity Adjustment

```
User taps line item → quantity picker →
  - Increment/decrement quantity
  - Manual entry
  - Remove item (quantity = 0)
  - Recalculate totals after each change
```

---

## Checkout Flow (Online)

```
User taps "Pay" →
  │
  ├─ Select payment method: [Cash] [Card] [Mixed]
  │
  ├─ [Cash selected]:
  │   User enters cash received amount
  │   POS calculates change due
  │   POS sends checkout request to server
  │
  ├─ [Card selected]:
  │   POS activates PSP SDK → card terminal interaction
  │   Card tap/insert → PSP server authorizes
  │   PSP SDK returns: { psp_token, auth_code, last_four }
  │   POS sends checkout request with token to server
  │
  └─ [Mixed selected]:
      User enters cash portion
      POS activates PSP SDK for card portion
      PSP SDK returns token
      POS sends checkout request with both legs

Server Request:
POST /api/v1/sales/{saleId}/checkout
X-Idempotency-Key: BRF007-019e43d5-...
{
  "payment_method": "CASH",  // or "CARD", "MIXED"
  "cash_received": 200.00,   // for cash
  "psp_token": "tok_xxx",    // for card
  "branch_id": "branch-007"
}

Server responds:
  ├─ 200 COMPLETED → show receipt, sale done
  ├─ 422 FAILED → show error, sale reverts to DRAFT
  └─ 409 IN_PROGRESS → previous request still processing, wait
```

### UI During Checkout

```
┌─────────────────────────────────────────┐
│          Processing Payment...          │
│                                         │
│              ⟳ (spinner)               │
│                                         │
│    Total: $150.00                       │
│    Method: Cash                         │
│    Received: $200.00                    │
│                                         │
│    Please wait...                       │
│                                         │
│    [Cancel] (only before server call)   │
└─────────────────────────────────────────┘

After success:
┌─────────────────────────────────────────┐
│           ✓ Sale Complete               │
│                                         │
│    Receipt: RCP-2026-05-20-0042        │
│    Total: $150.00                       │
│    Cash received: $200.00               │
│    Change due: $50.00                   │
│                                         │
│    [Print Receipt]  [New Sale]          │
└─────────────────────────────────────────┘
```

---

## Order Checkout (v2.1 — Sales Requiring Fulfillment)

When any line item requires manufacturing or later delivery (flagged on the product), tapping "Pay" forks into the **Order Checkout** variant *before* the payment sheet:

```
User taps "Pay" (fulfillment items in cart) →
  │
  ├─ Step 1: Order details
  │   - Promised date*  (date picker; default = today + product lead time)
  │   - Delivery or pickup (radio; delivery asks for notes)
  │   - Customer REQUIRED for orders → if none attached, the
  │     Customer Search sheet opens automatically (an order without
  │     a customer cannot be tracked or notified)
  │
  ├─ Step 2: Deposit
  │   - Amount: [ Full $200 ] [ 50% $100 ] [ Custom ≥ policy minimum ]
  │   - Branch policy `order_minimum_deposit_pct` enforced client-side,
  │     re-validated server-side
  │
  └─ Step 3: Normal payment sheet for the DEPOSIT amount
      (cash / card / mixed — identical to standard checkout)

Server: standard checkout; sale completes → `commerce.sale.completed`
        (with customer_id + fulfillment flag) → Fulfillment creates the
        order with promised_date; deposit payment carries order linkage.
POS:    success screen shows the ORDER NUMBER prominently + promised date
        → "Give this number to the customer" + [Print order slip]
```

Offline: fully supported — the offline sale op carries the order fields; the order is created on sync with a provisional linkage (confirmed policy). Balance payments and handover later happen in the [Orders module](11_orders.md).

---

## Checkout Flow (Offline)

When offline, the checkout is handled entirely locally:

```
User taps "Pay" (offline) →
  │
  ├─ [Cash]: instant, no server needed
  │   1. Record payment locally
  │   2. Mark sale as COMPLETED (locally)
  │   3. Generate local receipt number
  │   4. Add to pending_operations queue
  │   5. Show receipt with "⚠️ Pending sync" indicator
  │
  ├─ [Card with terminal connectivity]:
  │   1. Activate PSP SDK → terminal processes card
  │   2. Terminal returns: { terminal_receipt_id, auth_code }
  │   3. Record sale + terminal receipt locally
  │   4. Mark as COMPLETED with payment_method: CARD_TERMINAL_OFFLINE
  │   5. Add to pending_operations
  │
  └─ [Card without terminal]: NOT ALLOWED
      Show: "Card payments require terminal connectivity"
```

### Offline Sale Record in pending_operations

```json
{
  "client_operation_id": "BRF007-019e43d5-...",
  "idempotency_key": "BRF007-019e43d5-...",
  "type": "CASH_SALE",
  "performed_by": "staff-456",
  "authenticated_via": "LOCAL_PIN",
  "bfd_id": "BRF007-prov-...",
  "money_session_id": "BRF007-sess-...",
  "device_id": "device-42",
  "local_timestamp": "2026-05-20T09:15:00",
  "data": {
    "items": [
      { "product_id": "prod-100", "name": "Widget A", "qty": 2, "unit_price": 25.00, "line_total": 50.00 },
      { "product_id": "prod-200", "name": "Widget B", "qty": 1, "unit_price": 100.00, "line_total": 100.00 }
    ],
    "subtotal": 150.00,
    "tax": 0.00,
    "total": 150.00,
    "payment_method": "CASH",
    "cash_received": 200.00,
    "change_given": 50.00,
    "local_receipt_number": "OFF-BRF007-0042"
  },
  "sync_status": "PENDING_SYNC"
}
```

---

## Void Sale Flow

```
Manager taps "Void" on a completed sale →
  │
  ├─ [Online]:
  │   1. POS shows: "Manager approval required"
  │   2. POST /api/v1/approvals/request { type: VOID_APPROVAL, sale_id: ... }
  │   3. Manager on THEIR device receives push notification
  │   4. Manager approves → server processes void → sends WebSocket notification → POS fetches result
  │   5. Cashier's POS shows: "Sale voided ✓"
  │
  └─ [Offline]:
      1. POS shows: "Manager approval required (offline)"
      2. Manager walks to device, enters PIN
      3. POS verifies manager PIN + role = BRANCH_MANAGER
      4. Record void locally:
         {
           type: "VOID_SALE",
           performed_by: cashier_id,
           approved_by: manager_id,
           approval_method: "OFFLINE_PIN",
           data: { sale_id: local_sale_id, reason: "Customer request" }
         }
      5. Add to pending_operations
      6. Show: "Sale voided ✓ (pending sync)"
```

---

## Refund Flow

```
Cashier selects original sale → taps "Refund" →
  │
  ├─ [Cash refund, online]:
  │   1. Requires manager approval (online or offline)
  │   2. POST /api/v1/payments/{paymentId}/refund
  │   3. Server processes → money position adjusted
  │   4. POS shows: "Refund completed ✓"
  │
  ├─ [Cash refund, offline]:
  │   1. Manager PIN approval on device
  │   2. Record refund locally in pending_operations
  │   3. POS shows: "Refund recorded ✓ (pending sync)"
  │
  ├─ [Card refund, online]:
  │   1. Manager approval required
  │   2. Server calls PSP refund API
  │   3. PSP processes refund
  │   4. POS shows: "Card refund processed ✓"
  │
  └─ [Card refund, offline]: NOT ALLOWED
      Show: "Card refunds require internet connectivity"
```

---

## Split Payment (Mixed Cash + Card)

```
User taps "Pay" → selects "Split Payment" →

┌─────────────────────────────────────────┐
│         Split Payment                    │
│                                          │
│  Total: $150.00                         │
│                                          │
│  Cash:  [$100.00] ←── user enters       │
│  Card:  $50.00    ←── auto-calculated   │
│                                          │
│  [Proceed]                              │
└─────────────────────────────────────────┘

Step 1: Collect cash ($100)
Step 2: Process card ($50) via PSP SDK
Step 3: If card succeeds → send both legs to server
Step 4: If card fails → return cash to customer, show error

Server request:
{
  "payment_method": "MIXED",
  "payment_legs": [
    { "method": "CASH", "amount": 100.00, "cash_received": 100.00 },
    { "method": "CARD", "amount": 50.00, "psp_token": "tok_yyy" }
  ]
}
```

---

## Receipt Handling

### Online Receipt

Server returns `receipt_number` in the checkout response. POS can:
- Display receipt on screen
- Print to Bluetooth/USB receipt printer
- **Send digital receipt (v2.1):** when a customer with TRANSACTIONAL consent is attached, the success screen shows a "Send digital receipt" toggle (default ON). The POS only flags intent in the checkout request — dispatch (email/WhatsApp) is performed by the Notifications service consuming `commerce.sale.completed`. No customer without consent is ever messaged.

### Offline Receipt

POS generates a local receipt number: `OFF-{BRANCH_CODE}-{sequence}`

On sync, the server assigns the official receipt number. The POS updates the local record.

```
Offline receipt: OFF-BRF007-0042
After sync:      RCP-2026-05-20-0042 (server-assigned)
```

---

## Sale Data Binding to Identifiers

Every sale is bound to specific context identifiers for traceability:

| Field | Source | Purpose |
|-------|--------|---------|
| `client_operation_id` | Device-generated (`BRF007-{UUID}`) | Idempotency, sync dedup |
| `device_id` | Device identity | Prevents cross-device conflicts |
| `staff_id` | Authenticated user | Who created the sale |
| `bfd_id` | Current BFD (real or provisional) | Financial day boundary |
| `money_session_id` | Current cashier session | Cash accountability |
| `branch_id` | From JWT / cached config | Multi-tenant isolation |

# Business Flow: Payment Integration (PSP Tokenization)

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20
> **Owner:** Commerce Service (Payments module)
> **PCI DSS:** Out of scope — Hawk never handles raw card data

---

## Overview

Hawk delegates all card payment processing to a PCI-compliant Payment Service Provider (PSP) such as Stripe, Adyen, or a local equivalent. The Payments module handles payment intents, tokens, and transaction references — never raw card numbers (PAN).

---

## Payment Methods Supported

| Method | Online | Offline | PSP Required |
|--------|--------|---------|-------------|
| **Cash** | Yes | Yes | No |
| **Card (chip/contactless)** | Yes | Yes (if terminal has own network) | Yes |
| **Card (manual entry)** | Yes | No | Yes |
| **Mixed (cash + card)** | Yes | Partially (cash leg offline, card leg needs terminal) | Yes for card leg |

---

## Flow 1: Cash Payment

```
POS → POST /api/v1/sales/{saleId}/checkout
  { payment_method: "CASH", cash_received: 200.00 }

Commerce (Checkout Orchestrator):
  1. Validate sale
  2. Record cash payment internally (no PSP call)
  3. Confirm sale
  4. Return: { status: COMPLETED, change_due: 50.00 }

No external call. Instant.
```

---

## Flow 2: Card Payment (Online)

```
Step 1: POS App → PSP Mobile SDK
  Card tap/insert on terminal
  PSP SDK communicates directly with PSP server
  PSP server authorizes the card
  PSP SDK returns to POS App: 
    { psp_token: "tok_xxx", auth_code: "A12B", last_four: "4242" }

Step 2: POS App → POST /api/v1/sales/{saleId}/checkout
  {
    "payment_method": "CARD",
    "psp_provider": "stripe",
    "psp_token": "tok_xxx",
    "psp_auth_code": "A12B",
    "card_last_four": "4242",
    "amount": 150.00
  }

Step 3: Commerce (Checkout Orchestrator):
  1. Validate sale
  2. PaymentPort → PSP API: confirm/capture using token
     POST https://api.stripe.com/v1/payment_intents/{id}/capture
  3. PSP confirms capture
  4. Record payment: 
     { psp_provider, psp_transaction_id, psp_token, amount, auth_code }
  5. Confirm sale
  6. Return: { status: COMPLETED, payment_id: "pay-8801" }
```

**What Hawk stores (never card numbers):**

```sql
CREATE TABLE payments (
    payment_id          UUID PRIMARY KEY,
    sale_id             UUID NOT NULL,
    payment_method      VARCHAR(20) NOT NULL,
    amount              DECIMAL(15,2) NOT NULL,
    currency            VARCHAR(3) NOT NULL,
    status              VARCHAR(20) NOT NULL,
    
    -- PSP fields (only for card payments)
    psp_provider        VARCHAR(50),        -- 'stripe', 'adyen', etc.
    psp_transaction_id  VARCHAR(200),       -- PSP's transaction reference
    psp_token           VARCHAR(200),       -- tokenized card reference
    psp_auth_code       VARCHAR(50),        -- authorization code
    card_last_four      VARCHAR(4),         -- for display/receipt only
    
    -- Cash fields
    cash_received       DECIMAL(15,2),
    change_given        DECIMAL(15,2),
    
    -- Metadata
    idempotency_key     TEXT NOT NULL UNIQUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at        TIMESTAMPTZ,
    staff_id            UUID NOT NULL,
    device_id           UUID,
    branch_id           UUID NOT NULL,
    bfd_id              UUID NOT NULL,
    money_session_id    UUID
);
```

---

## Flow 3: Card Payment (Offline — Terminal with Own Connectivity)

```
Step 1: POS App (offline) → Card Terminal (has own network)
  Terminal communicates with PSP over its own connection
  Terminal returns receipt:
    { terminal_receipt_id: "TXN-789", auth_code: "A12B", amount: 150.00 }

Step 2: POS App records locally:
  {
    "client_operation_id": "BRF007-...",
    "type": "CARD_SALE_TERMINAL_OFFLINE",
    "payment_method": "CARD_TERMINAL_OFFLINE",
    "terminal_receipt_id": "TXN-789",
    "terminal_auth_code": "A12B",
    "amount": 150.00,
    "sync_status": "PENDING_SYNC"
  }

Step 3: When online, sync pushes this operation to server

Step 4: Server reconciles with PSP:
  Server → PSP API: GET /transactions?reference=TXN-789
  PSP confirms: { transaction_id: "pi_xxx", amount: 150.00, status: "captured" }
  
  If PSP confirms → sale ACCEPTED, link to psp_transaction_id
  If PSP denies → sale FLAGGED for manual reconciliation
    (Do NOT auto-reject — the terminal DID authorize at the time)
```

---

## Flow 4: Card Refund

```
Cashier → POST /api/v1/payments/{paymentId}/refund
  {
    "amount": 150.00,           // full or partial refund
    "reason": "Customer return",
    "approval_id": "approval-xxx",  // manager approval required
    "idempotency_key": "BRF007-..."
  }

Commerce (Payments module):
  1. Validate: original payment exists and is captured
  2. Validate: approval is APPROVED
  3. Call PSP API: refund using original psp_transaction_id
     POST https://api.stripe.com/v1/refunds
       { payment_intent: "pi_xxx", amount: 15000 }  // amount in cents
  4. PSP confirms refund
  5. Record refund: { refund_id, original_payment_id, psp_refund_id, amount }
  6. Publish: commerce.refund.executed
  7. Return: { status: REFUNDED, refund_id: "ref-001" }

Finance (async consumer):
  → Reverse ledger entry
  → Adjust money position (reduce card receipts balance)
```

**Card refunds are NEVER allowed offline** — the PSP must process the reversal.

---

## Flow 5: Mixed Payment (Split Payment)

```
Cashier selects: Pay $100 cash + $50 card

POS App:
  Step 1: Collect $100 cash
  Step 2: Process $50 card via PSP SDK → get token

POS App → POST /api/v1/sales/{saleId}/checkout
  {
    "payment_method": "MIXED",
    "payment_legs": [
      { "method": "CASH", "amount": 100.00, "cash_received": 100.00 },
      { "method": "CARD", "amount": 50.00, "psp_token": "tok_yyy" }
    ]
  }

Commerce (Checkout Orchestrator):
  1. Validate sale (total = 150.00)
  2. Process leg 1 (cash): instant, recorded
  3. Process leg 2 (card): PSP capture
     If card fails → COMPENSATE leg 1 (return cash to customer)
     If card succeeds → confirm sale
  4. Record both payment legs
  5. Return: { status: COMPLETED, payment_legs: [...] }
```

---

## PSP Integration Architecture

```
┌──────────────────┐     ┌──────────────────┐
│  POS Android App │     │  Card Terminal   │
│                  │     │  (Verifone,      │
│  PSP Mobile SDK  │────→│   Ingenico, etc.)│
│  (Stripe Term.,  │     │                  │
│   Adyen POS SDK) │     └─────────┬────────┘
└────────┬─────────┘               │
         │                         │ Direct to PSP
         │ Token result            │ (terminal's own network)
         ▼                         ▼
┌─────────────────────────────────────────┐
│              PSP Server                  │
│         (Stripe, Adyen, etc.)            │
│                                          │
│  Handles: Card authorization,            │
│  tokenization, 3DS, fraud detection,     │
│  settlement, refund processing           │
└──────────────────┬──────────────────────┘
                   │ Confirm/Capture API
                   ▼
┌─────────────────────────────────────────┐
│         Commerce Service                 │
│         (Payments module)                │
│                                          │
│  Stores: psp_token, psp_transaction_id,  │
│  psp_auth_code, card_last_four           │
│                                          │
│  NEVER stores: card number, CVV,         │
│  expiry date, or any raw PAN data        │
└─────────────────────────────────────────┘
```

---

## Webhook Integration (PSP → Hawk)

PSPs send asynchronous notifications for events like:
- Payment captured
- Payment disputed (chargeback)
- Refund completed

```
PSP → POST /api/v1/webhooks/stripe (or /adyen, etc.)
  Headers: Stripe-Signature: {signature}

Commerce (Webhook Adapter):
  1. Verify webhook signature (PSP-specific)
  2. Parse event type
  3. Route to appropriate handler:
     - payment.captured → update payment status
     - payment.dispute.created → create dispute record, notify manager
     - refund.completed → confirm refund status
  4. Return 200 OK (acknowledge receipt)
```

Webhook endpoints are routed through the Gateway but do NOT require JWT authentication — they use the PSP's webhook signature verification instead.

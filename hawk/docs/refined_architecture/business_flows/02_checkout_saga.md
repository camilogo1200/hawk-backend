# Business Flow: Checkout Saga (Orchestrated)

> **Version:** 2.1 (Refined — preconditions + projection-authoritative BFD check)
> **Date:** 2026-07-01
> **Owner:** Commerce Service (Checkout module)
> **Pattern:** Saga Orchestration with Java 21 Sealed Interface State Machine
> **Packaging:** The state machine and transition logic are extracted as an independent library module (`hawk-checkout-saga`, pure Java 21, zero Spring imports) — separately versioned and tested, **deployed inside Commerce** (in-process). It is deliberately NOT a separate microservice: checkout is the hottest sync path and must not pay a network hop for orchestration.

---

## Overview

The checkout is the most critical flow in the POS system. A cashier clicks "Pay" and needs confirmation within 2 seconds. This flow uses an **orchestrated saga** with a state machine modeled as Java 21 sealed interfaces.

The orchestrator lives in the **Commerce service, Checkout module, Application layer** — it coordinates domain objects (Sale, Payment) but contains no business rules itself.

---

## Checkout Preconditions (v2.1)

Two gates, checked at saga initiation:

1. **Open money session (structural gate):** the checkout command must reference a `money_session_id` whose local projection state is `OPEN`. Sessions cannot outlive the BFD (transactional gate in Finance), so this is the primary enforcement that no sale lands outside a business day.
2. **BFD projection (defense-in-depth):** the **event-fed local projection is authoritative** — `OPEN` and `CLOSING` both permit checkout within an open session. The synchronous call to Finance `GET /api/v1/bfd/current` is used **only as a fallback** when the projection is stale (> 5 min) or cold; if both are unavailable, fail-closed (optional branch policy allows flagged cash-only sales). Full rule: [01_branch_business_day.md → BFD Validation Rule](01_branch_business_day.md).

---

## Architecture Placement (Hexagonal)

```
commerce/
├── checkout/                          ← FEATURE (vertical slice)
│   ├── domain/
│   │   ├── model/
│   │   │   ├── CheckoutState.java         (sealed interface — all possible states)
│   │   │   ├── CheckoutResult.java        (value object — final outcome)
│   │   │   └── CheckoutPolicy.java        (domain rules: can this sale check out?)
│   │   └── event/
│   │       └── CheckoutCompleted.java     (domain event)
│   │
│   ├── application/
│   │   ├── port/
│   │   │   ├── inbound/
│   │   │   │   └── CheckoutUseCase.java       (inbound port — interface)
│   │   │   └── outbound/
│   │   │       ├── PaymentPort.java           ("I need to process a payment")
│   │   │       ├── SalePort.java              ("I need to read/write sales")
│   │   │       ├── BfdValidationPort.java     ("I need to check BFD is open")
│   │   │       └── CheckoutEventPort.java     ("I need to publish events")
│   │   └── service/
│   │       └── CheckoutOrchestrator.java  (implements CheckoutUseCase — THE SAGA)
│   │
│   └── adapter/
│       ├── inbound/
│       │   └── rest/
│       │       └── CheckoutController.java    (REST → calls CheckoutUseCase)
│       └── outbound/
│           ├── payment/
│           │   └── PaymentModuleAdapter.java   (implements PaymentPort)
│           ├── persistence/
│           │   └── CheckoutJpaAdapter.java     (implements SalePort for checkout)
│           ├── finance/
│           │   └── BfdValidationAdapter.java   (implements BfdValidationPort)
│           └── messaging/
│               └── KafkaCheckoutEventAdapter.java (implements CheckoutEventPort)
```

---

## State Machine (Java 21 Sealed Interface)

### Why Sealed Interface + Records

1. **Compile-time exhaustiveness**: Adding a new state forces every `switch` to handle it — or the code doesn't compile
2. **No invalid states**: Each state carries exactly the data meaningful for that state. No nullable fields.
3. **Immutability**: Records are immutable. State transitions create NEW objects. Every transition is loggable.
4. **Zero framework coupling**: Pure Java 21 — the domain stays framework-free (hexagonal aligned)

### State Definitions

```java
public sealed interface CheckoutState {

    UUID saleId();

    /** Checkout requested — not yet validated */
    record Initiated(
        UUID saleId,
        Instant requestedAt,
        String requestedBy
    ) implements CheckoutState {}

    /** Sale validated — ready for payment */
    record Validated(
        UUID saleId,
        Money totalAmount,
        PaymentMethod paymentMethod,
        List<SaleLineSnapshot> lines
    ) implements CheckoutState {}

    /** Payment is being processed by PSP or internally */
    record PaymentProcessing(
        UUID saleId,
        UUID paymentRequestId,
        Money amount,
        PaymentMethod method
    ) implements CheckoutState {}

    /** Checkout completed successfully */
    record Completed(
        UUID saleId,
        UUID paymentId,
        Money amount,
        Instant completedAt,
        String receiptNumber
    ) implements CheckoutState {}

    /** Checkout failed — compensation may have been applied */
    record Failed(
        UUID saleId,
        CheckoutState failedAt,
        String reason,
        Instant failedAtTime,
        boolean compensated
    ) implements CheckoutState {}
}
```

### State Transitions

```
Initiated ──[validate sale]──→ Validated
    │                              │
    └──[validation fails]──→ Failed │
                                   │
Validated ──[initiate payment]──→ PaymentProcessing
                                       │
                     ┌─────────────────┤
                     │                 │
              [payment succeeds]  [payment fails]
                     │                 │
                     ▼                 ▼
                Completed           Failed
                     │          (sale reverted to OPEN,
                     │           compensated: true)
                     │
              [async: publish events]
              → finance.money_position_update
              → finance.ledger_entry
              → fulfillment.order_create (if needed)
              → notifications.receipt
```

---

## Orchestrator Implementation

```java
public class CheckoutOrchestrator implements CheckoutUseCase {

    private final SalePort salePort;
    private final PaymentPort paymentPort;
    private final BfdValidationPort bfdPort;
    private final CheckoutEventPort eventPort;

    @Override
    @Transactional
    public CheckoutResult execute(CheckoutCommand command) {

        // Preconditions: open money session (structural gate) + BFD via local
        // event-fed projection (sync call to Finance only as stale/cold fallback
        // — see 01_branch_business_day.md "BFD Validation Rule")
        bfdPort.validateBfdAllowsCheckout(command.branchId(), command.moneySessionId());

        // Load sale
        Sale sale = salePort.findById(command.saleId())
            .orElseThrow(() -> new SaleNotFoundException(command.saleId()));

        // Step 1: Validate
        CheckoutState state = new CheckoutState.Initiated(
            sale.id(), Instant.now(), command.staffId()
        );

        state = advance(state, sale);  // Initiated → Validated (or Failed)

        if (state instanceof CheckoutState.Failed f) {
            return CheckoutResult.failed(f.reason());
        }

        // Step 2: Process Payment
        state = advance(state, sale);  // Validated → PaymentProcessing → Completed/Failed

        // Step 3: If still processing (for async PSP), await
        if (state instanceof CheckoutState.PaymentProcessing pp) {
            state = awaitPaymentResult(pp, sale);
        }

        // Return result
        return switch (state) {
            case CheckoutState.Completed c -> CheckoutResult.completed(
                c.saleId(), c.paymentId(), c.receiptNumber()
            );
            case CheckoutState.Failed f -> CheckoutResult.failed(f.reason());
            default -> throw new IllegalStateException("Unexpected final state: " + state);
        };
    }

    private CheckoutState advance(CheckoutState current, Sale sale) {
        return switch (current) {

            case CheckoutState.Initiated init -> {
                try {
                    sale.validateForCheckout();   // DOMAIN validates
                    salePort.save(sale);          // Sale → FINALIZING

                    yield new CheckoutState.Validated(
                        init.saleId(),
                        sale.totalAmount(),
                        sale.paymentMethod(),
                        sale.lineSnapshots()
                    );
                } catch (SaleValidationException e) {
                    yield new CheckoutState.Failed(
                        init.saleId(), init, e.getMessage(), Instant.now(), false
                    );
                }
            }

            case CheckoutState.Validated validated -> {
                try {
                    PaymentRequest request = new PaymentRequest(
                        validated.saleId(),
                        validated.totalAmount(),
                        validated.paymentMethod()
                    );
                    UUID paymentRequestId = paymentPort.initiatePayment(request);

                    yield new CheckoutState.PaymentProcessing(
                        validated.saleId(),
                        paymentRequestId,
                        validated.totalAmount(),
                        validated.paymentMethod()
                    );
                } catch (PaymentException e) {
                    // Compensate: revert sale to OPEN
                    sale.revertToOpen(e.getMessage());
                    salePort.save(sale);
                    yield new CheckoutState.Failed(
                        validated.saleId(), validated, e.getMessage(), Instant.now(), true
                    );
                }
            }

            // Terminal states — no advancement
            case CheckoutState.Completed c -> c;
            case CheckoutState.Failed f -> f;
            case CheckoutState.PaymentProcessing pp -> pp; // handled separately
        };
    }

    private CheckoutState awaitPaymentResult(CheckoutState.PaymentProcessing pp, Sale sale) {
        PaymentResult result = paymentPort.awaitResult(pp.paymentRequestId());

        return switch (result) {
            case PaymentResult.Success s -> {
                sale.confirmCheckout(s.paymentId());
                salePort.save(sale);
                // Publish async downstream events
                eventPort.publishCheckoutCompleted(sale, s);
                yield new CheckoutState.Completed(
                    pp.saleId(), s.paymentId(), pp.amount(),
                    Instant.now(), sale.receiptNumber()
                );
            }
            case PaymentResult.Failed f -> {
                sale.revertToOpen(f.reason());
                salePort.save(sale);
                yield new CheckoutState.Failed(
                    pp.saleId(), pp, f.reason(), Instant.now(), true
                );
            }
        };
    }
}
```

---

## Payment Methods — Flow Variations

### Cash Payment

```
Initiated → Validated → PaymentProcessing → Completed
                              │
                    (cash payment is instant — no PSP call)
                    PaymentPort.initiatePayment() simply records
                    the cash receipt internally
```

No external call. Payment is recorded locally. `paymentPort.awaitResult()` returns immediately.

### Card Payment (Tokenized via PSP)

```
POS App ──→ PSP SDK (card tap/insert) ──→ PSP Server ──→ Authorization
PSP SDK ──→ POS App: { psp_token: "tok_xxx", auth_code: "A12B" }
POS App ──→ POST /checkout: { payment_method: CARD, psp_token: "tok_xxx" }

Server:
Initiated → Validated → PaymentProcessing
                              │
                    PaymentPort calls PSP API: confirm/capture token
                              │
                    ┌─────────┤
                    ▼         ▼
              Completed     Failed (PSP declined)
```

### Card Payment (Offline — Terminal with Own Connectivity)

```
POS App (offline) → Terminal (has own network) → PSP → Authorization
Terminal → POS App: { terminal_receipt_id: "TXN-789", auth_code: "A12B" }

Sale recorded locally with payment_method: CARD_TERMINAL_OFFLINE
On sync: server reconciles with PSP using terminal_receipt_id
```

### Mixed Payment (Partial Cash + Card)

```
Same saga, but PaymentPort handles multiple payment legs:
  Leg 1: Cash (instant)
  Leg 2: Card (PSP call)
  Both must succeed for the sale to complete.
  If Leg 2 fails: compensate Leg 1 (mark cash as returned)
```

---

## Compensation Rules

| Failure Point | Compensation | Sale State |
|---------------|-------------|------------|
| Validation fails | None needed | Stays `OPEN` |
| Payment initiation fails | Sale reverted to `OPEN` | `OPEN` |
| PSP declines card | Sale reverted to `OPEN` | `OPEN` |
| Payment succeeds but sale confirmation fails (infra error) | Retry confirmation (idempotent). If unrecoverable: trigger payment reversal via PSP. | `FINALIZING` → retry → `COMPLETED` or reverse |
| Ledger posting fails (async) | Retry with exponential backoff. Idempotent by event_id. Never blocks the cashier. | Already `COMPLETED` — cashier is done |

---

## Saga State Persistence (Crash Recovery)

For crash recovery, the saga state is persisted:

```sql
CREATE TABLE checkout_saga (
    checkout_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sale_id         UUID NOT NULL,
    branch_id       UUID NOT NULL,
    state_type      VARCHAR(50) NOT NULL,   -- 'Initiated', 'Validated', etc.
    state_data      JSONB NOT NULL,         -- serialized CheckoutState record
    started_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,            -- NULL until terminal state
    staff_id        UUID NOT NULL,
    
    CONSTRAINT fk_sale FOREIGN KEY (sale_id) REFERENCES sales(id)
);

CREATE INDEX idx_checkout_saga_pending ON checkout_saga(state_type) 
    WHERE completed_at IS NULL;
```

On service restart, a startup job queries pending sagas and resumes them from their last persisted state. Since each step is idempotent, replaying is safe.

---

## API Contract

### Request

```
POST /api/v1/sales/{saleId}/checkout
Authorization: Bearer {jwt}
X-Device-Id: device-42
X-Idempotency-Key: BRF007-019e43d5-4444-7207-8daa-a465c23369c7

{
  "payment_method": "CASH",
  "cash_received": 200.00,
  "branch_id": "branch-007"
}
```

### Successful Response (200)

```json
{
  "checkout_id": "019e43d5-5555-...",
  "sale_id": "sale-10042",
  "status": "COMPLETED",
  "payment_id": "pay-8801",
  "receipt_number": "RCP-2026-05-20-0042",
  "total_amount": 150.00,
  "payment_method": "CASH",
  "cash_received": 200.00,
  "change_due": 50.00,
  "completed_at": "2026-05-20T10:30:00Z"
}
```

### Failure Response (422)

```json
{
  "checkout_id": "019e43d5-5555-...",
  "sale_id": "sale-10042",
  "status": "FAILED",
  "reason": "PAYMENT_DECLINED",
  "detail": "Card authorization declined by issuer",
  "sale_state": "OPEN"
}
```

### Idempotency

If the same `X-Idempotency-Key` is sent again:
- If the checkout completed: return the cached `COMPLETED` response
- If the checkout is in progress: return `409 Conflict` with `{ status: "IN_PROGRESS" }`
- If the checkout failed: allow retry (new attempt)

---

## Downstream Events (Async After Completion)

After the checkout completes, the following events are published to Kafka:

| Event | Topic | Consumers |
|-------|-------|-----------|
| `commerce.sale.completed` | `commerce.sales.completed` | Finance (ledger + money position), Fulfillment (create order), Analytics |
| `commerce.payment.succeeded` | `commerce.payments.succeeded` | Finance (record payment receipt) |

These are fire-and-forget from the checkout's perspective. The cashier does not wait for these to be processed.

---

## Logging and Observability

Every state transition is logged with structured context:

```json
{
  "level": "INFO",
  "message": "Checkout state transition",
  "correlation_id": "019e43d5-0000-...",
  "sale_id": "sale-10042",
  "checkout_id": "019e43d5-5555-...",
  "from_state": "Validated",
  "to_state": "PaymentProcessing",
  "payment_request_id": "pay-req-7701",
  "duration_ms": 12,
  "staff_id": "staff-123",
  "branch_id": "branch-007"
}
```

Metrics emitted:
- `checkout.duration.ms` (histogram) — total checkout time
- `checkout.state.transition` (counter) — per transition type
- `checkout.success.count` / `checkout.failure.count` (counters)
- `checkout.payment.latency.ms` (histogram) — PSP response time

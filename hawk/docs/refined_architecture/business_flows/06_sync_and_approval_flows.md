# Business Flow: Synchronous Flows and Approval Workflows

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Core Principle

**Every POS-facing write operation follows:**

```
POS → sync command → server confirms → POS updates UI
                   → server publishes async event → downstream consumers
```

This document catalogs all flows, classifying each as synchronous (cashier blocks waiting) or asynchronous (no user waiting).

---

## 1. Synchronous Flows (Cashier/User Blocks)

### 1.1 Checkout / Payment

| Aspect | Detail |
|--------|--------|
| **Type** | Orchestrated Saga (sealed interface state machine) |
| **Owner** | Commerce (Checkout module) |
| **Sync steps** | Validate sale → Process payment → Confirm sale |
| **Async after** | Ledger posting, order creation, receipt notification |
| **Detail** | See [02_checkout_saga.md](02_checkout_saga.md) |

### 1.2 Open BranchFinancialDay

| Aspect | Detail |
|--------|--------|
| **Type** | Synchronous command |
| **Owner** | Finance (Finance Governance module) |
| **Sync steps** | Validate no BFD open → Create BFD → Return confirmation |
| **Async after** | Publish `finance.bfd.opened` event → Commerce, Analytics |
| **Offline** | Provisional BFD (see [01_branch_business_day.md](01_branch_business_day.md)) |

### 1.3 Close BranchFinancialDay

| Aspect | Detail |
|--------|--------|
| **Type** | Synchronous command |
| **Owner** | Finance (Finance Governance module) |
| **Sync steps** | Validate all sessions closed → Record closing cash → Create daily snapshot → Close BFD |
| **Async after** | Publish `finance.bfd.closed` + `finance.snapshot.created` events |
| **Offline** | Provisional close (reconciled on sync) |

### 1.4 Cash-In (Deposit to Drawer)

| Aspect | Detail |
|--------|--------|
| **Type** | Synchronous command |
| **Owner** | Finance (Money Management module) |
| **Sync steps** | Validate BFD open → Update cash position → Return confirmation |
| **Async after** | Publish `finance.money.cash_in_recorded` → Ledger (journal entry) |
| **Offline** | Allowed. Recorded locally with `money_session_id`. |

### 1.5 Cash-Out (Withdrawal from Drawer)

| Aspect | Detail |
|--------|--------|
| **Type** | Synchronous command (may require approval) |
| **Owner** | Finance (Money Management module) |
| **Sync steps** | Validate BFD open → Check amount threshold → If above threshold: require approval → Update cash position → Return confirmation |
| **Async after** | Publish `finance.money.cash_out_recorded` → Ledger (journal entry) |
| **Offline** | Allowed with manager PIN approval for amounts above threshold. |
| **Approval** | See Approval Workflows below |

### 1.6 Void Sale

| Aspect | Detail |
|--------|--------|
| **Type** | Synchronous command with approval |
| **Owner** | Commerce (Sales module) |
| **Sync steps** | Validate sale exists → Require manager approval → Reverse sale → Reverse payment (if applicable) → Return confirmation |
| **Async after** | Publish `commerce.sale.voided` → Finance (reverse ledger entry, adjust money position) |
| **Offline** | Allowed for same-day sales. Manager PIN approval required. |

### 1.7 Refund (Cash)

| Aspect | Detail |
|--------|--------|
| **Type** | Synchronous saga (similar to checkout, in reverse) |
| **Owner** | Commerce (Payments module) |
| **Sync steps** | Validate original sale → Require manager approval → Process cash refund → Update money position → Return confirmation |
| **Async after** | Publish `commerce.refund.executed` → Finance (reverse ledger, adjust position) |
| **Offline** | Cash refund allowed with manager PIN approval. Card refund NOT allowed offline. |

### 1.8 Refund (Card)

| Aspect | Detail |
|--------|--------|
| **Type** | Synchronous saga |
| **Owner** | Commerce (Payments module) |
| **Sync steps** | Validate original sale → Require manager approval → Call PSP API for refund → Confirm refund → Return confirmation |
| **Async after** | Publish `commerce.refund.executed` → Finance (reverse ledger, adjust position) |
| **Offline** | NOT allowed (PSP must process reversal) |

### 1.9 Open/Close Money Session

| Aspect | Detail |
|--------|--------|
| **Type** | Synchronous command |
| **Owner** | Finance (Money Management module) |
| **Detail** | See [05_money_sessions.md](05_money_sessions.md) |
| **Offline** | Allowed |

### 1.10 Partial Payment / Split Payment

| Aspect | Detail |
|--------|--------|
| **Type** | Extension of checkout saga |
| **Owner** | Commerce (Checkout module) |
| **Sync steps** | Validate sale → Process payment leg 1 (e.g., cash) → Process payment leg 2 (e.g., card) → If all legs succeed: confirm sale → If any leg fails: compensate completed legs |
| **Compensation** | If leg 2 (card) fails after leg 1 (cash) succeeded: reverse leg 1 (return cash to customer) |

---

## 2. Asynchronous Flows (No User Waiting)

| Flow | Owner | Trigger | Description |
|------|-------|---------|-------------|
| **Ledger posting** | Finance (Ledger) | `commerce.sale.completed`, `commerce.refund.executed` | Append journal entry. Idempotent by event_id. |
| **Order creation** | Fulfillment | `commerce.sale.completed` | Create order if sale requires fulfillment |
| **Notification dispatch** | Notifications service (Go) | `finance.approval.requested`, `commerce.sale.completed` | Push notification, email, WhatsApp |
| **Receipt generation** | Notifications service (Go) | `commerce.sale.completed` | Generate and dispatch digital receipt (customer attached + consented) |
| **Stock movement recording** | Commerce (Inventory-light) | `commerce.sale.completed`, `fulfillment.manufacturing.completed` | Append movement journal entries (no enforced levels at launch) |
| **Order payment balance** | Fulfillment (Orders) | `commerce.payment.succeeded {order_id}` | Update per-order amount_paid/balance |
| **Archive ingestion** | Event Archiver (Go) | All events | Verbatim raw record to object storage |
| **Staff projection update** | Commerce, Finance | `identity.staff.updated` | Update local permission caches |
| **BFD projection update** | Commerce | `finance.bfd.opened/closing/closed` | Update local BFD state projection |
| **Cache invalidation** | All | Various | Event-driven (Kafka consumption) + TTL fallback; Redis pub/sub for lightweight signals |

---

## 3. Approval Workflows

### 3.1 Approval State Machine

```
PENDING → APPROVED → EXECUTED
       → REJECTED
       → EXPIRED (timeout, configurable per approval type)
       → ESCALATED (auto-escalate after threshold time)
```

### 3.2 Operations Requiring Approval

| Operation | Approval Type | Approver Role | Timeout | Offline? |
|-----------|--------------|---------------|---------|----------|
| Void sale | `VOID_APPROVAL` | `BRANCH_MANAGER` | 10 min | Yes (manager PIN) |
| Cash refund | `REFUND_APPROVAL` | `BRANCH_MANAGER` | 10 min | Yes (manager PIN) |
| Card refund | `REFUND_APPROVAL` | `BRANCH_MANAGER` | 10 min | No |
| Cash-out above threshold | `CASH_OUT_APPROVAL` | `BRANCH_MANAGER` | 5 min | Yes (manager PIN) |
| Price override | `PRICE_OVERRIDE` | `BRANCH_MANAGER` | 5 min | Yes (manager PIN) |
| Discount above threshold | `DISCOUNT_APPROVAL` | `BRANCH_MANAGER` | 5 min | Yes (manager PIN) |

### 3.3 Online Approval Flow

```
Cashier → POST /api/v1/approvals/request
  {
    "type": "VOID_APPROVAL",
    "sale_id": "sale-10042",
    "reason": "Customer changed their mind",
    "requested_by": "staff-456"
  }

Server:
  1. Create approval record (status: PENDING)
  2. Publish notification to manager devices (WebSocket push)
  3. Return: { approval_id, status: PENDING }

Manager sees notification on their POS device:
  → Reviews request details
  → Taps "Approve" or "Reject"

Manager → PUT /api/v1/approvals/{approvalId}
  {
    "decision": "APPROVED",
    "decided_by": "staff-789",
    "notes": "Verified with customer"
  }

Server:
  1. Update approval (status: APPROVED)
  2. Execute the approved operation (void the sale)
  3. Push result to cashier's device (WebSocket)
  4. Return: { approval_id, status: APPROVED, executed: true }
```

### 3.4 Offline Approval Flow

When offline, approvals are handled via **manager PIN on the cashier's device**:

```
Cashier taps "Void Sale" → POS shows: "Manager approval required"
Manager walks to device → enters PIN
POS verifies: PIN matches cached manager credentials
POS records:
  {
    "client_operation_id": "BRF007-...",
    "type": "VOID_SALE",
    "performed_by": "staff-456",
    "approved_by": "staff-789",
    "approval_method": "OFFLINE_PIN",
    "data": { "sale_id": "local-sale-123", "reason": "Customer changed mind" }
  }
```

On sync, the server validates the manager's identity and records the approval chain.

### 3.5 Approval Database Schema

```sql
CREATE TABLE approvals (
    approval_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type            VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    requested_by    UUID NOT NULL,
    decided_by      UUID,
    branch_id       UUID NOT NULL,
    bfd_id          UUID NOT NULL,
    target_entity   VARCHAR(50),    -- e.g., 'SALE'
    target_id       UUID,           -- e.g., sale_id
    reason          TEXT,
    decision_notes  TEXT,
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    decided_at      TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ NOT NULL,
    executed_at     TIMESTAMPTZ,
    approval_method VARCHAR(20),    -- ONLINE, OFFLINE_PIN
    
    CONSTRAINT valid_status CHECK (status IN ('PENDING','APPROVED','REJECTED','EXPIRED','ESCALATED'))
);

CREATE INDEX idx_approvals_pending ON approvals(branch_id, status) WHERE status = 'PENDING';
```

### 3.6 Expiration Job

A scheduled job runs every minute to expire pending approvals:

```sql
UPDATE approvals 
SET status = 'EXPIRED', decided_at = now() 
WHERE status = 'PENDING' AND expires_at < now();
```

Expired approvals are reported to the requesting cashier via WebSocket or on their next poll.
